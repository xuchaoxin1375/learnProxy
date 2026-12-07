[toc]

> 上级入口：[mihomo 笔记索引](./README.md)
>
> 相关：[mihomo 代理池二级调度](./mihomo@代理池二级调度@按端口分配国家出口.md)、[mihomo 节点代理池方案](./mihomo节点代理池方案.md)

## 结论

从供应商买到的 `host:port:user:password` 不是 mihomo 节点，也不是订阅，而是一批需要自己调度和保活的**上游 HTTP(S) 代理**。最合适的用法是加一层本地网关：

```text
爬虫 / 浏览器 / 多台机器
  ├─ 127.0.0.1:18000 → 全部健康上游（轮换）
  ├─ 127.0.0.1:18001 → 美国组
  ├─ 127.0.0.1:18002 → 日本组
  └─ 127.0.0.1:18100 → 粘性会话
        │
        ▼
  网关（mihomo / gost / 3proxy / Squid）
        │  选上游、补 Basic Auth、健康检查、失败重试
        ▼
  购买的 HTTP(S) 代理（可能有很多 IP 和端口）
        ▼
  目标站
```

- **继续用 mihomo**：改动最小，`type: http` 直接支持 `username` / `password`，再用 `load-balance` + `listeners.proxy` 按端口暴露。
- **想要更正式的代理池**：用 **gost v3**，它最适合“很多 HTTP(S) 上游 + 多个本地端口 + 轮换/故障转移/API/监控”这个形状。
- **3proxy** 轻量、Windows 友好，适合“一个本地端口轮换一批上游”。
- **Squid** 是经典 HTTP 代理，适合纯 HTTP(S)、已有 Squid 运维体系、需要缓存/ACL 的场景。
- **商用旋转代理**是另一类产品：买的是“一个入口 + 厂商管理 IP 池”，不是现在这种散装 `host:port` 列表。

不要把上百个上游直接散给程序用，也不要把上游的 `user:password` 暴露给客户端。网关的价值就是把“不稳定的一批上游”收敛成“稳定的一个或几个入口”。

## 适用场景与边界

适用：

- 已购买一批 HTTP(S) 代理，格式是 `host:port:user:password`，可能有很多 IP。
- 想给爬虫、浏览器、多台机器或多人提供稳定入口。
- 想按国家/地区/用途分端口，做轮换、粘性、故障转移。
- 上游是 HTTP(S) 代理，客户端只需要 TCP（HTTP/HTTPS）。

不适用：

- 需要 UDP/QUIC、UDP ASSOCIATE 的场景；HTTP 代理通常只承载 TCP。
- 需要“按请求发号、租约、计费”的对外代理池服务；这是控制面产品，不是 mihomo/gost 的职责。
- 未获得授权的公开代理服务，或违反供应商/目标站条款的用途。

## 第一步：探活和画像

“灵活利用”的前提是知道这批代理到底是什么。不要假设每个端口都是不同 IP，也不要完全相信供应商给的国家标签。

需要确认：

- 每个端口是**固定出口 IP**，还是每次请求/每个会话会变。
- 是否支持 **HTTPS CONNECT**（绝大多数 HTTP 代理都支持，但要实测）。
- 代理本身是 `http://` 还是 `https://`：后者是“到代理的 TLS”，不是“能代理 HTTPS 网站”。
- 每个端口的出口国家/ASN、延迟、成功率、并发限制。
- 同一个 IP 的多个端口，是**不同出口**，还是只是同一出口的并发通道。
- 认证方式是 `username/password`，还是 IP 白名单；本文按 Basic Auth 讨论。

单条探测：

```powershell
curl.exe -x http://203.0.113.10:8080 `
  --proxy-user 'user1:pass1' `
  -s https://ipinfo.io/json
```

连续跑 3～5 次，看返回的 `ip`、`country`、`org` 是否变化。密码里有 `@`、`:` 等字符时，用 `--proxy-user` 比把密码拼进 URL 更稳。

批量探测可以用下面的 Python 片段，把清单换成你的 CSV/JSON。示例依赖 `requests`；仓库里的正式脚本只依赖标准库，这里只是探活模式。

```python
import time
from concurrent.futures import ThreadPoolExecutor
from urllib.parse import quote

import requests

CHECK_URL = "https://ipinfo.io/json"


def proxy_url(host: str, port: int, user: str, password: str) -> str:
    return f"http://{quote(user, safe='')}:{quote(password, safe='')}@{host}:{port}"


def probe(item: dict) -> dict:
    url = proxy_url(item["host"], item["port"], item["user"], item["pass"])
    proxies = {"http": url, "https": url}
    started = time.perf_counter()
    try:
        response = requests.get(CHECK_URL, proxies=proxies, timeout=10)
        response.raise_for_status()
        data = response.json()
        return {
            **item,
            "ok": True,
            "exit_ip": data.get("ip"),
            "country": data.get("country"),
            "asn": data.get("org"),
            "latency_ms": round((time.perf_counter() - started) * 1000),
        }
    except Exception as exc:
        return {**item, "ok": False, "error": str(exc)}


if __name__ == "__main__":
    items = [
        {"host": "203.0.113.10", "port": 8080, "user": "user1", "pass": "pass1"},
        {"host": "203.0.113.11", "port": 8080, "user": "user2", "pass": "pass2"},
    ]
    with ThreadPoolExecutor(max_workers=10) as pool:
        for result in pool.map(probe, items):
            print(result)
```

建议记录这些字段：

| 字段 | 用途 |
| --- | --- |
| `host` / `port` / `user` / `pass` | 连接上游 |
| `exit_ip` / `country` / `asn` | 分组、判断是否真的换了出口 |
| `ok` / `latency_ms` / `error` | 质量排序和故障排查 |
| `supports_https_connect` | 能否代理 HTTPS 目标 |
| `rotating` / `sticky` | 决定用轮换还是粘性策略 |
| `max_concurrency` | 给权重、限流和并发数做依据 |

探活时注意：

- 并发不要一次拉满，先用 10～20 个线程；供应商可能按账号或端口限流。
- 每个条目至少测 3 次，才能区分“固定 IP”和“轮换 IP”。
- 同一个 IP 的多个端口如果都返回同一个出口 IP，那它是并发通道，不是 IP 池。
- 健康检查只能证明代理能访问测速 URL，不代表目标站不封它；按目标站统计成功率需要外层探针。

## 网关方案对比

| 方案 | 定位 | 上游认证 | 多端口/分组 | 健康检查 | 适合 |
| --- | --- | --- | --- | --- | --- |
| mihomo | 客户端规则代理，也可当池前端 | `type: http` + `username` / `password` | `listeners.proxy` + 代理组 | provider / 组 `health-check` | 自己或小团队，已有 mihomo |
| gost v3 | 通用代理网关 | `connector.auth` | 多 `service` + `chain` / `chainGroup` | selector 失败摘除、chain probe | 多程序/多人，要 API、指标、限流 |
| 3proxy | 轻量代理服务器 | `parent ... user pass` | 单实例单池；多端口/多国家通常拆实例 | `parentretries`、fallback | Windows 小工具，单端口轮换 |
| Squid | HTTP 缓存/转发代理 | `cache_peer ... login=user:pass` | `myport` ACL + `cache_peer` | `connect-fail-limit`、ICP | 纯 HTTP(S)，已有 Squid |
| 商用旋转网关 | 厂商托管 IP 池 | 厂商负责 | 用户名参数或独立端口 | 厂商负责 | 大量 IP，不想自己运维 |

选型的核心不是“哪个最强”，而是：

- 只是自己用、已有 mihomo：mihomo 最省事。
- 要给多个程序/多人用，或需要 API/指标/限流：gost v3。
- 只要一个端口、Windows 上跑个小工具：3proxy。
- 已有 Squid、需要缓存和 ACL：Squid。
- 需要大量 IP 且不想维护：直接买厂商的旋转网关，不要自己拼散装代理。

## 方案 A：mihomo

mihomo 的 `type: http` 出站直接支持 `username` / `password`。把上游放进 provider 文件，组里用 `load-balance`，入站用 `listeners.proxy` 绑定到组。

`providers/vendor.yaml`：

```yaml
proxies:
  - name: vendor-01
    type: http
    server: 203.0.113.10
    port: 8080
    username: user1
    password: pass1
    # tls: true   # 只有“HTTPS 代理”才开；普通 HTTP 代理不要开

  - name: vendor-02
    type: http
    server: 203.0.113.11
    port: 8080
    username: user2
    password: pass2
```

主配置：

```yaml
proxy-providers:
  vendor:
    type: file
    path: ./providers/vendor.yaml
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 300
      timeout: 5000
      expected-status: 204

proxy-groups:
  - name: pool-all
    type: load-balance
    use: [vendor]
    url: https://www.gstatic.com/generate_204
    interval: 300
    strategy: round-robin

  - name: pool-sticky
    type: load-balance
    use: [vendor]
    url: https://www.gstatic.com/generate_204
    interval: 300
    strategy: sticky-sessions

listeners:
  - name: http-all
    type: http
    listen: 127.0.0.1
    port: 18000
    proxy: pool-all
    users:
      - username: local
        password: localpass

  - name: http-sticky
    type: http
    listen: 127.0.0.1
    port: 18100
    proxy: pool-sticky
```

关键点：

- `load-balance` 的 `strategy`：
  - `round-robin`：每个新连接轮流选，适合普通采集。
  - `sticky-sessions`：相同来源 IP + 目标域名固定同一个出口，缓存 10 分钟，适合登录、下单这类多步流程。
  - `consistent-hashing`：按目标域名固定出口，适合需要“同一站点始终同一 IP”的场景。
  - 不写 `strategy` 时默认是 `consistent-hashing`；需要轮换就显式写 `round-robin`。
- `proxy-providers` 的 `health-check` 要开；组上的 `url` 再作为组级测速地址。两者的注册和去重细节见[代理池二级调度](./mihomo@代理池二级调度@按端口分配国家出口.md#健康检查组-url-和-provider-url-都会参与)。
- `listeners.proxy` 会把这个入口的流量直接交给指定组，不再走 `rules`。
- `listeners.users` 只做简单 Basic Auth，没有流量计费或配额。
- `tls: true` 表示“用 TLS 连上游代理”，不是“能代理 HTTPS 网站”。普通 HTTP 代理也能通过 CONNECT 代理 HTTPS。
- 上游是 HTTPS 代理时，`curl` 用 `https://`，mihomo 用 `tls: true`。
- `proxy-providers` 的文件要放在 mihomo HomeDir 或允许的 `SAFE_PATHS` 下；路径规则见[配置读取机制](./mihomo@配置读取机制和配置文件的布局.md)。

按国家分组时，不建议把国家名写死在一个大文件里。可以按国家拆成多个 provider 文件（`us.yaml`、`jp.yaml`），再分别 `use`；也可以在一个 provider 里让节点名带国家前缀，用 `filter` 筛选。`filter` 只匹配名字，不验证真实地理位置，最终以探活的 `country` 为准。

## 方案 B：gost v3

gost 的 `services` 可以一个端口一个 `chain`，每个 `chain` 里放一组上游节点，`selector` 负责轮换和失败摘除。上游认证写在 `connector.auth`。

```yaml
services:
  - name: http-all
    addr: "127.0.0.1:18000"
    handler:
      type: http
      auth:
        username: local
        password: localpass
      chain: chain-all
    listener:
      type: tcp

  - name: http-us
    addr: "127.0.0.1:18001"
    handler:
      type: http
      chain: chain-us
    listener:
      type: tcp

chains:
  - name: chain-all
    hops:
      - name: hop-0
        selector:
          strategy: round
          maxFails: 2
          failTimeout: 30s
        nodes:
          - name: vendor-01
            addr: 203.0.113.10:8080
            connector:
              type: http
              auth:
                username: user1
                password: pass1
          - name: vendor-02
            addr: 203.0.113.11:8080
            connector:
              type: http
              auth:
                username: user2
                password: pass2

  - name: chain-us
    hops:
      - name: hop-0
        selector:
          strategy: round
          maxFails: 2
          failTimeout: 30s
        nodes:
          - name: us-01
            addr: 203.0.113.12:8080
            connector:
              type: http
              auth:
                username: user3
                password: pass3
```

gost 的能力点：

- `selector.strategy` 支持 `round`、`rand`、`fifo`、`hash`、`parallel`。
  - `hash` 可以按客户端 IP 或目标域名做粘性；`handler.metadata.hash: host` 按目标域名。
  - `parallel` 适合 2～3 个节点拼延迟，不要拿 100 个节点做 race。
- `maxFails` + `failTimeout` 做被动失败摘除；节点级还可以用 `metadata.maxFails` / `failTimeout` 单独覆盖。
- `metadata.weight` 做加权随机，`metadata.backup` 标记备用节点。
- 3.3.0 起 chain group 的条目支持 `probe`（tcp/http/cmd）做端到端健康检查；单 chain 场景先用 selector 的失败摘除。需要主动探活时把 chain 放进 `chainGroup`，给条目加 `probe`，字段见 [gost chain 文档](https://gost.run/en/concepts/chain/)。
- 自带 Web API、热重载、Prometheus metrics、限流和多用户认证，适合给多个程序/多人用。
- Windows 有单文件二进制，可以直接跑，也可以用 `sc create` 注册服务。

上游是 HTTPS 代理时，在节点上再加 `dialer.type: tls`：

```yaml
            connector:
              type: http
              auth:
                username: user1
                password: pass1
            dialer:
              type: tls
```

## 方案 C：3proxy

3proxy 适合“一个本地端口，轮换一批上游”的轻量场景：

```conf
proxy -p 18000

allow *
parent 333 http 203.0.113.10 8080 user1 pass1
parent 333 http 203.0.113.11 8080 user2 pass2
parent 333 http 203.0.113.12 8080 user3 pass3
parentretries 3
```

说明：

- `parent` 支持权重、分组链式、`0` 权重 fallback、`parentretries` 失败重试。
- 上游是 HTTP 代理用 `http`；只支持 CONNECT 的用 `connect`。
- 权重是“整份”的份额，三条均分用 `333` 各一份（合计 999，按整份处理）；三条都写 `1000` 会被当成三组，可能变成链式而不是轮换。
- `parent` 挂在最后一条 `allow` 上，ACL 是全局顺序匹配，不按监听端口隔离。要给 5 个端口分别绑定 5 个国家/组，通常要跑 5 个 3proxy 实例，或者按客户端源 IP 分规则。
- 没有 gost 那种 API/主动探针/指标；失败主要靠 `parentretries` 和 fallback。
- Windows 友好，资源占用低。

## 方案 D：Squid

Squid 适合纯 HTTP(S)、已有 Squid 运维体系、需要缓存/ACL 的场景：

```conf
http_port 18000
acl all src all

cache_peer 203.0.113.10 parent 8080 0 no-query login=user1:pass1
cache_peer 203.0.113.11 parent 8080 0 no-query login=user2:pass2
cache_peer 203.0.113.12 parent 8080 0 no-query login=user3:pass3

never_direct allow all
```

说明：

- `cache_peer` 支持 `round-robin`、`weighted-round-robin`、`carp`、`sourcehash` 等选择方式。
- 按端口分组可以用 `myport` ACL + `cache_peer_access`。
- 只能接 HTTP(S) 上游，不能直接接 SOCKS 上游；配置风格偏老。
- 当前 Squid 文档标注 `cache_peer` 在 v8 不可用；走这条路要锁 v7 或先确认版本。([cache_peer](https://www.squid-cache.org/Doc/config/cache_peer/))

## 端口与策略怎么分层

建议按用途分层，而不是只开一个端口：

| 端口 | 用途 | mihomo | gost |
| --- | --- | --- | --- |
| `18000` | 全部健康上游，轮换 | `pool-all`，`round-robin` | `chain-all`，`strategy: round` |
| `18001`～`18005` | 按国家/地区分组 | `country-LB` + `listeners.proxy` | `chain-us` / `chain-jp` 等 |
| `18100` | 粘性会话 | `pool-sticky`，`sticky-sessions` | `strategy: hash` + `handler.metadata.hash: host` |
| `18090` | 给 SOCKS 客户端 | `type: mixed` | `handler.type: socks5` 或 `auto` |

轮换策略怎么选：

- 希望出口分散、不要求同一站点稳定：`round-robin`。
- 同一站点固定出口，登录态稳定：`consistent-hashing`（mihomo）或 `hash` + `hash: host`（gost）。
- 多台爬虫共用一个入口，短时粘性：`sticky-sessions`（mihomo）或 `hash` + 客户端 IP（gost）。
- 需要每个租户/用户固定出口：mihomo `hash-key: in-user`（只对 `consistent-hashing` / `sticky-sessions` 生效，入站要配 `users`；未认证请求回落到默认 key）。

几个容易忽略的细节：

- **轮换是按连接，不是按请求**。`requests.Session`、HTTP keep-alive、HTTP/2 复用连接时，多条请求可能仍走同一个 IP。要按请求轮换，客户端每次新建连接，或网关强制关闭连接。
- **`select` 组是进程级全局状态**。不要在并发爬虫里用 `PUT /proxies/{group}` 临时切节点；需要固定 worker 出口时，用独立 listener 或 `hash-key: in-user`。
- **两个端口共用同一个组时，它们共享轮询计数和健康状态**；需要各自独立轮换就建两个组。
- **健康检查通过不等于目标站可用**。`gstatic` 返回 204，不代表目标站不返回 403/429/验证码；按目标域名统计成功率需要外层探针。
- **HTTP 代理不支持 UDP**。QUIC/HTTP3、UDP ASSOCIATE 这类需求走不了，只能 TCP。

## 动态维护

代理清单会变，配置不要靠手改。建议用一个本地清单做单一事实来源：

```text
inventory.csv / inventory.json
  → 探活（exit_ip、country、latency、ok）
  → 分组（all / us / jp / sticky）
  → 生成 providers/vendor-*.yaml 或 gost.yaml
  → 重载网关
```

- mihomo：重写 provider 文件后重载配置；provider 的 `health-check` 会继续按 `interval` 跑。
- gost：用 Web API 或热重载更新 chain；也可以直接改配置文件后重载。
- 3proxy：改配置后重启或按它的 reload 方式处理；没有 gost 那种动态 API。
- Squid：用 `squid -k reconfigure` 重载。

安全与合规：

- 供应商的 IP、账号、密码只放本地私有清单，不要提交到仓库；本仓库的 `.gitignore` 已经忽略常见本地节点/密钥文件，但仍然不要 `git add -f`。
- 网关尽量只监听 `127.0.0.1`；需要局域网访问时，同时加认证、防火墙和（必要时）TLS 入口。
- 不要把无认证的 HTTP 代理直接暴露到公网。
- HTTP 代理能看到明文 HTTP 内容；HTTPS 只是 CONNECT 隧道。上游凭证在不信任网络里应走 HTTPS 代理（`tls: true` / `dialer.type: tls`）或可信隧道。
- 遵守供应商条款和目标站规则；给上游加并发/速率限制，不要因为“池里有几百个 IP”就无限打。

## 验收

先确认端口在监听：

```powershell
Get-NetTCPConnection -LocalPort 18000,18100 -State Listen
```

再看出口：

```powershell
curl.exe -x http://127.0.0.1:18000 -s https://www.cloudflare.com/cdn-cgi/trace
```

返回里看 `ip=` 和 `loc=`。连续跑 5 次，每次都是新进程、新连接，`round-robin` 下 `ip=` 应发生变化：

```powershell
1..5 | ForEach-Object {
  curl.exe -s -x http://127.0.0.1:18000 https://www.cloudflare.com/cdn-cgi/trace |
    Select-String '^ip='
}
```

如果 `ip=` 不变，按顺序检查：

- 上游本身是固定出口，不是轮换池。
- 客户端复用了 keep-alive 或 HTTP/2 连接。
- 组策略是 `consistent-hashing` / `sticky-sessions`，不是 `round-robin`。
- 组里只剩一个健康节点，或全组测速失败后退回了第一个节点。

mihomo 还可以看实际链路：

```powershell
curl.exe -H "Authorization: Bearer <secret>" http://127.0.0.1:19090/connections
```

在返回的 `chains` 里看组名和节点名；入口绑定 `proxy` 时，连接记录里也能看到 listener 名称。gost 看 metrics / 日志，3proxy 看访问日志，Squid 看 cache manager。

## 常见误区

- **`tls: true` 不是“能代理 HTTPS 网站”**：它是“用 TLS 连上游代理”。普通 HTTP 代理也能通过 CONNECT 代理 HTTPS。
- **`round-robin` 不是每请求轮换**：它按连接轮换，keep-alive/HTTP/2 会复用。
- **`filter` 写“美国”不等于节点真的在美国**：它只匹配名字；用探活的 `country` 抽查。
- **同一 IP 的多个端口不一定是多个出口**：可能只是并发通道，先探活再分组。
- **`select` 组是全局状态**：并发任务里不要临时切节点。
- **HTTP 代理不支持 UDP**：QUIC/HTTP3 走不了。
- **3proxy 的 `parent` 不是按监听端口绑定的**：多端口/多国家通常要拆实例。
- **Squid v8 文档标注 `cache_peer` 不可用**：走 Squid 方案前先确认版本。

## 与仓库现有文档的关系

- 本文解决“上游是购买的 HTTP(S) 代理，怎么探活、选网关、做轮换”。
- [mihomo 代理池二级调度](./mihomo@代理池二级调度@按端口分配国家出口.md) 解决“上游是订阅节点，怎么用 mihomo 做国家组和固定端口”；如果上游是订阅，先看那篇。
- [mihomo 节点代理池方案](./mihomo节点代理池方案.md) 讲 mihomo 内部负载均衡、API 切节点和多端口固定出口的取舍。
- [mihomo@入站和listeners](./mihomo@入站和listeners.md) 讲 listener 的字段和按入站分流。
- [mihomo@常见代理组对比](./mihomo@常见代理组%28proxy-group%29对比@创建负载均衡代理组%28load-balance%29@代理组的选中和使用.md) 讲 `select` / `url-test` / `fallback` / `load-balance` 的差异。
- [mihomo@基于订阅的代理池基础](./mihomo@基于订阅的代理池基础@最小可用配置.md) 讲订阅 → provider → 分组 → 规则的最小闭环。
- 凭证与生成物的安全约定见[仓库根 README 的数据与安全](../README.md#数据与安全)。

## 参考资料

- mihomo HTTP 出站：<https://wiki.metacubex.one/en/config/proxies/http>
- mihomo 负载均衡：<https://wiki.metacubex.one/en/config/proxy-groups/load-balance/>
- mihomo listeners 公共字段：<https://wiki.metacubex.one/en/config/inbound/listeners/>
- mihomo proxy-providers：<https://wiki.metacubex.one/en/config/proxy-providers/>
- gost 转发链：<https://gost.run/en/concepts/chain/>
- gost selector：<https://gost.run/en/concepts/selector/>
- gost HTTP connector：<https://gost.run/en/reference/connectors/http/>
- gost 认证：<https://gost.run/en/concepts/auth/>
- 3proxy 配置：<https://github.com/3proxy/3proxy/wiki/3proxy.cfg>
- Squid `cache_peer`：<https://www.squid-cache.org/Doc/config/cache_peer/>
- Squid `cache_peer_access`：<https://www.squid-cache.org/Doc/config/cache_peer_access/>
