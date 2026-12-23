# Azure 报价资源学习目录：客户的系统为什么这样搭

客户说“我们已经有虚拟机，只想在你们这里加防火墙”，第一张图上应该画什么？先画**谁要访问哪台机器，数据现在走哪条路**。能看见这条路，才知道防火墙该放在哪儿；知道它要处理多少数据，才知道报价还缺什么。

这套课沿用手册的“学一个概念、看一条路径、做一次验证、回答一个客户问题”。范围取自 Azure 报价工具的资源清单。第一遍只读下图和第 01 课，试着口述一笔订单；第二遍再沿着客户的问题选课。

## 一、先看全貌：一个用户下单，哪些东西真的参与？

~~~text
顾客的浏览器 ──HTTPS──► 商城应用 ──写订单──► 订单数据库
                         │
                         ├──读取商品图──► 文件或对象存储
                         └──提交发货任务──► 消息队列 ──► 仓库程序

沿途追问：谁能连？走公网还是私网？凭什么允许？哪里留下记录？
故障之后：订单能找回到几点？商城要多久才能重新接单？
~~~

箭头表示一次具体交互。用户也可以直接从内容分发网络取图片，那时图片请求就走另一条路。**先画客户确实有的箭头，每多放一个资源，就说出它改变了哪条箭头、拿掉后会出现什么现象。**

## 二、从简单到复杂的学习任务

| 阶段 | 按顺序读 | 读完亲手交出什么 |
| --- | --- | --- |
| 看懂一套系统 | [01 从一笔订单画出资源图](01-system-map.md) | 用客户的话给每条箭头标出动作，把已知条件和待问条件分开 |
| 看懂一条网络路径 | [02 一台 VM 为什么带出这么多资源](02-vm-network.md) → [03 异地 VM 能用 Azure 防火墙吗](03-hybrid-firewall.md) | 在同一张图上画出去程和回程，指出哪种流量会经过防火墙 |
| 选择运行和保存的位置 | [04 程序跑在哪里](04-app-platform.md) → [05 磁盘、对象和共享文件](05-storage.md) → [06 订单、文档和缓存](06-data.md) | 为一个已有应用选运行平台，为订单、图片和共享目录分别选保存方式 |
| 设计入口和权限 | [07 域名、内容分发、WAF 与 API 入口](07-web-entry.md) → [08 密钥、防护和监控](08-security-operations.md) | 跟踪同一客户的图片请求和订单请求，解释一次拒绝应该去哪查 |
| 应对高峰和故障 | [09 发货任务与点击事件](09-messaging.md) → [10 恢复一条订单与恢复整个站点](10-recovery.md) | 区分积压、重复处理、误删与区域停机，为每种情况选一项验证 |
| 把方案讲给客户 | [11 从架构图到报价说明](11-customer-proposal.md) | 提交一页含架构、成立条件、待确认用量和验收办法的客户答复 |

**手头正有客户在问？** “只给异地机器加防火墙”读 02 → 03。“伙伴要一个固定出口 IP”读 02 → 03 的出站场景。“已有数据库还要不要 Redis”读 06。“网站慢，客户说要加网关”读 07。“已有备份，能否承诺半小时开站”读 10。

## 三、从报价行反查课程

同一个中文“网关”会出现在好几行。反查时先确认客户说的动词，例如“打通两张网”“统一出公网”“检查网页请求”“限制接口调用次数”。

| 报价里会看到的资源或用量 | 先弄清什么 | 对应课 |
| --- | --- | --- |
| Virtual Machines、Managed Disks（系统盘、数据盘） | 谁维护系统，什么数据要比 VM 活得久 | [02](02-vm-network.md)、[05](05-storage.md) |
| VNet、Public IP、带宽与流量、NAT Gateway | 目标地址、下一跳、固定出站地址和按方向统计的 GB | [02](02-vm-network.md)、[11](11-customer-proposal.md) |
| VPN Gateway、Azure Firewall | 两地怎么互通，哪段通信需要审查 | [03](03-hybrid-firewall.md) |
| App Service、Azure Container Apps、Azure Kubernetes Service（AKS） | 谁管运行环境，谁管发布与扩缩容 | [04](04-app-platform.md) |
| Blob Storage、Azure Files、Azure NetApp Files | 应用用对象 API 还是挂载共享目录，有何性能要求 | [05](05-storage.md) |
| Azure SQL Database、Azure Database for MySQL / PostgreSQL、Azure Cosmos DB、Redis | 引擎兼容、事务、分区、缓存失效后去哪读 | [06](06-data.md) |
| CDN、Traffic Manager、Application Gateway WAF v2、API Management | 谁回答域名、谁缓存、谁检查 HTTP、谁管理 API 消费者 | [07](07-web-entry.md) |
| Microsoft Defender for Cloud、Azure Key Vault、监控与日志 | 谁可以取机密，谁给出风险建议，哪里查访问记录 | [08](08-security-operations.md) |
| Azure Service Bus、Azure Event Hubs | 一件工作由谁完成，一条事件有几组人要读 | [09](09-messaging.md) |
| Azure Backup、Azure Site Recovery | 恢复某个时间点的数据，还是在另一处接管运行 | [10](10-recovery.md) |
| 按量、预留、操作次数、超额与其他费用预留 | 哪些能按数量计算，哪些还缺客户用量，哪些只是预算假设 | [11](11-customer-proposal.md) |

## 四、怎么检验自己学会了

合上文档，用客户熟悉的系统讲两分钟：**现在怎么走 → 遇到了什么问题 → 加了哪个资源 → 哪个现象应该改变 → 用什么证据验收**。再问自己“如果客户只肯改一个地方，结论会变吗？”第 03 课用“只能改域名”演示这个问题，第 11 课给了完整交付示例。文中的地址、订单和用量都是练习设定；纸上推演可以先做，实际实验的结果另行记录。

想动手创建资源，可接着用原手册的 [VM 与网络基础](../01-foundation/08-VNet-Subnet-NSG-PublicIP概览.md)、[应用部署实验](../03-deployment-lab/04-ContainerApps部署SpringBoot.md) 和 [Azure 报价学习与实操手册](../11-pricing-presales/00-README.md)。
