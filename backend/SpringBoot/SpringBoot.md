# SpringBoot

[[backend/backend|返回上级：backend]] · [[main|返回知识主干]]

Spring Boot 应用结构、依赖注入、配置与 Web 开发。

## 问题目录

- [[backend/SpringBoot/SpringBoot#Spring 容器、Bean、IoC 和 DI 分别是什么？不手动 new 对象时，Spring Boot 如何完成启动装配？|Spring 容器、Bean、IoC 和 DI 分别是什么？不手动 new 对象时，Spring Boot 如何完成启动装配？]]
- [[backend/SpringBoot/SpringBoot#为什么优先使用构造器注入，而不是在字段上直接使用 @Autowired？|为什么优先使用构造器注入，而不是在字段上直接使用 @Autowired？]]
- [[backend/SpringBoot/SpringBoot#Spring Boot 中 Controller 与 Service 为什么要分层？典型分层代码骨架怎么组织？|Spring Boot 中 Controller 与 Service 为什么要分层？典型分层代码骨架怎么组织？]]
- [[backend/SpringBoot/SpringBoot#Spring Boot 常用的 Web 与分层注解分别起什么作用，如何配合工作？|Spring Boot 常用的 Web 与分层注解分别起什么作用，如何配合工作？]]
- [[backend/SpringBoot/SpringBoot#一个 GET /api/events/search?keyword=java 请求发到 Spring Boot 后，依次经过哪些组件和层次，最后怎么变成 JSON 返回的？|一个 GET /api/events/search?keyword=java 请求发到 Spring Boot 后，依次经过哪些组件和层次，最后怎么变成 JSON 返回的？]]
- [[backend/SpringBoot/SpringBoot#Spring MVC 中静态路径与路径变量如何匹配？参数类型错误和 @Valid 校验失败分别在什么时候被拦截？|Spring MVC 中静态路径与路径变量如何匹配？参数类型错误和 @Valid 校验失败分别在什么时候被拦截？]]
- [[backend/SpringBoot/SpringBoot#Spring Boot 中为什么自定义业务异常通常继承 RuntimeException，并通过 @RestControllerAdvice 统一处理？|Spring Boot 中为什么自定义业务异常通常继承 RuntimeException，并通过 @RestControllerAdvice 统一处理？]]
- [[backend/SpringBoot/SpringBoot#实现 PATCH 局部更新接口时，为什么必须先把请求字段合并到原记录再做跨字段校验？|实现 PATCH 局部更新接口时，为什么必须先把请求字段合并到原记录再做跨字段校验？]]
- [[backend/SpringBoot/SpringBoot#Spring Boot 中纯单元测试（JUnit 5 + Mockito）与 Web 层切片测试（@WebMvcTest + MockMvc）有什么区别？|Spring Boot 中纯单元测试（JUnit 5 + Mockito）与 Web 层切片测试（@WebMvcTest + MockMvc）有什么区别？]]
- [[backend/SpringBoot/SpringBoot#Spring Boot 开发中常见的启动、编译与路由报错原因是什么，如何排查？|Spring Boot 开发中常见的启动、编译与路由报错原因是什么，如何排查？]]

---

## Spring 容器、Bean、IoC 和 DI 分别是什么？不手动 new 对象时，Spring Boot 如何完成启动装配？

### 核心概念映射（Python / 工程视角）

| Spring 概念 | 本质定义 | 工程直觉类比 |
| :--- | :--- | :--- |
| **Spring 容器（`ApplicationContext`）** | 应用启动时运行的全局对象工厂与注册表 | 启动入口维护的全局 `registry = {}` 对象字典 |
| **Bean** | 由 Spring 容器创建并管理生命周期的普通 Java 对象实例（默认单例） | 存放在 `registry` 中的具体服务实例 |
| **控制反转（IoC, Inversion of Control）** | 对象创建权从业务代码上交给框架，不再手动到处 `new` | 交给框架启动生命周期统一初始化依赖 |
| **依赖注入（DI, Dependency Injection）** | 类只声明所需依赖，框架在启动装配时自动传入对应 Bean | 类似 FastAPI 的 `Depends(...)` 或通过 `__init__` 注入实例 |

### 不写 `new` 服务也能运行的完整执行链路

程序并非没有创建对象，而是由 Spring 在**启动期通过 Java 反射（Reflection）**统一完成实例化与装配，并在**运行期复用单例 Bean**：

1. **入口扫描**：运行 `mvn spring-boot:run` 后，主启动类上的 `@SpringBootApplication`（内含 `@ComponentScan`）从主包向下扫描所有类文件。
2. **登记图纸**：发现带 `@Service`、`@RestController` 等注解的类时，先将其元信息封装为 `BeanDefinition` 登记进容器。
3. **反射建对象**：容器按依赖顺序，先通过反射创建无依赖或底层依赖的 Bean（如 `GreetingService`），放入单例缓存池（本质为线程安全的 `ConcurrentHashMap`）。
4. **构造器装配**：创建 `HelloController` / `EventController` 时，容器发现其唯一构造器需要对应的 Service 参数（Spring 4.3+ 单构造器可省略 `@Autowired`），从单例池按类型取出 Bean 自动注入，并将接口路径注册进路由表（`HandlerMapping`）。
5. **运行期复用**：内嵌 Tomcat 监听 `8080` 端口；收到 HTTP 请求后，`DispatcherServlet` 查路由表直接复用启动期已建好的单例 Controller 与 Service，内置 Jackson 自动将返回对象序列化为 JSON。

> **易混表述注意**：像 `EventService` 这类 Bean，是由 **Spring IoC 容器（`ApplicationContext`）** 在**启动期**通过反射创建并托管，并在装配 `EventController` 时就通过构造器完成 DI 注入（而不是在运行期“调用方法时才注入”，也不是由负责 HTTP 路由的 `DispatcherServlet` 扫描创建）；表述时也应避免笼统说成“注入到 JVM 创建”。

---

## 为什么优先使用构造器注入，而不是在字段上直接使用 @Autowired？

在 Spring 4.3+ 中，如果一个 Bean 只有一个构造器，甚至可以省略 `@Autowired`，容器会自动使用该构造器完成依赖注入。工程上优先采用构造器注入而非字段注入，主要有三方面原因：

- **支持 `final` 不可变**：依赖字段可以声明为 `final`，在对象构造完成后即锁定，避免运行期被意外修改或因未初始化出现空指针异常。
- **依赖显式透明**：构造器参数列表就是该类的完整依赖清单；如果参数过多，能第一时间暴露类的职责膨胀，提示需要拆分。
- **单元测试友好**：编写单元测试时无需启动 Spring 容器，直接 `new Controller(mockService)` 即可传入模拟依赖完成测试。

---

## Spring Boot 中 Controller 与 Service 为什么要分层？典型分层代码骨架怎么组织？

### 为什么要将 Controller 与 Service 分层

- **职责边界清晰**：Controller 专注处理 HTTP 协议、路由映射与参数/响应转换；Service 专注业务逻辑、校验规则与流程编排。
- **隔离数据层变化**：业务与数据访问被封装在 Service 及其下层之后，即使底层存储从内存集合切换为 [[backend/MyBatis/MyBatis|MyBatis]] + [[backend/MySQL/MySQL|MySQL]]，Controller 层也无需改动。
- **便于复用**：同一套业务逻辑可以被多个不同的 Controller 或入口复用，避免重复代码。
- **利于独立测试**：可以脱离 Web 层单独对 Service 的业务规则编写单元测试，也可以通过 Mock Service 单独测试 Controller。
- **便于统一事务控制**：后续接入数据库后，可以直接在 Service 层方法上统一使用 `@Transactional` 管理事务边界。

### 典型分层代码骨架（内存版示例）

以简单的 `Event` 资源查询为例，最小分层结构由模型层、业务层和控制层组成：

- **数据模型（`model/Event.java`）**：使用 Java 21 `record` 定义不可变实体，ID 使用包装类型 `Long`：
  ```java
  public record Event(Long id, String title, String location, int capacity) {}
  ```
- **业务层（`service/EventService.java`）**：标注 `@Service`，暂用内存 `List<Event>` 保存模拟数据；查询不到目标数据时抛出 `ResponseStatusException(HttpStatus.NOT_FOUND, ...)` 返回标准 `404`。
- **控制层（`controller/EventController.java`）**：通过构造器注入 `EventService`，仅负责接收 `@PathVariable Long id` 并调用 `eventService.findById(id)`，不直接操作底层数据。

---

## Spring Boot 常用的 Web 与分层注解分别起什么作用，如何配合工作？

### 常用注解速查

| 注解 | 标注位置 | 作用说明 |
| :--- | :--- | :--- |
| `@RestController` | Controller 类 | 等价于 `@Controller + @ResponseBody`：注册为处理 HTTP 请求的 Bean，且方法返回值直接序列化为 JSON 写入响应体 |
| `@RequestMapping("/api")` | Controller 类 | 为整个类设置统一 URL 路径前缀 |
| `@GetMapping("/{id}")` | Controller 方法 | 限定仅接收 HTTP `GET` 请求，并将路径拼接在类前缀之后 |
| `@RequestParam` | 方法参数 | 提取 URL 查询参数（如 `/api/hello?name=Java`），默认必填（`required = true`），可配置 `defaultValue` |
| `@PathVariable` | 方法参数 | 提取 URL 路径占位符（如 `/api/events/1` 中的 `1`），并自动完成类型转换（如转成 `Long`） |
| `@Service` | Service 类 | `@Component` 的语义化派生注解：框架层面注册为 Bean 托管，架构层面标明属于业务逻辑层 |

### 关键注解的协作要点

- **`@RestController` 的核心差异**：不只是把类交给 Spring 容器托管为 REST Controller，关键在于它组合了 `@Controller` 与 `@ResponseBody`，使控制器方法的返回值不再走视图模板解析，而是直接序列化为 JSON 写入 HTTP 响应体。
- **`@GetMapping("/{id}")` 与 `@PathVariable` 的配合**：`@GetMapping("/{id}")` 负责限定 HTTP 方法为 `GET`，并将 `/{id}` 拼接到类级 `@RequestMapping` 前缀之后形成完整路由；匹配成功后，`@PathVariable` 负责从路径占位符中提取对应片段，并自动做类型转换（例如转为 `Long`）后绑定给方法参数。
- **`@Service` 的双重语义**：在架构语义上标明该类属于业务逻辑层；在框架机制上让 Spring 扫描并将其托管为单例 Bean——无论该 Service 是否还依赖其他下层组件，容器都会在启动期按依赖顺序自动完成创建与装配。

---

## 一个 GET /api/events/search?keyword=java 请求发到 Spring Boot 后，依次经过哪些组件和层次，最后怎么变成 JSON 返回的？

### 初步理解

原始口述梳理的要点如下：

> Spring Boot 和 MyBatis 首先通过 `DispatcherServlet` 把标注了 `@Mapper`、`@Service` 和 `@RestController` 的类作为 Bean，按依赖顺序实例化并存入单例池；收到 API 请求后，Spring Boot 按注解把请求派发给对应实例的方法，输入的 JSON 对象会被反序列化成 `record` 或其他对象，再交给 Controller 所调用的 Service 实例使用。

这段理解已经准确抓住了后端运行的两个基本阶段（启动期按依赖顺序实例化 Bean 放入单例池、请求期按注解路由派发给 Controller 并交由 Service 处理），但存在两处关键混淆，且尚未展开后半程的数据查询与 JSON 响应返回。

### 关键纠偏（参考说明）

#### 1. 启动装配由 IoC 容器（`ApplicationContext`）负责，而非 `DispatcherServlet`

| 阶段 | 核心负责组件 | 实际完成的工作 |
| --- | --- | --- |
| 应用启动期 | **Spring IoC 容器（`ApplicationContext`）** | 扫描 `@RestController`、`@Service`，并配合 [[backend/MyBatis/MyBatis|MyBatis]] 为 `@Mapper` 接口生成 JDK 动态代理实现类；按依赖拓扑顺序（`Mapper` → `Service` → `Controller`）实例化 Bean 并存入单例池 |
| 请求处理期 | **Spring MVC 前端控制器（`DispatcherServlet`）** | 接收进入应用的 HTTP 请求，查询路由映射（`HandlerMapping`），将请求派发给容器中已创建好的对应 Controller Bean 和目标方法 |

简言之：**管对象创建与依赖注入的是 `ApplicationContext`，管 HTTP 请求路由与派发的是 `DispatcherServlet`。**

#### 2. `GET` 查询参数绑定与 `POST / PATCH` JSON 反序列化是两条不同路径

- **`GET /api/events/search?keyword=java`**：没有 JSON 请求体，参数位于 URL 查询字符串中。Spring MVC 看到方法参数上的 `@RequestParam` 后，会直接从查询串提取 `keyword="java"` 并绑定为 `String keyword`。
- **`POST / PATCH` 带请求体的接口**：请求体为 JSON 文本且参数标注了 `@RequestBody` 时，才会由消息转换器（`HttpMessageConverter`，默认底层实现为 Jackson）把 JSON 反序列化为 `record` 或普通 Java DTO 对象（若同时标注了 `@Valid`，会在进入 Controller 方法前触发参数校验）。

### 完整执行链路（参考说明）

结合 ReserveFlow 中的 `EventController` → `EventService` → `EventMapper` 链路，请求从进入到返回依次经过以下 5 个环节：

```text
HTTP GET /api/events/search?keyword=java
  ↓
1. 内嵌 Tomcat → DispatcherServlet → HandlerMapping（匹配到 EventController 的 @GetMapping("/search")）
  ↓
2. 参数解析：@RequestParam 从 URL 查询串提取 keyword="java" 绑定给方法参数
  ↓
3. EventController → EventService（业务校验：判空/空白抛 400，执行 trim()）
  ↓
4. EventService → EventMapper（MyBatis JDK 动态代理对象）→ JDBC 预编译 SQL → MySQL
  ↓
5. MySQL 结果行映射为 List<Event> → 原路返回 Controller → @RestController 触发 Jackson 序列化为 JSON 响应
```

1. **请求接入与路由匹配**：内嵌 Web 容器（Tomcat）接收 HTTP 请求并交给 `DispatcherServlet`，后者借助 `HandlerMapping` 找到匹配 `GET /api/events/search` 的 `EventController` Bean 及其方法。
2. **查询参数绑定**：`HandlerAdapter` 负责调用目标方法并解析 URL 查询参数 `?keyword=java`，按 `@RequestParam` 将字符串 `"java"` 绑定为方法入参。
3. **控制层调用业务层**：`EventController` 不直接处理业务规则，而是调用启动期经构造器注入的 `EventService` 单例 Bean；`EventService` 完成业务校验（如检查 `keyword` 为 `null` 或空白时抛出 `400 Bad Request`，并对关键字执行 `trim()`）。
4. **业务层经代理访问数据库**：`EventService` 调用 `EventMapper` 接口方法；运行时实际执行的是 MyBatis 通过 JDK 动态代理生成的代理实现类（如 `jdk.proxy2.$Proxy...`）。代理拦截方法调用后读取对应 SQL（如 `where title like concat('%', #{keyword}, '%')`），以预编译参数绑定 `#{keyword}` 发给 MySQL 执行，并将查询结果行映射回 `List<Event>`。
5. **序列化为 JSON 返回客户端**：`List<Event>` 沿 `EventMapper` → `EventService` → `EventController` 返回；由于类上标注了 `@RestController`（等价于 `@Controller` + `@ResponseBody`），Spring MVC 调用 Jackson（`HttpMessageConverter`）将 `List<Event>` 序列化为 JSON 文本写入 HTTP 响应体，最终由 Tomcat 返回给客户端。

---

## Spring Boot 开发中常见的启动、编译与路由报错原因是什么，如何排查？

以下记录了实践中最容易遇到的四类典型报错及其排查线索：

1. **Maven 插件命令拼写错误（`NoPluginFoundForPrefixException`）**：将 `mvn spring-boot:run` 误输为 `mvn sprint-boot:run` 时，Maven 在解析插件前缀阶段就会报错，此时代码本身尚未进入编译阶段。
2. **基本类型 `long` 与包装类型 `Long` 混用（编译报错：`无法取消引用long`）**：如果在 `Event` 中将 `id` 定义为基本类型 `long`，而在 `EventService` 中调用了 `event.id().equals(id)`，会因基本类型不是对象、无法调用方法而编译失败。后端实体 ID 应统一使用包装类型 `Long`（同时也兼容数据入库前 `id` 为 `null` 的场景）。
3. **路径参数与查询参数混用导致 `404`**：对声明了 `@GetMapping("/{id}")` 的接口发送 `GET /api/events?id=1` 时，Spring 匹配路由只看路径部分 `/api/events`，不会把查询参数当作路径占位符，因而返回 `404`；正确请求格式应为 `GET /api/events/1`。
4. **遗漏 `@Service` 等托管注解导致启动注入失败**：如果注释掉或忘记添加 `@Service`，应用启动时会抛出 Bean 缺失错误（`required a bean of type '...' that could not be found`），这是排查依赖注入失败的首要线索。

---

## Spring MVC 中静态路径与路径变量如何匹配？参数类型错误和 @Valid 校验失败分别在什么时候被拦截？

当同一个 Controller 下同时存在 `@GetMapping("/search")`、`@GetMapping("/upcoming")` 和 `@GetMapping("/{id}")` 时，Spring MVC 的路由匹配与参数校验遵循明确的阶段顺序：

### 1. 静态路径优先于路径变量模板

URL 中由 `/` 分隔的各部分称为**路径段（path segment）**。Spring MVC 的 `HandlerMapping` 在匹配路由时遵循**“精确静态路径优先于路径变量模板”**的原则，因此：
- 请求 `GET /api/events/search?keyword=test` 会优先匹配 `@GetMapping("/search")`，而不会误命中 `@GetMapping("/{id}")`。
- 请求 `GET /api/events/upcoming` 同理会优先匹配 `@GetMapping("/upcoming")`。

### 2. 路由匹配只看路径结构，参数类型转换在匹配之后执行

**常见误区**：容易误以为请求 `GET /api/events/abc` 时，因为 `"abc"` 无法转成 `Long`，Spring 会回退去匹配 `GET /api/events`（`getAllEvents`）。

**实际机制**：
1. `GET /api/events` 路径后没有额外路径段，结构上与 `/api/events/abc` 根本不匹配。
2. 路由匹配阶段**只检查 HTTP 方法与 URL 路径结构，不检查参数类型**。`/api/events/abc` 符合 `/api/events/{id}` 的路径结构，因此仍然先路由到 `getEventById(@PathVariable Long id)`。
3. 进入**参数解析与类型转换**阶段后，Spring 尝试将 `"abc"` 转换为 `Long` 失败，直接抛出 `MethodArgumentTypeMismatchException`（默认对应 `400 Bad Request`），不会回退尝试其他方法，也不会进入 Controller 方法体。

### 3. `@Valid` 校验失败同样在进入方法体之前拦截

对于带有 `@Valid @RequestBody CreateEventRequest request` 的接口（如 `POST /api/events`），Spring MVC 先由 Jackson 将 JSON 反序列化为 DTO 对象，紧接着根据 `@NotBlank`、`@Size`、`@Min` 等约束执行 Bean Validation：
- 仅在 DTO 字段上标注约束注解不会自动生效，必须在 Controller 方法参数上配合 `@Valid`（或 `@Validated`）。
- 校验不通过时直接抛出 `MethodArgumentNotValidException`（`400 Bad Request`），**在进入 Controller 方法体之前就会被拦截**，不会调用下游的 Service 和 Mapper。

---

## Spring Boot 中为什么自定义业务异常通常继承 RuntimeException，并通过 @RestControllerAdvice 统一处理？

### 1. 为什么业务异常通常继承 `RuntimeException` 而不是 `Exception`

Java 异常体系中，`Exception` 分为直接继承 `Exception` 的**受检异常（Checked Exception，如 `IOException`、`SQLException`）**和继承 `RuntimeException` 的**非受检异常（Unchecked Exception）**。后端业务异常几乎一律继承 `RuntimeException`，主要基于两项工程原因：

- **避免 `throws` 污染整条调用链**：如果业务异常是受检异常，一旦 Service 抛出，编译器会强制要求调用方要么就地 `try-catch`，要么在方法签名上层层声明 `throws`，而且在 `Optional.orElseThrow(...)` 等 Lambda 表达式中处理受检异常非常繁琐。继承 `RuntimeException` 后，异常可以干净地沿调用栈向上冒泡，交由 Web 层统一接管。
- **契合 Spring 事务默认回滚机制**：Spring 的 `@Transactional` 默认**只对 `RuntimeException` 和 `Error` 自动触发数据库事务回滚**；如果抛出受检 `Exception` 且未显式配置 `rollbackFor`，事务默认不会回滚。

### 2. 为什么将异常处理抽离到 `@RestControllerAdvice`

早期快速原型中，常会在 Service 层直接抛出 `ResponseStatusException(HttpStatus.NOT_FOUND, ...)`。随着项目演进，这种写法会带来两个问题：
- **业务层与 Web 层耦合**：Service 层应该只表达领域语义（如“活动不存在”“状态冲突”），而不该依赖 `HttpStatus` 等 HTTP 协议概念（否则当异步任务或消息队列消费者复用该 Service 时语义割裂）。
- **错误响应格式分散**：业务报错、`@Valid` 校验失败、路径参数类型转换失败、非法 JSON 请求体各自返回不同结构的响应，增加前端解析成本。

**分层解耦方案**：
- **异常继承结构**：定义抽象基类 `BusinessException extends RuntimeException`（携带稳定业务错误码 `code` 与描述 `message`），下设语义子类（如 `BadRequestException`、`ResourceNotFoundException`、`ConflictException`），Service 层只负责抛出对应业务异常。
- **全局异常处理器**：在 Web 层编写标注 `@RestControllerAdvice` 的 `GlobalExceptionHandler`，用 `@ExceptionHandler` 将业务异常与常见 Spring MVC 框架异常统一映射为 HTTP 状态码与统一的 `ErrorResponse` JSON（包含 `code`、`message`、`path`、`timestamp`，以及仅在校验失败时通过 `@JsonInclude(NON_EMPTY)` 输出的 `fieldErrors`）。
- **500 兜底与安全边界**：对未预期的 `Exception` 统一返回 `500 Internal Server Error` 及通用文案 `"Internal server error"`，完整异常堆栈仅通过服务端日志记录，避免向客户端泄露数据库结构或内部实现细节。
- **底层拦截链路**：Service 抛出业务异常后沿调用栈冒泡回到 `DispatcherServlet`，由 `HandlerExceptionResolver`（核心实现为 `ExceptionHandlerExceptionResolver`）捕获并匹配 `@RestControllerAdvice` 中对应的 `@ExceptionHandler` 方法，将返回的 `ResponseEntity<ErrorResponse>` 交由 Jackson 序列化为 JSON 响应，因此不会落入默认的 `500` 错误处理。

### 3. 工程细节：汇总 `@Valid` 字段错误时为何使用 `LinkedHashMap` 与 `Map.merge`

在 `GlobalExceptionHandler` 处理 `MethodArgumentNotValidException` 时，常见的写法是：

```java
Map<String, String> fieldErrors = new LinkedHashMap<>();
for (FieldError error : ex.getBindingResult().getFieldErrors()) {
    String message = error.getDefaultMessage() != null ? error.getDefaultMessage() : "Invalid value";
    fieldErrors.merge(error.getField(), message, (existing, next) -> existing + "; " + next);
}
```

- **使用 `LinkedHashMap` 而非普通 `HashMap`**：`HashMap` 遍历顺序与插入顺序无关；`LinkedHashMap` 在哈希表之外维护了双向链表，能保持字段错误按插入顺序稳定输出。
- **使用 `Map.merge` 而非 `Map.put`**：同一字段可能同时挂有多个校验注解（如 `@Size` 与 `@Pattern`）并同时触发多条 `FieldError`。直接 `put` 会用后一条覆盖前一条导致提示丢失；`merge(key, value, remappingFunction)` 的语义是**“键不存在则直接存入，已存在则按合并函数拼接”**，从而保留该字段的全部错误提示。

---

## 实现 PATCH 局部更新接口时，为什么必须先把请求字段合并到原记录再做跨字段校验？

`PATCH` 表示局部更新（参见 [[backend/REST API/REST API#什么是 REST API？|REST API 方法语义]]），调用方只传需要修改的字段，未修改的字段在请求 DTO（如 `UpdateEventRequest`）中为 `null`。

如果业务存在**跨字段不变量**（例如活动时间必须满足 `startTime >= plannedAt`），就**不能**在合并前仅对请求 DTO 做校验：

- **反例**：数据库中原记录为 `plannedAt = 2026-12-10`、`startTime = 2026-12-15`（合法）。客户端发送 `PATCH` 仅修改 `startTime = 2026-12-05`，此时请求体中的 `plannedAt` 为 `null`。如果在合并前校验 `request`，因为 `plannedAt` 缺失会直接跳过比较，导致非法时间区间被写入数据库。
- **正确顺序**：先按 ID 从数据库加载原记录 `existing`（同时拦截终态如 `CANCELLED` 不允许修改），将请求中所有非 `null` 字段覆盖到 `existing` 上，**最后再对合并后的完整 `existing` 对象执行跨字段校验**，校验通过后再落库。

---

## Spring Boot 中纯单元测试（JUnit 5 + Mockito）与 Web 层切片测试（@WebMvcTest + MockMvc）有什么区别？

在后端测试体系中，这两种测试都**不依赖真实 MySQL 数据库**，但各自负责验证不同的层次与边界：

| 对比维度 | 纯单元测试（JUnit 5 + Mockito） | Web 层切片测试（`@WebMvcTest` + `MockMvc`） |
| --- | --- | --- |
| **典型测试对象** | Service 层业务逻辑（如 `EventServiceTest`） | Controller 路由、参数绑定、`@Valid` 与 `GlobalExceptionHandler`（如 `EventControllerTest`） |
| **是否启动 Spring 容器** | **不启动**（使用 `@ExtendWith(MockitoExtension.class)`，毫秒级运行） | **部分启动**（仅加载指定 Controller 及 MVC 切片，耗时通常数秒） |
| **依赖替换方式** | `@Mock` 模拟 Mapper，`@InjectMocks` 或构造器直接注入 | `@MockitoBean`（Spring Boot 4.x / Spring Test）替换容器中的 Service Bean |
| **核心验证内容** | 业务规则不变量、状态冲突判断、异常类型与业务错误码、Mapper 是否被错误调用（`verify` / `verifyNoInteractions`） | HTTP 状态码（200/400/404/409）、路由优先级、请求体校验与 `ErrorResponse` JSON 结构（`jsonPath`） |

**实践要点**：
- **测试替身与被测对象切勿混淆**：在 Service 单元测试中，用 `when(eventMapper.xxx()).thenReturn(...)` 只是给假对象打桩，`assertThrows(...)` 里必须调用**真实被测对象 `eventService`** 的方法，而不是调用假对象 `eventMapper`。
- **构造器注入直接提升可测性**：正因为 `EventService` 通过构造器接收 `EventMapper`，纯单元测试无需启动 Spring 就能极速验证业务规则（参见 [[backend/SpringBoot/SpringBoot#为什么优先使用构造器注入，而不是在字段上直接使用 @Autowired？|为什么优先使用构造器注入]]）。
- **Spring Boot 4.x 注解包路径注意**：在 Spring Boot 4.x（如 4.2.0）模块化调整后，`@WebMvcTest` 位于 `org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest`，`@MockitoBean` 位于 `org.springframework.test.context.bean.override.mockito.MockitoBean`；若需在切片测试中确保全局异常处理生效，可配合 `@Import(GlobalExceptionHandler.class)` 显式导入。
