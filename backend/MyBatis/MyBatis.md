# MyBatis

[[backend/backend|返回上级：backend]] · [[main|返回知识主干]]

Java 持久层映射、Mapper、动态 SQL 与数据库访问。

## 问题目录

- [[backend/MyBatis/MyBatis#为什么 @Mapper 只定义了接口没有写实现类，就能被注入到 Service 并执行 SQL？|为什么 @Mapper 只定义了接口没有写实现类，就能被注入到 Service 并执行 SQL？]]
- [[backend/MyBatis/MyBatis#MyBatis 中预编译占位符与字符串拼接传参有什么区别？分别适用于什么场景？|MyBatis 中预编译占位符与字符串拼接传参有什么区别？分别适用于什么场景？]]
- [[backend/MyBatis/MyBatis#什么时候用 MyBatis XML 而不是注解？动态 SQL 如何配合实现多条件分页查询？|什么时候用 MyBatis XML 而不是注解？动态 SQL 如何配合实现多条件分页查询？]]
- [[backend/MyBatis/MyBatis#MyBatis XML 中什么情况下需要显式编写 resultMap？映射 Java record 时为什么推荐用 constructor？|MyBatis XML 中什么情况下需要显式编写 resultMap？映射 Java record 时为什么推荐用 constructor？]]
- [[backend/MyBatis/MyBatis#MyBatis XML 中 set 动态更新如何工作，与全字段 UPDATE 有什么区别？|MyBatis XML 中 set 动态更新如何工作，与全字段 UPDATE 有什么区别？]]

---

## 为什么 @Mapper 只定义了接口没有写实现类，就能被注入到 Service 并执行 SQL？

在 Spring Boot + MyBatis 项目中，Mapper 层通常只声明 `interface`（例如 `EventMapper`），不手写任何 `EventMapperImpl` 实现类，但 `EventService` 却可以通过构造器注入直接调用它并执行数据库 SQL。这背后串联了 **Java 接口多态**、**JDK 动态代理** 与 **Spring IoC/DI** 三个机制：

1. **启动期扫描 `@Mapper` 接口**：应用启动时，由 MyBatis Spring Boot Starter 自动配置的扫描机制（而非 Spring MVC）扫描带 `@Mapper`（或 `@MapperScan` 指定包下）的接口，而不是等待普通类实例化。
2. **运行时生成 JDK 动态代理对象**：MyBatis 为每个 Mapper 接口生成一个基于 **JDK 动态代理（Dynamic Proxy）** 的代理对象（运行时实现该接口），并借助 `MapperFactoryBean` 将该代理对象注册为 Spring 容器中的单例 Bean。
3. **依赖注入与多态调用**：Spring IoC 容器装配 `EventService` 时，按类型将这个代理 Bean 注入到 `private final EventMapper eventMapper` 字段中（参见 [[backend/SpringBoot/SpringBoot#Spring 容器、Bean、IoC 和 DI 分别是什么？不手动 new 对象时，Spring Boot 如何完成启动装配？|Spring IoC/DI 启动装配]]）。这里体现的正是 Java **多态**：字段声明的静态类型是接口 `EventMapper`，运行期实际指向的是 MyBatis 代理实例。
4. **方法拦截与 SQL 执行**：当业务代码调用 `eventMapper.findById(id)` 等方法时，调用会被代理对象拦截（底层由 `MapperProxy` 派发）；MyBatis 根据接口方法上的 `@Select` / `@Insert` / `@Update` / `@Delete` 注解，或按 **`namespace`（接口全限定名）+ `id`（方法名）** 匹配对应的 XML 映射找到 SQL，使用 `#{...}` 预编译参数通过 JDBC 发送给 MySQL 执行，最后将结果集自动映射回 Java 实体对象（如 `Event`、`List<Event>` 或 `Optional<Event>`）。

> **多参数绑定注意**：当 Mapper 方法有多个参数（如 `findUpcoming(@Param("now") LocalDateTime now, @Param("limit") int limit)`）时，显式添加 `@Param` 可以让 SQL 中的 `#{now}`、`#{limit}` 稳定绑定到对应入参，避免因编译参数名差异导致绑定失败。

---

## MyBatis 中预编译占位符与字符串拼接传参有什么区别？分别适用于什么场景？

MyBatis 提供 `#{}` 和 `${}` 两种传参语法，两者的核心区别在于**参数进入 SQL 的方式不同**：`#{}` 走 JDBC 预编译占位符，`${}` 走直接字符串拼接。

| 对比维度 | `#{}`（预编译占位符） | `${}`（字符串直接拼接） |
| --- | --- | --- |
| **底层机制** | 替换为 `?` 占位符，由 `PreparedStatement` 安全绑定参数值 | 在生成 SQL 时直接把变量文本拼进 SQL 语句 |
| **SQL 注入风险** | **安全**，用户输入仅作为数据值处理，不会改变 SQL 语法结构 | **存在 SQL 注入风险**，恶意输入可直接篡改 SQL 结构 |
| **类型与引号处理** | 自动根据 Java 类型做类型处理（字符串自动转义、加引号） | 原样拼接，不做引号和转义处理 |
| **适用场景** | 绝大多数参数传值场景（`WHERE` 条件、`INSERT` / `UPDATE` 字段值、`LIMIT` / `OFFSET` 等） | 极少数无法使用 `?` 占位的语法位置（如动态表名、动态排序列名 `ORDER BY ${sortColumn}`） |

**工程原则**：
- 默认一律使用 `#{}`。模糊查询中应写作 `title like concat('%', #{keyword}, '%')`，不要为了省事写成 `like '%${keyword}%'`。
- 确实需要使用 `${}`（例如支持前端选择排序字段）时，**必须在 Java 代码中做严格的白名单校验**，绝不把未经校验的用户输入直接拼入 SQL。

---

## 什么时候用 MyBatis XML 而不是注解？动态 SQL 如何配合实现多条件分页查询？

### 1. 注解与 XML 的适用边界

同一个 `@Mapper` 接口中，注解 SQL 与 XML SQL 可以共存：
- **注解（`@Select` / `@Update` 等）**：适合条件固定、结构简单的单表 CRUD（如按主键查询、单条条件更新）。
- **XML 映射文件**：适合**多条件可选组合筛选**、**复杂分页**以及**多表 `JOIN` 与结果集映射**；把 SQL 抽离到 `src/main/resources/mapper/*.xml` 中（配合 `mybatis.mapper-locations=classpath:mapper/*.xml` 扫描），既避免在 Java 字符串里拼条件，也便于复用公共 SQL 片段。

### 2. 动态 SQL 核心标签的作用

以 ReserveFlow 的活动多条件分页查询（`EventMapper.xml`）为例，查询条件 `status` 和 `keyword` 都是可选的：

```xml
<mapper namespace="com.reserveflow.mapper.EventMapper">

    <sql id="eventColumns">
        id, title, description, status, planned_at, start_time, duration_minutes
    </sql>

    <sql id="eventFilterCondition">
        <where>
            <if test="status != null and status != ''">
                and status = #{status}
            </if>
            <if test="keyword != null and keyword != ''">
                and title like concat('%', #{keyword}, '%')
            </if>
        </where>
    </sql>

    <select id="findPage" resultType="com.reserveflow.model.Event">
        select <include refid="eventColumns"/>
        from events
        <include refid="eventFilterCondition"/>
        order by id desc
        limit #{limit} offset #{offset}
    </select>

    <select id="countByCondition" resultType="long">
        select count(*)
        from events
        <include refid="eventFilterCondition"/>
    </select>

</mapper>
```

各标签的配合要点：
- **`<if test="...">`**：使用 OGNL 表达式按入参决定是否拼接该段条件（例如只传 `keyword` 时，完全不生成 `status` 条件）。
- **`<where>`**：智能处理 `WHERE` 子句——如果内部没有任何 `<if>` 命中，就不输出 `WHERE`；只要有条件命中，就自动补上 `WHERE` 并**剔除第一个条件前面多余的 `AND` 或 `OR`**，避免出现 `WHERE AND title LIKE ...` 这类语法错误。
- **`<sql>` 与 `<include>`**：将公共列名（`eventColumns`）和筛选条件（`eventFilterCondition`）抽成可复用片段。在分页查询中，让 `findPage` 与 `countByCondition` 共享同一个 `<sql>` 条件片段，能从结构上保证**当前页列表与总记录数 `total` 的筛选口径严格一致**，避免后期改了一个忘了改另一个。

### 3. 分页查询的常见工程细节

- **先查总数再短路**：Service 层先执行 `countByCondition`，如果 `total == 0` 直接返回空页（`items = []`、`totalPages = 0`），省去第二次 `findPage` 查询。
- **分页偏移与总页数**：`offset = (page - 1) * size`；总页数使用纯整数向上取整（如 `total > 0 ? (int) ((total - 1) / size + 1) : 0`），避免浮点精度误差与 `total + size - 1` 的溢出风险。
- **SQL 日志验证**：开发期在 `application.properties` 中配置 `logging.level.com.reserveflow.mapper=DEBUG`，可在控制台直接看到动态生成的预编译 SQL（`Preparing:`）与绑定参数（`Parameters:`），便于确认 `<where>` 和 `<if>` 是否按预期生效。

---

## MyBatis XML 中什么情况下需要显式编写 resultMap？映射 Java record 时为什么推荐用 constructor？

在 MyBatis XML 中，单表查询常见写法是直接指定 `resultType`，但在某些结果集映射场景下（尤其是映射到 Java `record` 或复杂关联结果时），显式声明 `<resultMap>` 更安全可控。

### 1. `resultType` 与 `<resultMap>` 的工作机制差异

- **普通实体类 + `resultType`**：普通 Java 类（如 `EventSession`）通常具备**无参构造器**和 **`setter` 方法**。MyBatis 执行查询后，先通过无参构造器创建实例，再依据结果集列名（配合 `map-underscore-to-camel-case=true` 自动将下划线转为驼峰）逐个调用对应的 `setter` 赋值。这种方式**不依赖 `SELECT` 列的排列顺序**。
- **Java `record` 的限制**：Java `record`（如 `EventSessionDetailResponse`）是不可变类型，**没有无参构造器，也没有 `setter`**，只提供按组件声明顺序接收全部字段的全参构造器。如果直接写 `resultType`，MyBatis 只能依赖构造器自动映射去匹配列与参数位置——一旦 SQL 中列的顺序发生调整，或相邻字段类型相同（例如多个 `String` 列），轻则运行时映射报错，重则出现字段值填反的隐蔽错误。

### 2. 用 `<resultMap>` + `<constructor>` 精准绑定

通过显式声明 `<resultMap>` 并在其中使用 `<constructor>`（`<idArg>` 标明主键列，`<arg>` 标明普通列），可以按**列名 + 显式 `javaType`** 精确绑定到 `record` 的全参构造器，既不受列顺序变动干扰，也能在配置期明确类型契约：

```xml
<resultMap id="sessionDetailResultMap" type="com.reserveflow.dto.EventSessionDetailResponse">
    <constructor>
        <idArg column="id" javaType="java.lang.Long"/>
        <arg column="event_id" javaType="java.lang.Long"/>
        <arg column="session_name" javaType="java.lang.String"/>
        <!-- 其余字段略 -->
        <arg column="event_title" javaType="java.lang.String"/>
        <arg column="event_status" javaType="java.lang.String"/>
    </constructor>
</resultMap>

<select id="findDetailById" resultMap="sessionDetailResultMap">
    select es.id, es.event_id, es.session_name, ...,
           e.title as event_title, e.status as event_status
    from event_sessions as es
    inner join events as e on es.event_id = e.id
    where es.id = #{id}
</select>
```

> **工程取舍**：如果查询返回的是带无参构造器和 `setter` 的普通 DTO 类，且 SQL 别名与驼峰属性名完全对应，直接用 `resultType` 更简洁；如果返回不可变的 Java `record`，推荐配合 `<resultMap>` + `<constructor>` 使用。

### 3. 除 Java `record` 外，哪些场景也需要 `<resultMap>`？

- **列名与属性名无法靠驼峰规则自动对齐**，且不想在每条 SQL 中重复写大量 `AS` 别名时。
- **嵌套对象与一对多集合映射**：多表 `JOIN` 查询需要将结果装配为嵌套对象（`<association>`）或一对多子列表（`<collection>`）时，必须通过 `<resultMap>` 描述层级关系。
- **需要指定自定义 `TypeHandler`**：例如枚举、JSON 字段等需要特殊类型转换时。

---

## MyBatis XML 中 set 动态更新如何工作，与全字段 UPDATE 有什么区别？

在实现 `PATCH` 局部更新接口时，客户端通常只传需要修改的少数几个字段，未传字段在请求对象中为 `null`。MyBatis XML 提供的 `<set>` 标签与 `<if>` 配合，专门用于生成只更新非空字段的动态 `UPDATE` 语句。

### 1. `<set>` + `<if>` 的核心机制

以 `EventSessionMapper.xml` 中的 `updateSelective` 为例：

```xml
<update id="updateSelective">
    update event_sessions
    <set>
        <if test="sessionName != null">
            session_name = #{sessionName},
        </if>
        <if test="location != null">
            location = #{location},
        </if>
        <if test="capacity != null">
            capacity = #{capacity},
        </if>
        <if test="remaining != null">
            remaining = #{remaining},
        </if>
        updated_at = #{updatedAt}
    </set>
    where id = #{id}
      and status = #{expectedStatus}
</update>
```

`<set>` 标签会完成两件事：
1. 在内部至少有一个赋值项时，自动在最前面补上 `SET` 关键字；
2. **自动剔除最后一个赋值项末尾多余的逗号 `,`**，避免因为动态省略后续 `<if>` 分支而产生 `SET session_name = ? WHERE ...` 之前的非法悬空逗号。

> **容易忽略的语法细节**：中间字段的逗号仍必须保留。例如只传入 `sessionName` 且末尾固定包含 `updated_at = #{updatedAt}` 时，实际生成的预编译 SQL 是：
> ```sql
> update event_sessions
> set session_name = ?, updated_at = ?
> where id = ? and status = ?
> ```
> 注意两点：第一，MyBatis 的 `#{}` 会编译为 JDBC 预编译占位符 `?`，不会直接把字符串字面量拼进 SQL（参见 [[backend/MyBatis/MyBatis#MyBatis 中预编译占位符与字符串拼接传参有什么区别？分别适用于什么场景？|预编译占位符与字符串拼接的区别]]）；第二，`updated_at` 建议由 Java 应用层传入 `LocalDateTime`，而不是在 SQL 中写死数据库函数 `NOW()`，既能避免应用与数据库时区偏差，也便于单元测试稳定校验。

### 2. 动态 `<set>` 更新与全字段 `UPDATE` 的对比

| 对比维度 | 动态 `<set>` 选择性更新 | 先读后合并的全字段 `UPDATE` |
| --- | --- | --- |
| **SQL 改动范围** | 仅向数据库写入本次非空变更列（外加 `updated_at`） | 无论改动几个字段，都将整行可写列重新覆盖一遍 |
| **并发覆盖面** | 较小，未传入的字段不会被旧快照覆盖（仍需配合 `WHERE` 条件守卫） | 较大，若两个请求并发修改不同字段，后写请求容易用旧值覆盖先写结果 |
| **适用场景** | 字段较多、不同状态允许修改不同子集的局部更新接口 | 字段极少、逻辑简单的实体更新 |

在 `WHERE` 子句中附加 `and status = #{expectedStatus}`，是为了防止应用层先读状态再落库之间的并发状态变更（详见 [[backend/MySQL/MySQL#为什么业务层已经校验了状态和条件，写库时还要在 UPDATE 的 WHERE 子句中做条件更新？|条件更新与 TOCTOU 防护]]）。
