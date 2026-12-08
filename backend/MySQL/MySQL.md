# MySQL

[[backend/backend|返回上级：backend]] · [[main|返回知识主干]]

关系型数据库基础、SQL 查询、表设计、索引和事务。

## 问题目录

- [[backend/MySQL/MySQL#SQL 基本语法|SQL 基本语法]]
- [[backend/MySQL/MySQL#MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？|MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？]]
- [[backend/MySQL/MySQL#为什么业务层已经校验了状态和条件，写库时还要在 UPDATE 的 WHERE 子句中做条件更新？|为什么业务层已经校验了状态和条件，写库时还要在 UPDATE 的 WHERE 子句中做条件更新？]]
- [[backend/MySQL/MySQL#编辑（UPDATE）记录做唯一性或时间区间重叠校验时，为什么必须排除自身 ID？|编辑（UPDATE）记录做唯一性或时间区间重叠校验时，为什么必须排除自身 ID？]]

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

---

## 为什么业务层已经校验了状态和条件，写库时还要在 UPDATE 的 WHERE 子句中做条件更新？

**因为应用层“先 `SELECT` 检查、再 `UPDATE` 写入”之间存在检查与使用时间差（TOCTOU，Time-Of-Check to Time-Of-Use）；仅靠应用层校验无法阻止并发请求在这个时间窗口内篡改记录状态。**

### 1. 应用层预检与数据库条件更新的分工

在业务接口（如重新开放场次 `CLOSED → OPEN` 或局部更新场次配置）中，工程上通常采用**“应用层先校验 + 数据库 `WHERE` 条件更新兜底”**的双层防线：

| 防线层级 | 典型做法 | 核心价值 |
| --- | --- | --- |
| **应用层预检** | 读取记录后依次检查状态、余票（$remaining > 0$）、时间下界与关联活动状态 | **快速失败（Fail-Fast）**，减少无效写库与锁竞争；同时能精准抛出细分业务错误码（例如区分“活动未发布”“已满员”“已过开场前 30 分钟截止线”） |
| **数据库条件更新** | 在 `UPDATE` 的 `WHERE` 子句中再次带上前置条件 | 借助 InnoDB 行级锁在写入瞬间原子校验不变量，**消除 TOCTOU 竞态窗口** |

### 2. 典型 SQL 写法与返回值处理

例如重新开放场次时，即便 Java 代码已检查过状态、余票与截止时间，落库 SQL 仍应写成：

```sql
update event_sessions
set status = 'OPEN', updated_at = #{updatedAt}
where id = #{id}
  and status = 'CLOSED'
  and remaining > 0
  and start_time > #{cutoffTime}
```

局部更新同理，通过 `where id = #{id} and status = #{expectedStatus}` 保护写入前提（例如仅允许在 `CLOSED` 状态下调整总名额，若在校验与写入间隙另一线程把场次并发取消或重新开放，该 `UPDATE` 受影响行数为 `0`）。

当条件更新返回受影响行数为 `0` 时，再按主键回查一次即可准确区分两种失败原因：
- 查不到记录 → 返回 `404 Not Found`（记录不存在或已被删除）；
- 查得到记录 → 返回 `409 Conflict`（状态或前置条件不满足，或发生并发变更）。

---

## 编辑（UPDATE）记录做唯一性或时间区间重叠校验时，为什么必须排除自身 ID？

**因为新建（`INSERT`）时数据库中尚不存在当前记录，而编辑（`UPDATE`）时当前记录已经在表中；如果不排除自身主键，查重 SQL 会把“自己”算作一条冲突记录，导致合法修改被误判为 `409 Conflict`。**

### 1. 常见踩坑场景

假设某活动下已有场次 `id = 2`，名称为“第二期”，地点为“A栋 301”，时间为 `14:00 - 16:00`：
- **同名校验**：如果管理员提交局部更新（哪怕传入相同名称，或在修改后触发名称查重），查询 `WHERE event_id = ? AND session_name = ?` 会直接命中 `id = 2` 自身。
- **时间重叠校验**：如果管理员把结束时间从 `16:00` 延长到 `16:30`，新时间窗口 `14:00 - 16:30` 与原窗口 `14:00 - 16:00` 天然重叠；若不排除 `id = 2`，一定会和自己冲突。

### 2. 正确的编辑态查重 SQL

编辑态查重与区间重叠检查必须显式附加 `AND id <> #{excludeId}`：

```sql
-- 同活动下同名检查（排除自身）
select count(*)
from event_sessions
where event_id = #{eventId}
  and session_name = #{sessionName}
  and id <> #{excludeId};

-- 同地点时间窗口重叠检查（排除已取消场次与自身）
select count(*)
from event_sessions
where location = #{location}
  and status <> 'CANCELLED'
  and id <> #{excludeId}
  and start_time < #{endTime}
  and end_time > #{startTime};
```

其中区间重叠的充要条件为 `existing.start_time < new.end_time AND existing.end_time > new.start_time`：使用严格不等号（`<` 和 `>`）可以允许相邻场次首尾相接（如 `10:00-11:00` 与 `11:00-12:00` 不算冲突）；排除 `status <> 'CANCELLED'` 表示已取消场次已释放场地。同时，同活动同名约束仍需依赖数据库唯一索引（如 `uk_sessions_event_name`）在并发写入时兜底。
