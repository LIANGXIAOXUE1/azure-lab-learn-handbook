# Azure 报价资源学习目录

## 一、从什么问题开始

客户说“我有一台服务器”，你先要能指出三件事：程序在哪运行，数据存在哪里，别人怎样连到它。有了这张图，才说得清为什么要加某个资源，以及什么情况下原来的配置已经够用。

**第一次读，先只看[总论：从一台服务器到一套云系统](00-overview.md)。** 用一张报修单理解计算、存储和网络，再看下方目录。遇到“异地虚拟机加防火墙”的问题，按第一、二阶段顺序读，最后一篇才把两地连起来。

## 二、每篇怎样学

沿用原手册的[学习原则](../../README.md)。每篇资源课先说**是什么**，给出一个客户遇到的具体问题；接着讲**解决什么、怎么解决**，把请求或数据从头走一遍；最后做一个小实验，读懂预期现象，练习排查和客户答复。实际操作后，可在[实践记录页](practice.md)记下自己的结果。

先尝试这个判断：同一条路上的请求，增加资源前会发生什么，配置后哪一步会改变？如果只能说“提升安全”或“提高性能”，回到该篇第三节，找出它具体做了哪个动作。

## 三、按阶段学

### 第一阶段 · 一台 VM 怎样运行、保存和通信

先看机器和盘，再跟着客户端的一次访问认识地址、路线和规则。原手册的 VM、网络和 NSG 实验都能接着使用。

1. [虚拟机 VM：程序在哪运行](01-foundation/01-vm.md)
2. [托管磁盘 Managed Disks：重启后文件在哪里](01-foundation/02-disk.md)
3. [虚拟网络 VNet、子网与路由：请求下一步往哪走](01-foundation/03-vnet.md)
4. [公网 IP 与私网 IP：到底给客户哪个地址](01-foundation/04-public-ip.md)
5. [网络安全组 NSG：谁能连到哪个端口](01-foundation/05-nsg.md)
6. [带宽与流量：100 Mbps 和每月多少 GB](01-foundation/06-bandwidth.md)

**通过标准**：在一台测试 VM 上指出系统盘、私网地址和下一跳。给“网页打不开”列出一个网络原因和一个应用原因，并说出怎样区分。

### 第二阶段 · 把两个地方连起来，再决定在哪里检查

下面几篇各解决一个动作。拿到“我要一个网关”的需求时，先听清客户要固定出口、连接两个私网、集中检查连接，还是保护网站。

1. [NAT Gateway：哪些 VM 共用一个公网出口](02-network-security/01-nat.md)
2. [VPN Gateway：两个私网怎样经隧道连接](02-network-security/02-vpn.md)
3. [Azure Firewall：一条连接怎样被允许或拒绝](02-network-security/03-firewall.md)
4. [Application Gateway WAF v2：怎样检查网页请求](02-network-security/04-waf.md)
5. [组合案例：原云的 VM 能用 Azure 防火墙吗](02-network-security/05-remote-vm.md)

**通过标准**：给同一台异地 VM 画出“Azure 应用查它”“公网用户访问它”“它主动出网”三种访问。任选一种，说清要谁改什么、怎样证明流量确实受检查。

### 第三阶段 · 网站、API 和容器跑在哪里

1. [App Service：发布网站，谁来维护底层系统](03-app/01-app-service.md)
2. [Azure Container Apps：镜像怎样变成可访问的服务](03-app/02-container-apps.md)
3. [Azure Kubernetes Service（AKS）：什么时候需要管理容器集群](03-app/03-aks.md)

**通过标准**：给同一个后端程序选一种运行方式，说明谁管理 OS、谁发布版本和怎样验证网站就绪；客户换成“必须装系统驱动”时，再判断 VM 是否更合适。

### 第四阶段 · 磁盘、对象和共享目录怎样选

1. [Blob Storage：让两台应用看到同一张照片](04-storage/01-blob.md)
2. [Azure Files：旧软件如何继续使用共享目录](04-storage/02-files.md)
3. [Azure NetApp Files：企业文件卷怎样验证性能](04-storage/03-netapp.md)

**通过标准**：面对“我要存 500 GB”，能再问一句“用本地卷、对象接口还是文件共享读写”，并能拿实际客户端验证选择。需要 VM 块设备就回看第一阶段的托管磁盘。

### 第五阶段 · 业务记录存在哪里，缓存又做什么

1. [Azure SQL Database：两张订单表怎样一起写成功](05-data/01-sql.md)
2. [Azure Database for MySQL：现有 MySQL 网站怎样接托管库](05-data/02-mysql.md)
3. [Azure Database for PostgreSQL：迁移为什么先查扩展](05-data/03-postgresql.md)
4. [Azure Cosmos DB：文档怎样按分区键查找](05-data/04-cosmos.md)
5. [Redis：同一件商品为什么不用每次都读数据库](05-data/05-redis.md)

**通过标准**：画出缓存未命中时的一次查询，指出业务认哪一份数据为准。为现有数据库选择候选服务时，能说出一个必须验证的兼容条件。

### 第六阶段 · 用户从哪里进，是什么在变慢

1. [CDN 内容分发：为什么缓存能减少回源](06-entry/01-cdn.md)
2. [Traffic Manager：两地网站如何用 DNS 选择端点](06-entry/02-traffic-manager.md)
3. [API Management：合作方怎样分别获得接口配额](06-entry/03-apim.md)

**通过标准**：在“打开商品图”和“提交订单”两次请求上标注 DNS、缓存、网站与 API。给每一项写明它是否看得见实际请求，以及应该去哪里验证。

### 第七阶段 · 身份、风险和运行证据

1. [Key Vault：应用怎样拿到机密](07-operations/01-key-vault.md)
2. [Microsoft Defender for Cloud：如何知道哪些配置要改进](07-operations/02-defender.md)
3. [Azure Monitor 与 Log Analytics：昨天失败的一单怎么查](07-operations/03-monitor.md)

**通过标准**：把“没有取机密权限”“发现资源风险”“订单接口超时”分别交给正确的记录或服务。能给客服一条按请求时间和标识排查的办法。

### 第八阶段 · 高峰时接得住，故障后回得来

1. [Service Bus：仓库离线，发货任务放哪里](08-messages-recovery/01-service-bus.md)
2. [Event Hubs：两组程序怎样各读一遍同一批事件](08-messages-recovery/02-event-hubs.md)
3. [Azure Backup：怎样找回误删前的数据](08-messages-recovery/03-backup.md)
4. [Azure Site Recovery：站点中断后怎样接管业务](08-messages-recovery/04-site-recovery.md)

**通过标准**：说明一条发货任务何时算处理完成；再给一笔订单分别写出“最多允许丢多少数据”和“中断后多久必须恢复接单”。

### 第九阶段 · 把资源解释成一份客户能核对的报价

[综合练习：给异地库存系统加防护怎样报价](09-presales/01-quote.md)。沿着第二阶段的图，列出现有资源、新增资源、固定费用、流量、操作、监控和超出估量的费用。按中国区或 Global 的实际区域与合同核数。

**通过标准**：能为每一项费用指出它解决的具体问题、成立条件、计量单位和验收证据。接下来可进入原手册的[报价学习与实操](../11-pricing-presales/00-README.md)。
