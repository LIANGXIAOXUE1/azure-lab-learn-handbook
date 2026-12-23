# 07｜客户说“网站慢，还要加防护”，应该在哪个入口做？

先请客户举一个慢请求。商品图片重复下载、域名选到了远端站点、结算 API 写库慢，用户都可能说“网页卡”。三个现象需要看的证据不同。

## 两种请求，两条路

~~~text
商品图：浏览器 → CDN 边缘缓存 ─命中→ 返回同一张图
                             └未命中→ 源站（如 Blob）→ 回填后返回

下单：  浏览器 → 区域网站入口（可用 Application Gateway WAF v2）→ 订单应用
伙伴：  伙伴系统 → API Management → 订单 API → 订单数据库
~~~

图中的入口可以独立采用。若合作方 API 同时需要 Web 防护和消费者配额，可设计“客户端 → WAF → API Management → 后端”。要验证所选层级的网络接入能力、证书与主机名、后端可达性，并限制其他直达入口。网站静态图一般无需经过 API 配额策略。

| 名称 | 它在哪一步工作，为什么要放这里 | 怎么验证、怎么估用量 |
| --- | --- | --- |
| Traffic Manager | 依据 DNS 查询、路由策略和端点健康状况返回合适端点。浏览器随后直接连接该端点；可用于多区域入口选择 | 查域名解析、探测状态和 DNS 缓存时间（TTL）。切换影响后续解析，已有连接和客户端缓存不会立刻迁移。核对 DNS 查询和监测端点 |
| CDN（内容分发网络） | 边缘节点缓存可复用内容，使后续图片请求就近返回，减少回源。新项目按目标云核对可购买的 CDN 产品，例如 Azure Global 的 Azure Front Door Standard/Premium | 对同一可缓存对象请求两次，结合边缘日志看缓存状态、源站读取次数、外发 GB 和请求量。订单、私人内容要单独配置缓存策略 |
| Application Gateway WAF v2 | 区域性 HTTP(S) 反向代理。网关接收请求，按主机或路径选择健康后端；WAF 在转发前评估 Web 规则。检查 HTTPS 内容需要在网关终止 TLS，可再加密连接后端 | 看侦听器、证书、后端池与健康探测。Detection（检测）记录匹配；Prevention（阻止）按规则动作执行。核对运行时长、容量单位和日志 |
| API Management（APIM） | 伙伴先访问 API 网关，网关按策略验证令牌、限流或配额，再转发后端。不同合作方可以有不同调用额度 | 用授权的测试客户调用一个已发布 API，比对网关请求记录、适用策略和后端调用。核对所选层级的固定容量或调用量、网络特性与日志 |

## 为什么 WAF 不能替代应用里的权限检查？

WAF 能看到发给网关的 HTTP 请求，并按通用或自定义 Web 规则处理。某位合法用户有没有权查看订单 123，却取决于订单属于谁、用户的角色及业务规则。这些事实由应用掌握。Azure Firewall 还能处理经它路由的网络流量，适合第 03 课那种跨网段和出站控制。三个检查点看到的信息各不相同。

## 客户问：“海外访问慢，要 CDN 还是 Traffic Manager？”

如果商品图从同一远端源站反复下载，先测图片大小、缓存性和用户地域，CDN 可减少跨远距离的重复下载。如果已经在两地部署完整站点，想让新连接去合适的健康站点，Traffic Manager 可在 DNS 层做选择，数据同步和会话仍需应用处理。如果慢在下单写数据库，两者都应排在定位服务端耗时之后。

**纸上测试**：假设首个请求和后一个请求拿到同一张公开图片，第二次边缘命中。这两次都可能产生边缘到用户的流量，但只有未命中那次需要取源。若图片 URL 每次都带不同参数，检查缓存键与权限设计，再估算命中率。

参考[流量管理器的工作原理](https://learn.microsoft.com/zh-cn/azure/traffic-manager/traffic-manager-how-it-works)、[Front Door 与 CDN 对照](https://learn.microsoft.com/zh-cn/azure/frontdoor/front-door-cdn-comparison)、[Application Gateway WAF](https://learn.microsoft.com/zh-cn/azure/web-application-firewall/ag/ag-overview) 和 [API Management](https://learn.microsoft.com/zh-cn/azure/api-management/api-management-key-concepts)。返回[总目录](README.md)。
