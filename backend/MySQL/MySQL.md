# MySQL

[[backend/backend|返回上级：backend]] · [[main|返回知识主干]]

关系型数据库基础、SQL 查询、表设计、索引和事务。

## 问题目录

- [[backend/MySQL/MySQL#SQL 基本语法|SQL 基本语法]]
- [[backend/MySQL/MySQL#MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？|MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？]]
- [[backend/MySQL/MySQL#为什么业务层已经校验了状态和条件，写库时还要在 UPDATE 的 WHERE 子句中做条件更新？|为什么业务层已经校验了状态和条件，写库时还要在 UPDATE 的 WHERE 子句中做条件更新？]]
- [[backend/MySQL/MySQL#编辑（UPDATE）记录做唯一性或时间区间重叠校验时，为什么必须排除自身 ID？|编辑（UPDATE）记录做唯一性或时间区间重叠校验时，为什么必须排除自身 ID？]]
- [[backend/MySQL/MySQL#LEFT JOIN 做聚合统计时，COUNT 计数、ON 与 WHERE 以及 GROUP BY 有哪些常见误区？|LEFT JOIN 做聚合统计时，COUNT 计数、ON 与 WHERE 以及 GROUP BY 有哪些常见误区？]]
- [[backend/MySQL/MySQL#SQL 中 WHERE 与 HAVING 有什么区别？查询的书写顺序与逻辑执行顺序是什么？|SQL 中 WHERE 与 HAVING 有什么区别？查询的书写顺序与逻辑执行顺序是什么？]]
- [[backend/MySQL/MySQL#如何阅读 MySQL EXPLAIN 执行计划？范围条件截断、覆盖索引与小表放弃索引如何判断？|如何阅读 MySQL EXPLAIN 执行计划？范围条件截断、覆盖索引与小表放弃索引如何判断？]]
- [[backend/MySQL/MySQL#采用逻辑外键时，删除或取消父记录为什么要在 Service 层做跨表保护？单表条件更新的边界在哪里？|采用逻辑外键时，删除或取消父记录为什么要在 Service 层做跨表保护？单表条件更新的边界在哪里？]]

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

---

## LEFT JOIN 做聚合统计时，COUNT 计数、ON 与 WHERE 以及 GROUP BY 有哪些常见误区？

在做“保留主表记录、汇总子表统计值”（如查询所有活动及其场次数与名额）的查询时，通常需要使用 `LEFT JOIN` 配合 `GROUP BY`。其中最容易出错的有四个点：

### 1. `COUNT(*)` 与 `COUNT(列名)` 的区别

`LEFT JOIN` 在右表没有匹配记录时，**仍会保留左表该行，并将右表所有列补为 `NULL`**（例如没有任何场次的活动 4，连接后的中间结果里仍有 1 行 `e.id = 4, es.id = NULL`）。

- `COUNT(*)` 统计的是**结果行数**，会把这 1 行全 `NULL` 的补齐行计入，导致 0 场次活动被错算为 `1`；
- `COUNT(es.id)` 只统计**指定列非 `NULL` 的行数**，会自动跳过 `NULL`，正确得到 `0`。

### 2. 右表过滤条件写在 `ON` 还是 `WHERE`

以“查询所有活动及其 `OPEN` 状态场次数（无 `OPEN` 场次的活动也保留并显示 `0`）”为例：

- **写在 `ON` 中**（`LEFT JOIN event_sessions es ON e.id = es.event_id AND es.status = 'OPEN'`）：过滤发生在**连接匹配阶段**，只拿 `OPEN` 场次去匹配左表；匹配不上的活动（无论是 0 场次，还是全部场次均为 `CLOSED`）依然会保留并补 `NULL`。
- **写在 `WHERE` 中**（`WHERE es.status = 'OPEN'`）：过滤发生在 **`LEFT JOIN` 生成中间表之后**，`es.status` 为 `NULL` 或非 `OPEN` 的整行都会被直接丢弃，相当于把 `LEFT JOIN` 退化为 `INNER JOIN`。

### 3. 多口径条件聚合：`SUM(CASE WHEN ...)`、`COUNT` 与 `COALESCE`

当一条 SQL 需要同时汇总多个不同口径（例如总场次数、`OPEN` 场次数、未取消场次总名额）时，不能在 `ON` 中直接筛掉其他状态，应使用 `CASE WHEN ... THEN ... ELSE ... END`（注意必须以 `END` 闭合）做条件聚合：

```sql
select
    e.id,
    e.title,
    e.status,
    count(es.id) as total_sessions,
    coalesce(sum(case when es.status = 'OPEN' then 1 else 0 end), 0) as open_sessions,
    coalesce(sum(case when es.status <> 'CANCELLED' then es.capacity else 0 end), 0) as total_capacity,
    coalesce(sum(case when es.status <> 'CANCELLED' then es.remaining else 0 end), 0) as total_remaining
from events as e
left join event_sessions as es on e.id = es.event_id
group by e.id, e.title, e.status
order by e.id desc;
```

其中容易混淆的细节有三个：

- **不要写 `COUNT(CASE WHEN 条件 THEN 1 ELSE 0 END)`**：`0` 不是 `NULL`，`COUNT` 会把 `1` 和 `0` 全部当作有效行计入。条件计数应写作 `SUM(CASE WHEN 条件 THEN 1 ELSE 0 END)`，或省略 `ELSE` 子句（不满足时默认返回 `NULL`）写作 `COUNT(CASE WHEN 条件 THEN 1 END)`。
- **数值累加必须用 `SUM`**：统计 `capacity`、`remaining` 之和时不能用 `COUNT`，否则只是在数行数。另在 SQL 三值逻辑中，当右表补 `NULL` 时 `NULL <> 'CANCELLED'` 的结果是 `UNKNOWN` 而非 `TRUE`，会安全落入 `ELSE 0`。
- **用 `COALESCE(expr, 0)` 给 `SUM` 兜底**：`COALESCE(a, b, ...)` 是 ANSI SQL 标准函数，从左到右返回第一个不为 `NULL` 的值（全为 `NULL` 才返回 `NULL`），类似 Java 的 `Objects.requireNonNullElse(x, 0)`。`COUNT` 遇到全 `NULL` 会返回 `0`，但 **`SUM` 遇到全 `NULL` 或空集时返回 `NULL`**，不兜底可能导致接口输出 `null` 或应用层计算触发 `NullPointerException`。相比 MySQL 方言 `IFNULL(a, 0)`，`COALESCE` 支持任意多个参数且跨数据库通用。

> **书写与兼容提醒**：MyBatis XML 中 `<` 属于标签起始字符，`<>` 需转义为 `&lt;&gt;`；表名统一使用小写（Linux 生产环境下的 MySQL 默认区分表名大小写）；连接键要核对主外键对应关系（如 `e.id = es.event_id`，避免误写成 `e.id = es.id`）。

### 4. 有无 `GROUP BY` 决定“返回 0 行还是 1 行”

容易把“结果集有多少行”和“计数值是 `0` 还是 `1`”混为一谈：

| SQL 场景 | 返回行数 | 原因与接口语义 |
| --- | --- | --- |
| `SELECT COUNT(es.id) ... WHERE e.id = 999`（**无** `GROUP BY`） | 1 行（值为 `0`） | 无 `GROUP BY` 时，SQL 把整个空集合视作 1 组做聚合 |
| `... WHERE e.id = 999 GROUP BY e.id, ...`（**有** `GROUP BY`，主表无该记录） | 0 行 | `WHERE` 过滤后剩 0 行，无法形成分组；MyBatis 映射为 `Optional.empty()`，接口返回 `404` |
| `... WHERE e.id = 4 GROUP BY e.id, ...`（**有** `GROUP BY`，主表存在但 0 场次） | 1 行（计数为 `0`） | `LEFT JOIN` 保留 1 行并形成 1 个分组；此时由 `COUNT(es.id)` 跳过 `NULL` 得到 `0`，接口返回 `200` |

简言之：**`GROUP BY` 决定“有没有这一行”，`COUNT(es.id)` 决定“这一行里的数是 `0` 还是 `1`”。** 另外在 MySQL 8.4 默认开启 `ONLY_FULL_GROUP_BY` 时，按主键 `e.id` 分组允许 `SELECT` 中出现函数依赖于主键的同表列（如 `e.title`），但为兼容非主键分组与其他数据库，稳妥习惯是将所有非聚合列写全到 `GROUP BY` 中（不要误写到 `ORDER BY`）。

---

## SQL 中 WHERE 与 HAVING 有什么区别？查询的书写顺序与逻辑执行顺序是什么？

两者的根本差异在于**执行时机不同**：`WHERE` 在分组之前过滤单条原始记录，`HAVING` 在分组和聚合计算之后过滤分组结果。

### 1. 书写顺序与逻辑执行顺序

- **书写顺序**：`SELECT` → `FROM / JOIN ... ON` → `WHERE` → `GROUP BY` → `HAVING` → `ORDER BY` → `LIMIT`
- **逻辑执行顺序**：`FROM / JOIN ... ON` → `WHERE` → `GROUP BY` → 聚合计算（`COUNT` / `SUM` 等） → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

正因为 `WHERE` 执行在 `GROUP BY` 和聚合计算之前，此时各分组的 `COUNT(...)` 尚未算出，所以**聚合条件（如 `COUNT(re.id) >= 2`）不能写在 `WHERE` 中，必须写在 `GROUP BY` 之后的 `HAVING` 中**。

### 2. 核心对比

| 对比维度 | `WHERE` | `HAVING` |
| --- | --- | --- |
| **执行时机** | 分组（`GROUP BY`）之前 | 分组与聚合计算之后 |
| **过滤对象** | 单条原始行 | 分组后的聚合结果 |
| **能否使用聚合函数** | 不能 | 可以 |
| **对性能的影响** | 尽早裁剪无效数据，且有机会命中索引 | 仅过滤已完成分组聚合的数据，不应代替 `WHERE` 做普通字段过滤 |

### 3. 多表关联示例

查询已发布活动中有效预约数不少于 2 条的活动时，不需要先把两张表包成子查询（如果确实使用派生表子查询，MySQL 要求必须为其指定别名），直接连续 `INNER JOIN` 即可：

```sql
select e.id as event_id, e.title, count(re.id) as active_reservation_count
from events as e
inner join event_sessions as es on e.id = es.event_id
inner join reservations as re on es.id = re.session_id
where e.status = 'PUBLISHED'
  and re.status in ('PENDING', 'CONFIRMED')
group by e.id, e.title
having count(re.id) >= 2
order by e.id asc;
```

其中 `e.status` 与 `re.status` 属于单行字段过滤，放在 `WHERE`；统计的是预约数量，计数列优先写 `count(re.id)` 而非 `count(es.id)`，语义更准确，也避免后续改为 `LEFT JOIN` 时误计为场次数。

---

## 如何阅读 MySQL EXPLAIN 执行计划？范围条件截断、覆盖索引与小表放弃索引如何判断？

在联合索引原理（参见 [[backend/MySQL/MySQL#MySQL 联合索引为什么遵循最左前缀原则？跳过最左列时还能命中索引吗？|最左前缀原则]]）的基础上，`EXPLAIN` 用于观察 MySQL 优化器实际选择的访问路径。

### 1. 最常用的 5 组列

| 列名 | 含义 | 常见判断要点 |
| --- | --- | --- |
| `type` | 访问类型（从快到慢） | `const` > `eq_ref` > `ref` > `range` > `index`（扫描整棵索引树）> `ALL`（全表扫描） |
| `possible_keys` / `key` | 候选索引 / 实际选用的索引 | `possible_keys` 非空而 `key` 为 `NULL` 时，需结合数据量与选择性排查原因 |
| `key_len` | 实际用于 B+Tree 定位的索引前缀字节数 | 用于判断联合索引命中了前几列（`utf8mb4` 下 `NOT NULL` 列示例：`BIGINT` 占 8 字节，`VARCHAR(32)` 占 $32 \times 4 + 2 = 130$ 字节，`DATETIME` 占 5 字节） |
| `rows` / `filtered` | 预估扫描行数 / 条件过滤后剩余比例（%） | `rows` 越小、`filtered` 越接近 100 越好 |
| `Extra` | 额外执行信息 | `Using index` 表示覆盖索引免回表；`Using index condition` 表示索引下推（ICP）；`Using where` 表示在 Server 层继续过滤；`Using temporary` / `Using filesort` 表示使用了临时表或额外排序 |

### 2. 范围条件会截断后续列的有序定位

在 `event_sessions` 的 `idx_sessions_status_start (status, start_time)` 索引中，条目先按 `status` 排序，`status` 相同时才按 `start_time` 排序：

```text
('CANCELLED', 12-17)
('CLOSED',    12-06)
('CLOSED',    12-23)
('OPEN',      12-12)
('OPEN',      12-13)
('OPEN',      12-15)
```

- **等值 + 范围**（`status = 'OPEN' AND start_time > NOW()`）：先固定在 `'OPEN'` 区间内，区间内部 `start_time` 连续有序，两列都能参与 B+Tree 定位，`key_len` 为 $130 + 5 = 135$。
- **范围在左**（`status <> 'CANCELLED' AND start_time < ?`）：`<>` 属于范围条件，会同时跨过 `'CLOSED'` 和 `'OPEN'` 两组，跨组后 `start_time` 整体不再有序，因此只能用第 1 列 `status` 划定范围，`key_len` 退化为 `130`。

**联合索引列序原则**：将**等值查询（`=`）且区分度高的列放在前面**，将**范围查询（`>`、`<`、`<>`、`BETWEEN`）列放在后面**；避免把低区分度的 `status <> 'CANCELLED'` 放在高选择性等值列或时间范围列之前截断定位。

### 3. 覆盖索引免回表实测对比

对于同地点时间区间重叠查询（`SELECT COUNT(*) FROM event_sessions WHERE location = ? AND status <> 'CANCELLED' AND start_time < ? AND end_time > ?`），新增联合索引 `idx_sessions_location_time (location, start_time, end_time, status)` 后，在 MySQL 8.4 本地库（6 条样例数据）上的 `EXPLAIN` 对比如下：

| 状态 | 选用索引 `key` | `key_len` | `rows` | `filtered` | `Extra` |
| --- | --- | --- | --- | --- | --- |
| 优化前 | `idx_sessions_status_start` | `130` | `6` | `16.67%` | `Using index condition; Using where` |
| 优化后 | `idx_sessions_location_time` | `607` | `2` | `33.33%` | `Using where; Using index` |

其中 `607` 对应 `location`（$150 \times 4 + 2 = 602$ 字节）加 `start_time`（5 字节）。因为 `SELECT COUNT(*)` 所需的 `location`、`start_time`、`end_time`、`status` 全在索引树中，查询无需回表（`Extra` 出现 `Using index`）。又因为 InnoDB 二级索引的叶子节点会自动附带主键值 `id`，编辑态排除自身的 `AND id <> #{excludeId}` 查询同样可以命中该索引并免回表。

### 4. 为什么 `possible_keys` 有索引，最终 `key` 却是 `NULL`

MySQL 使用**基于成本的优化器（CBO，Cost-Based Optimizer）**，而非“只要存在索引就强制使用”。InnoDB 最小读取单位是 1 个 16KB 数据页；当表里只有几行测试数据时，整张表不足一页，直接全表扫描配合内存 Hash Join（MySQL 8.0+）的成本低于反复检索二级索引并回表。

因此，**在开发库只有极少量数据时看到 `type = ALL`、`key = NULL`（但 `possible_keys` 非空），不能直接断定索引建错或 SQL 写坏**。例如同一条活动聚合 SQL，全表汇总 4 个活动、6 个场次时优化器选择了 `ALL` + Hash Join；加上 `WHERE e.id = 1` 查单条活动时，即切换为 `e` 表 `const`（`PRIMARY`）+ `es` 表 `ref`（`uk_sessions_event_name`）。

---

## 采用逻辑外键时，删除或取消父记录为什么要在 Service 层做跨表保护？单表条件更新的边界在哪里？

全库采用逻辑外键（不在 DDL 中声明 `FOREIGN KEY`）意味着 MySQL **不会**自动拦截破坏跨表引用关系的写操作，一致性责任需要由应用层承担。

### 1. 删除父记录的引用保护

如果直接对已有场次的活动执行 `DELETE FROM events WHERE id = 1`，MySQL 不会报错，`event_sessions` 中原有记录会成为 `event_id` 悬空的**孤儿记录**。这会导致隐蔽的数据分裂：单表查询接口（如 `GET /api/sessions/upcoming`）依然能查出该场次，而通过 `INNER JOIN events` 拼装所属活动信息的详情接口（如 `GET /api/sessions/{id}`）却会因为匹配不到父活动而返回 `404`。

因此 Service 层删除父记录前应按以下顺序防护：
1. 先查询父记录是否存在，不存在直接返回 `404`；
2. 再统计子表关联记录总数（如 `countByEventId(id)`，通常包含已取消的历史场次以保留历史关联），若大于 `0` 则拒绝物理删除并返回 `409 Conflict`；
3. 确认无关联记录后再执行删除。

### 2. 取消父记录联动子表的执行顺序

当业务选择“取消活动时联动取消名下 `OPEN` / `CLOSED` 场次”时，应**先对父表执行条件更新**（如 `cancelIfActive(id, now)`），确认受影响行数大于 `0` 后，再用同一时间戳 `now` **批量更新子表活跃场次**（如 `cancelActiveByEventId(id, now)`），而不是先取消子表再取消父表：

- **避免误伤子表**：如果活动不存在（`404`）或已处于 `CANCELLED`（`409`），第一步返回 `0` 即抛出异常退出，不会对子表发起无效或破坏性修改；
- **缩小并发窗口**：先将活动状态变为 `CANCELLED`，能尽早拦截后续新建场次或重新开放场次的请求（它们要求所属活动为 `PUBLISHED`），减少出现“已取消活动下残留活跃场次”这一状态不一致的概率。

### 3. 单表条件更新的并发边界

在 `UPDATE` 的 `WHERE` 子句中附加状态守卫（参见 [[backend/MySQL/MySQL#为什么业务层已经校验了状态和条件，写库时还要在 UPDATE 的 WHERE 子句中做条件更新？|条件更新与 TOCTOU 防护]]），**只能消除单表内的竞态窗口，无法自动保护跨表不变量**：

- 例如重新开放场次 `open(id)` 时，应用层先读取 `events.status = 'PUBLISHED'`，随后执行 `openIfClosed` 条件更新——该 `UPDATE` 只检查并锁定 `event_sessions` 单表行，未锁定 `events` 行，极端并发下仍可能与“取消活动”交错；
- 同理，在尚未引入 `@Transactional` 时，`cancel(id)` 的两次跨表 `UPDATE` 各自独立自动提交，若第二步失败不会自动回滚第一步；`deleteById(id)` 的“先统计子表、再删除父表”之间也仍存在并发新增子记录的时间差。此类跨表原子性与竞态问题需要在事务阶段结合数据库事务与锁定读（如 `SELECT ... FOR UPDATE`）统一治理。
