# 06｜订单、商品文档和热门价格，分别该放哪儿？

**客户问：“我们本来就有 MySQL，别人说上云还要买 Cosmos DB 和 Redis。这三份数据谁说了算？”** 先在图上圈出**权威记录**：付款状态以订单数据库的已提交事务为准。其他组件只有在解决具体读写问题时才加入。

## 先选能正确读写订单的数据库

| 客户原来的数据和代码 | 候选资源 | 能否采用，要查什么 |
| --- | --- | --- |
| SQL Server 表、T-SQL 查询、现有驱动 | Azure SQL Database | 托管关系型数据库，支持事务。核对 SQL 语法、实例级功能、跨库依赖和迁移兼容性；必须控制 OS 或依赖不受支持功能时，另评估 SQL Server on VM |
| MySQL 应用和事务表 | Azure Database for MySQL Flexible Server | 保留熟悉的 MySQL 协议和生态；核对引擎版本、字符集、参数与连接数，用现有查询跑一遍 |
| PostgreSQL 应用，依赖特定扩展 | Azure Database for PostgreSQL Flexible Server | 检查支持的扩展、版本、角色权限和连接池，再用代表性查询验证结果及响应时间 |
| 商品属性差别很大，按商品或租户频繁读取文档，多地访问有明确要求 | Azure Cosmos DB（此例用 API for NoSQL） | 按文档访问并通过分区扩展。先确认常用查询、分区键、各区域读写和一致性要求；分区选择不当会出现热点或跨分区查询开销 |

迁移时，先在测试库还原一份脱敏样本，让应用走“连接 → 写入订单 → 提交事务 → 再读订单”。数据库能登录，只证明连接与认证成立；还要看驱动、查询结果、延迟和并发行为。托管服务分担引擎维护，客户仍负责数据模型、授权和查询设计。

## 客户说“热门商品页慢”，Redis 怎样与数据库配合？

~~~text
读商品 → 应用先查 Redis（内存缓存）
                ├─ 命中 → 返回缓存结果
                └─ 未命中 → 查权威数据库 → 写回带过期时间的缓存 → 返回
改价   → 先提交数据库更新 → 使对应缓存失效 → 后续读取重新加载
~~~

同一商品一分钟被查很多次时，重复读可以由缓存承担。代价是失效和更新之间可能短暂读到旧值。先和客户约定价格能旧多久、缓存失效失败如何重试、缓存暂不可用时数据库能否承担回源。订单提交时可按业务规则重新校验价格与库存。报价单里的“Redis”要核实具体产品，新项目可评估 Azure Managed Redis；已有 Azure Cache for Redis 的客户要核对现有层级和迁移安排。[Azure Managed Redis](https://learn.microsoft.com/zh-cn/azure/redis/overview) · [Azure Cache for Redis 产品生命周期](https://learn.microsoft.com/zh-cn/azure/azure-cache-for-redis/retirement-faq)

## 从一个数据点走到报价与验收

- **关系型库**问实例或 vCore、存储、IO、备份保留、是否要高可用或只读副本。两地访问慢，先测网络往返、连接池和慢查询，再判断加读副本是否解决问题。
- **Cosmos DB**问每种操作量和读写地域。预配吞吐看 RU/s（每秒请求单位），适用的无服务器模式看消耗的 RU；存储、区域复制等按配置核算。文档大小、索引和查询方式会改变每次操作消耗。
- **Redis**问热点数据大小、内存余量、吞吐、高可用和网络；先量缓存命中率、数据库读次数和响应延迟，再定尺寸。

**练习**：产品目录有十万件商品，但多数只读一次；同一笔下单又遇到锁等待。此时仅靠新增缓存能解决什么？它可能减少重复查询，对低重复度收益有限，也无法直接消除订单写事务的锁竞争。给客户的下一步是分开量“商品页读慢”和“提交订单写慢”。

迁移前可对照 [Azure SQL Database](https://learn.microsoft.com/zh-cn/azure/azure-sql/database/sql-database-paas-overview)、[MySQL 灵活服务器](https://learn.microsoft.com/zh-cn/azure/mysql/flexible-server/overview)、[PostgreSQL 灵活服务器](https://learn.microsoft.com/zh-cn/azure/postgresql/flexible-server/overview) 和 [Cosmos DB 分区设计](https://learn.microsoft.com/zh-cn/azure/cosmos-db/partitioning-overview)。返回[总目录](README.md)，或继续看[用户如何到达这些服务](07-web-entry.md)。
