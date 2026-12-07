[toc]

> 上级入口：[mihomo 笔记索引](./README.md)

## 结论

“mihomo 内部就是池”指的是下面这个拓扑：

```text
客户端 / 爬虫
  ├─ 127.0.0.1:18001 → 美国-LB ─┐
  ├─ 127.0.0.1:18002 → 法国-LB ─┤
  ├─ 127.0.0.1:18003 → 德国-LB ─┼─→ proxy-provider 里的订阅节点 → 目标
  ├─ 127.0.0.1:18004 → 日本-LB ─┤
  └─ 127.0.0.1:18005 → 新加坡-LB┘
```

- mihomo 是池的前端和轻量调度器：负责入站端口、国家分组、健康检查和轮换策略。
- `proxy-providers` 里的订阅节点才是真正的二级代理；mihomo 不新增出口 IP。
- 这个用法适合单租户、自己采集、几十到低数百个稳定节点、出口按配置变更的场景。
- 它不适合对外代理池 API、按请求发放/租约/计费、每请求强制换 IP、运行中频繁改端口映射。

端口 1 到美国、端口 2 到法国，不需要另写一个二级代理调度服务；`listeners` + 国家组就是这层调度。只有动态端口映射、对外发号或按目标质量调度，才需要在 mihomo 前面再加服务；发号、租约和计费不属于 mihomo 的职责。

## 各层职责

| 层 | 由谁负责 | 说明 |
| --- | --- | --- |
| 客户端选端口 | 爬虫 / 调度器 | 用 `http://127.0.0.1:18001` 这样的地址选国家 |
| 固定入口 | `listeners` | 一个端口一个入口，入口名会出现在日志和 `/connections` |
| 国家池 | `load-balance` 组 | 按 `filter` 聚合节点，按策略选一个出口 |
| 节点来源 | `proxy-providers` | 订阅更新、节点过滤、provider 级健康检查 |
| 协议转换与规则 | mihomo | HTTP/SOCKS 入站、DNS、规则、链式代理 |
| 真实出口 | 订阅节点 | 二级代理；目标网站看到的是节点 IP |

“二级代理”在这里指客户端之后的第二跳。mihomo 是这一跳的入口和选择器，不是额外的出口。

## 最小配置：5 个国家、5 个端口

100 个节点不需要 100 个端口：按国家聚合成 5 个 `load-balance` 组，每组内部轮换，对外只暴露 5 个固定入口。

前提：

- 订阅节点名里包含国家/地区关键词；`filter` 只匹配节点名，不验证真实地理位置。
- 示例端口避开仓库现有实例的 `171xx`/`172xx`/`173xx` 和 `17797`/`17897`/`17997`；实际按本机空闲端口调整。
- 订阅链接、密码等只放本地私有清单，不提交到仓库。

```yaml
mixed-port: 18000
allow-lan: false
mode: rule
log-level: info
external-controller: 127.0.0.1:19090
secret: "<secret>"

proxy-providers:
  nodes:
    type: http
    url: "https://example.com/api/v1/client/subscribe?token=..."
    interval: 86400
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 300
      timeout: 5000
      expected-status: 204
      lazy: false
    exclude-filter: '(?i)(官网|官方|流量|剩余|到期|过期|expire|traffic|official|website)'

proxy-groups:
  - name: 美国-LB
    type: load-balance
    use: [nodes]
    filter: '(?i)(美国|美國|洛杉矶|洛杉磯|纽约|紐約|西雅图|西雅圖|圣何塞|聖荷西|硅谷|\bUSA?\b|United ?States|America)'
    url: https://www.gstatic.com/generate_204
    interval: 300
    expected-status: 204
    strategy: round-robin

  - name: 法国-LB
    type: load-balance
    use: [nodes]
    filter: '(?i)(法国|法國|巴黎|\bFR\b|France|Paris)'
    url: https://www.gstatic.com/generate_204
    interval: 300
    expected-status: 204
    strategy: round-robin

  - name: 德国-LB
    type: load-balance
    use: [nodes]
    filter: '(?i)(德国|德國|法兰克福|柏林|\bDE\b|Germany|Frankfurt)'
    url: https://www.gstatic.com/generate_204
    interval: 300
    expected-status: 204
    strategy: round-robin

  - name: 日本-LB
    type: load-balance
    use: [nodes]
    filter: '(?i)(日本|东京|東京|大阪|樱花|櫻花|\bJP\b|Japan|Tokyo|Osaka)'
    url: https://www.gstatic.com/generate_204
    interval: 300
    expected-status: 204
    strategy: round-robin

  - name: 新加坡-LB
    type: load-balance
    use: [nodes]
    filter: '(?i)(新加坡|狮城|獅城|\bSG\b|Singapore)'
    url: https://www.gstatic.com/generate_204
    interval: 300
    expected-status: 204
    strategy: round-robin

listeners:
  - name: crawler-us
    type: mixed
    listen: 127.0.0.1
    port: 18001
    proxy: "美国-LB"
    udp: true

  - name: crawler-fr
    type: mixed
    listen: 127.0.0.1
    port: 18002
    proxy: "法国-LB"
    udp: true

  - name: crawler-de
    type: mixed
    listen: 127.0.0.1
    port: 18003
    proxy: "德国-LB"
    udp: true

  - name: crawler-jp
    type: mixed
    listen: 127.0.0.1
    port: 18004
    proxy: "日本-LB"
    udp: true

  - name: crawler-sg
    type: mixed
    listen: 127.0.0.1
    port: 18005
    proxy: "新加坡-LB"
    udp: true

rules:
  - MATCH,DIRECT
```

`listeners[].proxy` 会把这个入口的流量直接交给指定组，不再走 `rules`；所以 `rules` 里的 `MATCH,DIRECT` 只影响 `mixed-port`，不会影响五个国家端口。这样做的代价是：从这些端口访问内网、局域网目标也会被代理；如果爬虫还要访问内部服务，改用下面的 `IN-NAME` 写法。

如果希望 `mixed-port` 也走池，把 `MATCH,DIRECT` 改成某个国家组，或另建一个包含全部节点的 `ALL-LB` 组；它和国家端口共享同一个组状态。

端口对应关系：

| 端口 | listener | 组 | 国家 |
| --- | --- | --- | --- |
| 18001 | `crawler-us` | `美国-LB` | 美国 |
| 18002 | `crawler-fr` | `法国-LB` | 法国 |
| 18003 | `crawler-de` | `德国-LB` | 德国 |
| 18004 | `crawler-jp` | `日本-LB` | 日本 |
| 18005 | `crawler-sg` | `新加坡-LB` | 新加坡 |

### 用 `IN-NAME` 时，规则顺序决定是否强制

如果不想让 listener 绑定 `proxy`，而是继续走 `rules`，可以用 `IN-NAME`。入口规则放在直连规则之前还是之后，效果不同。

强制该端口一律走该国（国内目标也不直连）：

```yaml
listeners:
  - name: crawler-us
    type: mixed
    listen: 127.0.0.1
    port: 18001
    udp: true

rules:
  - IN-NAME,crawler-us,美国-LB
  - RULE-SET,direct_domain,DIRECT
  - RULE-SET,cn_ip,DIRECT,no-resolve
  - MATCH,DIRECT
```

保留国内直连（只让非直连目标走该国）：

```yaml
rules:
  - RULE-SET,direct_domain,DIRECT
  - RULE-SET,cn_ip,DIRECT,no-resolve
  - IN-NAME,crawler-us,美国-LB
  - MATCH,DIRECT
```

`IN-NAME` 放在直连规则之前，国内目标也会被国家组接走；放在之后，国内目标先命中直连，剩下的才走国家组。规则集名称沿用现有模板，完整顺序见[按国家分组文档](./mihomo@基于模糊过滤规则自动分组代理组@按照代理所属国家分组.md#如果你想让不同爬虫走不同国家)。

## 轮换策略怎么选

| 策略 | 分配依据 | 适用场景 |
| --- | --- | --- |
| `round-robin` | 按新建连接顺序轮换 | 希望出口分散；同一条 keep-alive 连接内不换 |
| `consistent-hashing` | 目标域名的主域名（eTLD+1）或目标 IP | 同一站点固定出口，登录态稳定 |
| `sticky-sessions` | 源 IP + 目标，缓存 10 分钟 | 多台爬虫共用一个入口时保持短时粘性 |

几个容易忽略的细节：

- 不写 `strategy` 时默认是 `consistent-hashing`。
- `round-robin` 按连接轮换，不是按请求。`requests.Session`、HTTP keep-alive、HTTP/2 复用连接时，多条请求可能仍走同一个 IP。
- `hash-key: in-user` 只能和 `consistent-hashing` / `sticky-sessions` 一起用；它按 listener 认证用户固定出口，需要给 listener 配 `users`。`round-robin` 配 `hash-key` 会直接报错。
- `select` 组的选择是进程级全局状态。不要在并发爬虫里用 `PUT /proxies/{group}` 临时切节点；需要固定 worker 出口时，用独立 listener 或 `hash-key: in-user`。
- 两个端口共用同一个国家组时，它们共享轮询计数和健康状态；需要各自独立轮换就建两个组。

## 健康检查：组 URL 和 provider URL 都会参与

- provider 的 `health-check` 是默认任务：按 provider 的 `url` 测所有节点，结果写到每个节点的 `alive` / `delay`。
- 组用 `use` 引入节点并且显式写了 `url` 时，mihomo 会把组 URL 作为额外任务注册到 provider，并按组的 `filter` 限定节点。组 URL 和 provider URL 相同时不会重复注册，provider 的默认任务已经覆盖。
- `load-balance` 选择节点时看 `AliveForTestUrl(组URL)`；没有这个 URL 的记录时，回退到节点整体的 `alive`。
- 组没写 `url` 时，会继承第一个 provider 的 `health-check.url`。provider 也没有配置时，组会回退到默认测速地址，但不会把这个地址注册给 provider；provider 没有自己的测速任务，节点可能一直保持默认存活。池场景应显式配置 provider `health-check` 和组 `url`。
- 多个国家组用同一个测速 URL 时不会重复注册：URL 与 provider 默认 URL 相同就复用默认任务，不同的额外 URL 只保留一个任务并合并各组的 `filter`；五个国家组统一用 `gstatic` 不会产生五份重复测速。
- `lazy` 在组上只对 `proxies` 分支生效；`use` 引入的节点由 provider 的 `health-check.lazy` 控制。示例把 provider 的 `lazy` 设为 `false`，启动后按 300 秒全量测速；节点更多时可改回 `true`，用首请求失败重试或外部探针补足。
- 健康检查只证明节点能访问测速 URL，不证明目标站不封它。`gstatic` 返回 204，不代表目标站不返回 403/429/验证码；按目标域名统计成功率需要外层探针。
- 国家组筛成空组时，`empty-fallback` 默认是 `COMPATIBLE`，规则照样命中但连接失败，不会自动回落 `DIRECT`。要快速暴露问题可设 `empty-fallback: REJECT`；它只能填具体节点或内置策略，不能填另一个组。
- 全组测速失败时，`load-balance` 会退回列表第一个节点，仍可能连接失败；看 `/proxies` 和日志确认。

这些行为对应当前 Alpha 源码：[`adapter/outboundgroup/parser.go`](https://github.com/MetaCubeX/mihomo/blob/Alpha/adapter/outboundgroup/parser.go) 的 `addTestUrlToProviders`、[`adapter/adapter.go`](https://github.com/MetaCubeX/mihomo/blob/Alpha/adapter/adapter.go) 的 `AliveForTestUrl`、[`adapter/outboundgroup/loadbalance.go`](https://github.com/MetaCubeX/mihomo/blob/Alpha/adapter/outboundgroup/loadbalance.go) 的三种策略实现。

## 适用边界

| 需求 | 结论 | 说明 |
| --- | --- | --- |
| 固定端口固定国家 | 适合 | listener + 国家组，一个进程即可 |
| 运行中把端口 1 从美国切到法国 | 不适合 | listener 是静态配置；预建端口或重载配置 |
| 对外提供“领取一个代理”的 API | 不适合 | 没有租约、配额、计费；需要外层控制面 |
| 每请求强制换 IP | 不适合 | 轮换按连接；让客户端新建连接或轮换端口 |
| 每个节点一个独立端口 | 代价高 | 脚本生成 per-node listeners；100 个端口的配置和重载成本高 |
| 多租户、计费、限流 | 不适合 | listener 的 `users` 只做简单认证 |
| 按目标站质量调度 | 不适合 | 健康检查只看测速 URL；需要外层探针 |
| 链式落地 | 适合 | 节点级 `dialer-proxy` |

## 链式落地与 relay 迁移

需要“机场节点中转 + 自建落地”时，在落地节点上写 `dialer-proxy`：

```yaml
proxies:
  - name: landing
    type: ss
    server: landing.example.com
    port: 12345
    cipher: chacha20-ietf-poly1305
    password: "<password>"
    dialer-proxy: "前置组"
```

- `dialer-proxy` 只改变“怎么连到 landing 的服务器”，目标网站看到的仍是 landing 的出口 IP。
- `dialer-proxy` 的值可以是节点名或策略组名；最终出口是写了该字段的节点。
- 代理组上写 `dialer-proxy` 不会生效，当前内核会提示改到节点上。
- 整批 provider 节点都要走同一个前置时，用 `proxy-providers[].override.dialer-proxy`。
- `proxy-groups` 里的 `type: relay` 已移除；`type: gost-relay` 是另一种节点类型，不受影响。迁移细节见[官方 dialer-proxy 文档](https://wiki.metacubex.one/config/proxies/dialer-proxy/)。

## 验收

先确认端口在监听：

```powershell
Get-NetTCPConnection -LocalPort 18001,18002,18003,18004,18005 -State Listen
```

再看出口国家：

```powershell
curl.exe -x http://127.0.0.1:18001 https://www.cloudflare.com/cdn-cgi/trace
curl.exe -x http://127.0.0.1:18002 https://www.cloudflare.com/cdn-cgi/trace
```

返回里看 `ip=` 和 `loc=`；美国端口应为 `loc=US`，法国端口应为 `loc=FR`。Linux/macOS 把 `curl.exe` 换成 `curl`。

轮换验收：

```powershell
1..5 | ForEach-Object {
  curl.exe -s -x http://127.0.0.1:18001 https://www.cloudflare.com/cdn-cgi/trace |
    Select-String '^ip='
}
```

每次 `curl.exe` 都是新进程、新连接，`round-robin` 下 `ip=` 应发生变化；用 Python `requests.Session` 或 HTTP/2 复用连接时，可能连续几次仍是同一个出口。

查看实际链路：

```powershell
curl.exe -H "Authorization: Bearer <secret>" http://127.0.0.1:19090/connections
```

在返回的 `chains` 里看组名和节点名；入口绑定 `proxy` 时，连接记录里也能看到 listener 名称。需要看某个组的节点存活情况，用面板或 `/proxies`；也可以先手动触发一次 provider 测速：

```powershell
curl.exe -H "Authorization: Bearer <secret>" http://127.0.0.1:19090/providers/proxies/nodes/healthcheck
```

测速是异步的，触发后等几秒再看。国家过滤是否准确，最终以 `loc=` 为准；节点名写“美国”但实际落地在别处时，mihomo 不会纠正。

## 与仓库现有模板的关系

- `templates/spider_lb.template.yaml` 已经定义了国家组和 `crawler-*` listeners，并用 `IN-NAME` 分流；本文的 `proxy` 写法适合“这些端口只做出境、不希望规则把流量拉回直连”的独立调度配置。
- 现有 profile 覆盖三种策略：`round-robin`（`171xx`）、`consistent-hashing`（`172xx`）、`sticky-sessions`（`173xx`）；再做国家调度时，给新 profile 分配独立端口段，避免和现有实例冲突。
- 模板和清单的渲染、指纹校验、生成物位置见[配置模板与生成物文档](./mihomo@配置模板与生成物@render-profile渲染与校验.md)；不要手改 `*.generated.yaml`。

## 常见误区

- **端口绑组不等于固定 IP**：组内出口会按策略变化；要固定就绑叶子节点名。
- **`filter` 写“美国”不等于节点真的在美国**：它只匹配名字，用 `loc=` 抽查。
- **`round-robin` 不是每请求轮换**：它按连接轮换，keep-alive/HTTP/2 会复用。
- **listener 写了 `proxy` 就不再走 `rules`**：需要规则时改用 `IN-NAME`，并注意规则顺序。
- **`select` 组是进程级全局状态**：不要在并发任务里临时切换；用独立 listener 或 `hash-key: in-user`。
- **`relay` 组已经不能用**：链式代理改用节点级 `dialer-proxy`。

**一句话：mihomo 能把“端口 1 到美国、端口 2 到法国”这件事做好，前提是把它当池的前端和调度器，而不是当发号、租约和计费的代理池服务。**
