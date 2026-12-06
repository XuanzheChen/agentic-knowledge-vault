# MySQL

[[backend/backend|返回上级：backend]] · [[main|返回知识主干]]

关系型数据库基础、SQL 查询、表设计、索引和事务。

## 问题目录

- [[backend/MySQL/MySQL#SQL 基本语法|SQL 基本语法]]
- [[backend/MySQL/MySQL#MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？|MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？]]

---

## SQL 基本语法

参考资料：[菜鸟教程：SQL 教程](https://www.runoob.com/sql/sql-tutorial.html)。

> 待补充：当前先保留学习资料入口，之后按具体语法问题整理笔记。

---

## MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？

**常规情况下不能直接走该联合索引进行范围/等值定位，根本原因在于 InnoDB 联合索引的 B+Tree 是按索引列从左到右逐级排序组织的。**

### 1. B+Tree 底层排序机制

以 `event_sessions` 表上的联合索引 `idx_sessions_event_status_start (event_id, status, start_time)` 为例，B+Tree 中索引键的排列规则是：
1. 先整体按最左列 `event_id` 从小到大排序；
2. 只有在 `event_id` 相同的节点范围内，记录才按 `status` 排序；
3. 只有在 `event_id` 和 `status` 都相同时，记录才按 `start_time` 排序。

因此，如果查询条件只写了 `WHERE status = 'OPEN' AND start_time > NOW()` 而缺少 `event_id`，在整个索引树中 `status = 'OPEN'` 的记录是分散在各个不同 `event_id` 分支下的，**全局并不连续有序**，MySQL 无法通过 B+Tree 二分查找直接定位到这些记录。

### 2. 常见匹配边界与例外

| 查询条件 | 是否命中 `(event_id, status, start_time)` | 说明 |
| --- | --- | --- |
| `event_id = 1` | 命中（1 列） | 满足最左前缀 |
| `event_id = 1 AND status = 'OPEN'` | 命中（2 列） | 连续最左两列等值匹配 |
| `event_id = 1 AND status = 'OPEN' AND start_time > NOW()` | 命中（前 2 列定位 + 第 3 列范围扫描） | 还可触发**索引下推（ICP，`Using index condition`）**减少回表 |
| `event_id = 1 AND start_time > NOW()` | 仅第 1 列用于定位 | 跳过中间列 `status`，`start_time` 无法继续用于 B+Tree 范围定位，但可能在索引层过滤 |
| `status = 'OPEN' AND start_time > NOW()` | 常规不命中 | 缺少最左列 `event_id`，全局无序 |

> **版本边界补充**：MySQL 8.0+ 引入了 **索引跳跃扫描（Index Skip Scan）** 优化——当最左列区分度极低（唯一值非常少）时，优化器可能自动枚举最左列的所有取值并拼接后续列条件来复用该联合索引。但在业务表索引设计中不应依赖这一特性。

### 3. 工程设计取舍

如果业务中同时存在两类高频查询：
- 按活动查询场次：`WHERE event_id = ? AND status = ? ORDER BY start_time`
- 全局查询即将开始的开放场次：`WHERE status = 'OPEN' AND start_time > ? ORDER BY start_time`

由于第二类查询缺少 `event_id`，仅靠 `(event_id, status, start_time)` 无法满足高效检索，因此需要额外维护一条以 `status` 开头的索引 `idx_sessions_status_start (status, start_time)`。索引设计应始终围绕实际高频查询的过滤条件与排序方向，而不是盲目只建一条大联合索引。
