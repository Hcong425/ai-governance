# 架构规范 — Architecture Rules

> 基于 [01-technology-stack.md](01-technology-stack.md) 定义的技术栈，面向 Java 21 + Spring Boot 3 项目。

---

## 1. 项目结构

### 1.1 构建方式（强规则）

- Maven 多模块聚合，根 POM（`pom.xml`）管理所有子模块
- 项目名（`PROJECT_NAME`）：参见需求文档
- 模块命名：`${PROJECT_NAME}-<service>`（如 `gims-admin`、`gcdn-dist`）
- GroupId：`com.sdo.sysdev.${PROJECT_NAME}`

### 1.2 项目根目录结构（强规则）

```
<project>/
├── pom.xml
├── conf/                           # 外部配置文件
├── ${PROJECT_NAME}-commons/         # 公共模块（聚合模块，含多个子模块，异常、DTO 基类、日志、权限）
├── ${PROJECT_NAME}-db-migration/    # 数据库迁移（Flyway）
├── ${PROJECT_NAME}-web/            # 前端模块（无 Java 代码）
├── ${PROJECT_NAME}-gateway/         # API 网关
├── ${PROJECT_NAME}-<service>/      # 业务服务模块
└── README.md
```

### 1.3 模块分层结构（强规则）

采用传统三层架构：

```
controller  →  service  →  repository
     ↘            ↓
       domain/ (POJO)
```

| 层 | 职责 | 关键约束 |
|----|------|---------|
| `controller/` | REST API 端点，请求/响应映射 | 不包含业务逻辑，调用 Service |
| `service/` | 业务逻辑编排，事务管理 | 调用 Repository，通过 domain 对象交换数据 |
| `repository/` | 数据访问（JPA + jOOQ） | 操作 domain 中的实体（DO） |
| `domain/` | 领域对象（实体 DO、DTO、VO、BO、枚举） | **纯 POJO**，被所有层共用 |

> Controller **不能**直接调用 Repository。详细目录布局见 §1.5。

### 1.4 公共模块（commons/）（强规则）

每个项目必须包含以下公共基础设施模块：

| 公共模块            | 职责                                                         | 要求     |
| ------------------- | ------------------------------------------------------------ | -------- |
| `commons-dto`       | DTO 基类体系：`Dto`、`Command`、`Query`、`PageQuery`、`Response`、`SingleResponse`、`MultiResponse`、`PageResponse` | **必须** |
| `commons-exception` | 异常基类 + `ErrorCode` 常量 + `GlobalExceptionHandler` + `errorcodes.properties` | **必须** |
| `commons-log`       | 统一请求日志拦截（WebFilter 或 AOP）                         | **必须** |
| `commons-auth`      | 权限注解（`@Auth`、`@Res`、`@AuthPass`）及 AOP 切面          | **推荐** |
| `commons-lib`       | 通用工具类、常量、类型定义                                   | **推荐** |
| `commons-starter`   | Spring Boot 3.x `AutoConfiguration.imports` 自动装配入口     | **必须** |
| `commons-audit-log` | 审计日志 AOP 切面                                            | 可选     |

### 1.5 各服务模块标准布局（强规则）

```
<module>/src/main/java/<base-package>/<module>/
├── config/              # @Configuration 类（可选）
├── controller/          # @RestController 类
├── service/             # @Service 业务服务类
│   └── jdbcservice/     # JDBC/基础设施服务（可选）
├── domain/              # 领域对象
│   ├── dataobject/      # JPA 实体（*Do.java）
│   ├── dto/             # 数据传输对象（*Dto.java）
│   │   ├── query/       # 查询对象
│   │   └── command/     # 写操作对象
│   ├── bo/              # 业务对象（无后缀，可选）
│   ├── vo/              # 值对象（*Vo.java，可选）
│   └── type/            # 枚举类型（**禁止** `enums/` 包）
├── repository/          # Spring Data JPA Repository 接口
├── exception/           # 模块独有异常类
├── client/              # 外部 HTTP 客户端（可选）
├── job/                 # 定时任务（可选）
└── util/                # 模块工具类
```

---

## 2. 数据访问规范

### 2.1 ORM 策略（强规则）

| 场景 | 方案 |
|------|------|
| 简单 CRUD | Spring Data JPA |
| 动态查询 / 复杂 SQL | **jOOQ** |
| 特殊 SQL / 批量 DDL | `NamedParameterJdbcTemplate` |

**禁止**：

- 使用 `JpaSpecificationExecutor`（用 jOOQ 替代）
- 引入 MyBatis
- 同一项目同时使用 JPA + MyBatis + jOOQ

### 2.2 数据库迁移（强规则）

> Flyway 详细规范由 [03-persistence-rules.md §7](03-persistence-rules.md#7-flyway-数据库迁移强规则) 统一定义。

**禁止**手工修改生产数据库。

### 2.3 Repository 命名（强规则）

| 类型 | 命名 | 位置 |
|------|------|------|
| JPA Repository | `XxxDoRepository extends JpaRepository` | `repository/` |
| jOOQ DAO | `XxxDao` | `repository/` |

- 两者均放在模块的 `repository/` 包下
- `XxxDoRepository` 负责标准 CRUD，`XxxDao` 负责动态查询 / 复杂 SQL

---

## 3. 缓存规范（强规则）

```
Spring Cache（@Cacheable / @CachePut / @CacheEvict）
    ↓
Redis（分布式缓存）
    ↓
Caffeine（本地缓存）
```

- 业务代码统一使用 Spring Cache 注解，**禁止**直接依赖 Redis API
- 禁止在各模块复制 `RedisService`

---

## 4. 消息规范（强规则）

- 默认消息中间件：**Kafka**
- 事件定义需配套 **JSON Schema** 或 **Avro**，保证兼容性
- 事件放在 `domain/event/`，统一 DTO + Schema

---

## 5. 可观测性（强规则）

| 技术 | 场景 |
|------|------|
| Micrometer | 指标采集 |
| OpenTelemetry | 链路追踪 |

统一接入 Prometheus / Grafana / Tempo / Jaeger。

---

## 6. HTTP 客户端（强规则）

优先级：**Spring RestClient** → OkHttp

---

## 7. 依赖注入（强规则）

统一**构造器注入**，显式手写构造函数，循环依赖用 `@Lazy` 打破。

```java
@Service
@Slf4j
public class XxxService {
    private final XxxRepository xxxRepository;

    public XxxService(XxxRepository xxxRepository) {
        this.xxxRepository = xxxRepository;
    }
}
```

---

## 8. 工程规范

### 8.1 代码格式化（强规则）

> 技术选型参见 [01-technology-stack.md §三](01-technology-stack.md)。

- 使用 **Spotless** Maven Plugin
- CI 强制检查：`mvn spotless:check`

### 8.2 静态检查（强规则）

- **Checkstyle** + **PMD**

### 8.3 配置规范（强规则）

- 配置文件：`.yaml` 后缀，`src/main/resources/` 下
- Profile：`dev`、`devtest`、`test`、`prod`
- 自动装配：`AutoConfiguration.imports`（禁止 `spring.factories`）
- 配置类用 `@Configuration`，不用 `@AutoConfiguration`
- `@Value("${key:default}")` 必须提供默认值

---

## 9. 分层依赖规则（强规则）

> 分层结构图见 §1.3。

- Controller 调用 Service，**禁止**直接调用 Repository
- Service 调用 Repository，编排业务逻辑
- `domain/` 中的对象（DO、DTO、VO 等）为纯 POJO，被所有层共用
- 各层通过 domain 对象交换数据
- `domain/` 位于依赖链的最低层，不依赖任何上层

---

## 10. 禁止事项（强规则）

> 技术相关的禁止事项由 [01-technology-stack.md §五](01-technology-stack.md) 统一定义。以下为架构层面补充：

| 禁止 | 说明 |
|------|------|
| 跨模块复制 `RedisService` | 抽取到 common |
| `spring.factories` | 用 `AutoConfiguration.imports` |
| Controller 直接调用 Repository | 必须经过 Service 层 |

---

## 11. 公共组件复用原则（强规则）

1. `GlobalExceptionHandler` 在 `common-exception` 统一定义，各模块不可重复
2. 公共 DTO 基类（`Response`、`PageQuery` 等）在 `common-dto` 统一定义
3. AOP 切面（日志、权限、审计）放在对应 common 模块
