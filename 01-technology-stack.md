# 技术栈规范（Technology Stack）

> 面向 Java 21 + Spring Boot 3 新项目的标准技术栈规范。
>
> 原则：
>
> - 优先选择 Spring 官方生态
> - 优先选择类型安全方案
> - 优先选择编译期校验方案
> - 控制同类技术数量
> - 兼容 AI 辅助开发（Claude Code / Cursor / Copilot）

---

## 一、必选技术栈

### 1. 核心框架

| 技术                 | 版本       |
| -------------------- | ---------- |
| Java                 | 21         |
| Spring Boot          | 3.5.x      |
| Spring Cloud         | 2025.x     |
| Spring Cloud Alibaba | 2023.x     |
| Maven                | 最新稳定版 |

---

### 2. 数据访问层

**默认方案：**

| 技术                       | 场景               |
| -------------------------- | ------------------ |
| Spring Data JPA            | CRUD               |
| jOOQ                       | 动态查询、复杂 SQL |
| NamedParameterJdbcTemplate | 特殊 SQL           |

原则：

- 简单 CRUD 使用 JPA
- 动态查询优先使用 jOOQ
- 不引入 MyBatis
- 不使用 JpaSpecificationExecutor

---

### 3. 数据库

| 技术      | 场景             |
| --------- | ---------------- |
| MySQL 8.x | 主数据库         |
| TDengine  | 时序数据（按需） |

---

### 4. 数据库迁移

| 技术   | 场景 |
| ------ | ---- |
| Flyway | 必选 |

---

### 5. 缓存

**默认缓存体系：**

```text
Spring Cache
    ↓
Redis
    ↓
Caffeine
```

技术：

| 技术         | 场景         |
| ------------ | ------------ |
| Spring Cache | 统一缓存抽象 |
| Redis        | 分布式缓存   |
| Caffeine     | 本地缓存     |

业务代码禁止直接依赖 Redis API。

优先使用：

```java
@Cacheable
@CachePut
@CacheEvict
```

---

### 6. JSON

| 技术    | 版本             |
| ------- | ---------------- |
| Jackson | Spring Boot 内置 |

禁止：

```text
Fastjson 1.x
```

---

### 7. 对象映射

| 技术      | 版本  |
| --------- | ----- |
| MapStruct | 1.6.x |

禁止：

```text
BeanUtils.copyProperties 作为主要转换方案
```

适用场景：

```text
Entity ↔ DTO
DTO ↔ VO
Request ↔ Domain
```

---

### 8. API 文档

| 技术              | 版本       |
| ----------------- | ---------- |
| springdoc-openapi | 最新稳定版 |

标准：

```text
OpenAPI 3.1
```

---

### 9. 日志

| 技术    | 版本             |
| ------- | ---------------- |
| SLF4J   | Spring Boot 内置 |
| Logback | Spring Boot 内置 |

统一：

```java
@Slf4j
```

禁止：

```java
System.out.println()
```

---

### 10. AOP

| 技术       |
| ---------- |
| Spring AOP |

用于：

```text
日志
审计
权限
缓存
限流
```

---

### 11. 消息队列

| 技术  | 场景           |
| ----- | -------------- |
| Kafka | 默认消息中间件 |

事件规范：

```text
Event
DTO
Schema
```

推荐：

```text
JSON Schema
Avro
```

保证事件兼容性。

---

### 12. 可观测性

| 技术          | 场景     |
| ------------- | -------- |
| Micrometer    | 指标采集 |
| OpenTelemetry | 链路追踪 |

统一接入：

```text
Prometheus
Grafana
Tempo
Jaeger
```

---

### 13. 测试

| 技术           | 场景     |
| -------------- | -------- |
| JUnit 5        | 单元测试 |
| Mockito        | Mock     |
| AssertJ        | 断言     |
| Testcontainers | 集成测试 |

原则：

```text
涉及数据库测试
↓
必须使用 Testcontainers

禁止使用 H2 模拟 MySQL
```

---

## 二、按需引入

### 状态机

| 技术              |
| ----------------- |
| COLA StateMachine |

适用于：

```text
审批流
任务流转
工单状态机
```

---

### HTTP 客户端

优先级：

```text
Spring RestClient
    ↓
OkHttp
```

场景：

- 调用第三方接口
- 微服务通信

---

### 工具库

| 技术                        | 场景     |
| --------------------------- | -------- |
| Guava                       | 特殊场景 |
| Apache Commons Lang3        | 推荐     |
| Apache Commons Collections4 | 推荐     |

原则：

```text
优先使用 JDK 21 能力
其次 Commons
最后 Guava
```

---

### 分布式协调

| 技术    | 场景         |
| ------- | ------------ |
| Curator | 维护历史系统 |

新项目优先：

```text
Nacos
etcd
```

非必要不再引入 ZooKeeper。

---

## 三、工程规范

### 代码格式化

| 技术     |
| -------- |
| Spotless |

CI 强制检查：

```bash
mvn spotless:check
```

---

### 静态代码检查

| 技术       |
| ---------- |
| Checkstyle |
| PMD        |

---

### Lombok

允许：

```java
@Getter
@Setter
@Builder
@RequiredArgsConstructor
@Slf4j
```

禁止：

```java
@Data
```

用于 DO（JPA 实体）。

---

## 四、技术选型原则

### 数据访问

优先级：

```text
JPA
↓
jOOQ
↓
JdbcTemplate
```

---

### 缓存

优先级：

```text
Spring Cache
↓
Redis
↓
Caffeine
```

---

### HTTP

优先级：

```text
RestClient
↓
OkHttp
```

---

### 测试

优先级：

```text
JUnit5
Mockito
AssertJ
Testcontainers
```

---

## 五、禁止事项

禁止：

- H2 作为 MySQL 测试替代
- Fastjson 1.x
- XML 形式 MyBatis Mapper
- 手工修改生产数据库
- System.out.println
- Entity 使用 @Data
- 业务代码直接操作 Redis API
- 同项目同时引入 JPA、MyBatis、jOOQ 三套 ORM
