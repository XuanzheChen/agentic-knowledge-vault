# MyBatis

[[backend/backend|返回上级：backend]] · [[main|返回知识主干]]

Java 持久层映射、Mapper、动态 SQL 与数据库访问。

## 问题目录

- [[backend/MyBatis/MyBatis#为什么 @Mapper 只定义了接口没有写实现类，就能被注入到 Service 并执行 SQL？|为什么 @Mapper 只定义了接口没有写实现类，就能被注入到 Service 并执行 SQL？]]

---

## 为什么 @Mapper 只定义了接口没有写实现类，就能被注入到 Service 并执行 SQL？

在 Spring Boot + MyBatis 项目中，Mapper 层通常只声明 `interface`（例如 `EventMapper`），不手写任何 `EventMapperImpl` 实现类，但 `EventService` 却可以通过构造器注入直接调用它并执行数据库 SQL。这背后串联了 **Java 接口多态**、**JDK 动态代理** 与 **Spring IoC/DI** 三个机制：

1. **启动期扫描 `@Mapper` 接口**：应用启动时，MyBatis Spring Boot Starter 会扫描带 `@Mapper`（或 `@MapperScan` 指定包下）的接口，而不是等待普通类实例化。
2. **运行时生成 JDK 动态代理对象**：MyBatis 为每个 Mapper 接口生成一个基于 **JDK 动态代理（Dynamic Proxy）** 的代理对象（运行时实现该接口），并借助 `MapperFactoryBean` 将该代理对象注册为 Spring 容器中的单例 Bean。
3. **依赖注入与多态调用**：Spring IoC 容器装配 `EventService` 时，按类型将这个代理 Bean 注入到 `private final EventMapper eventMapper` 字段中（参见 [[backend/SpringBoot/SpringBoot#Spring 容器、Bean、IoC 和 DI 分别是什么？不手动 new 对象时，Spring Boot 如何完成启动装配？|Spring IoC/DI 启动装配]]）。这里体现的正是 Java **多态**：字段声明的静态类型是接口 `EventMapper`，运行期实际指向的是 MyBatis 代理实例。
4. **方法拦截与 SQL 执行**：当业务代码调用 `eventMapper.findById(id)` 等方法时，调用会被代理对象拦截（底层由 `MapperProxy` 派发）；MyBatis 根据接口方法上的 `@Select` / `@Insert` / `@Update` / `@Delete` 注解（或对应的 XML 映射）找到对应 SQL，使用 `#{...}` 预编译参数通过 JDBC 发送给 MySQL 执行，最后将结果集自动映射回 Java 实体对象（如 `Event`、`List<Event>` 或 `Optional<Event>`）。

> **多参数绑定注意**：当 Mapper 方法有多个参数（如 `findUpcoming(@Param("now") LocalDateTime now, @Param("limit") int limit)`）时，显式添加 `@Param` 可以让 SQL 中的 `#{now}`、`#{limit}` 稳定绑定到对应入参，避免因编译参数名差异导致绑定失败。
