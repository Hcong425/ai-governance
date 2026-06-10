# 编码规范 — Coding Rules

---

## 1. 命名规范

### 1.1 类名后缀（强规则）

每种 Java 类必须使用固定的后缀标识其职责：

| 类型 | 必须后缀 | 示例 |
|------|---------|------|
| REST 控制器 | `Controller` | `CdnController`、`EntityController` |
| 业务服务（具体类） | `Service` | `WorkflowService`、`CdnDomainService` |
| JPA Repository | `DoRepository` | `CdnDoRepository`、`UserDoRepository` |
| jOOQ DAO | `Dao` | `CdnDao` |
| DTO（数据传输对象） | `Dto` | `UserDto`、`CollectItemDto` |
| DO（JPA 实体） | `Do` | `CdnDo`、`UserDo` |
| VO（值对象） | `Vo` | `UserVo` |
| 分页查询请求 | `Query` | `AgentInfoQuery` |
| 写操作命令 | `Command` | — |
| 异常 | `Exception` | `BusinessException`、`TransformException` |
| 配置类 | `Config` 或 `Configuration` | `SwaggerConfig` |

> **关键**：后缀使用首字母大写驼峰（`Dto`/`Do`），**禁止**使用全大写（`DTO`/`DO`/`VO`）。

### 1.2 方法命名（强规则）

| 操作 | 前缀/动词 | 示例 |
|------|----------|------|
| 列表查询 | `list` / `listAll` | `list()`、`listAll()` |
| 单个查询 | `get` / `find` | `get(Integer id)`、`findByName(String name)` |
| 搜索（POST body） | `search` | `search(@RequestBody Query query)` |
| 新增 | `save` | `save()`、`saveConfig()` |
| 更新 | `update` | `update()`、`updateState()` |
| 删除 | `delete` | `delete()` |
| 启用/禁用 | `enable` / `disable` | `enable()`、`disable()` |
| 同步 | `sync` | `syncStatus()` |
| 初始化 | `init` | `init()`、`initCache()` |

### 1.3 变量与常量（强规则）

| 元素 | 规范 | 示例 |
|------|------|------|
| 变量/参数 | lowerCamelCase | `userId`、`pageSize` |
| 常量（static final） | UPPER_SNAKE_CASE | `PARAMS_ERROR`、`INTERNAL_ERROR` |
| 包名 | 全小写，无下划线 | `com.sdo.sysdev.gims.v2.admin` |

### 1.4 Repository 查询方法命名（强规则）

- 使用 Spring Data JPA 派生方法名：`findBy<Field>And<Field>AndDeletedIsFalse`
- 查询方法名**必须**包含 `AndDeletedIsFalse`（软删除过滤），参见 [03-persistence-rules.md §4](03-persistence-rules.md#4-软删除规范)
- 示例：`findByUserIdAndNameAndDeletedIsFalse(String userId, String name)`

---

## 2. Lombok 使用规范

### 2.1 各层必须使用的 Lombok 注解（强规则）

| 位置 | 必须组合 |
|------|---------|
| Controller / Service / Config | `@Slf4j` |
| DTO | `@Data` + `@Builder` + `@NoArgsConstructor` + `@AllArgsConstructor` |
| DO（JPA 实体） | `@Getter` + `@Setter` + `@Builder` + `@RequiredArgsConstructor` |

### 2.2 标准 DTO 模板

> **由 [04-api-rules.md §1.1](04-api-rules.md#11-标准-dto-模板强规则) 统一定义：`@Data @Builder @NoArgsConstructor @AllArgsConstructor` + `@Schema`，字段必须 `private`。**

### 2.3 标准 DO（JPA 实体）模板

> **由 [03-persistence-rules.md §2](03-persistence-rules.md#2-jpa-实体do设计规范) 统一定义：`@Getter @Setter @Builder @RequiredArgsConstructor`，**禁止 `@Data`**。**

### 2.4 有继承的 DTO 模板

> **由 [04-api-rules.md §1.2](04-api-rules.md#12-有继承的-dto-模板可选规则) 统一定义。**

### 2.5 按需使用的 Lombok 注解（可选规则）

| 注解 | 场景 |
|------|------|
| `@Accessors(chain = true)` | JPA 实体需要流式 setter 时（替代 `@Builder`） |
| `@EqualsAndHashCode(callSuper = false)` | 继承父类且父类无业务字段 |
| `@EqualsAndHashCode(callSuper = true)` | 需要包含父类字段的 equals/hashCode |
| `@EqualsAndHashCode(exclude = {...})` | 排除审计字段（createTime 等） |
| `@SuperBuilder` | JPA 继承（`@Inheritance`），替代 `@Builder` |
| `@FieldNameConstants` | 需要类型安全的字段引用（如 `CdnDo.Fields.name`） |
| `@ToString(exclude = {...})` | 排除敏感字段（如密码） |
| `@Getter` / `@Setter` | 仅需单个 getter/setter（非 DTO/DO 类） |

### 2.6 禁止使用的 Lombok 注解（强规则）

| 禁止注解 | 原因 |
|----------|------|
| `@Log4j2` | 统一使用 `@Slf4j`（SLF4J + Logback） |
| `@SneakyThrows` | 隐藏受检异常，不利于错误追踪 |
| `@Cleanup` | 可读性差，用 try-with-resources |
| `@With` | 项目不使用不可变 DTO |
| `@NonNull` | 用 `Objects.requireNonNull()` 替代 |
| `@Synchronized` | 用 `java.util.concurrent.locks` 替代 |

### 2.7 关键注意事项（强规则）

1. `@Builder` **不会**自动生成构造器，DTO 显式加 `@NoArgsConstructor` + `@AllArgsConstructor`；Entity 用 `@RequiredArgsConstructor`
2. **Entity 禁止用 `@Data`**——JPA 代理下 equals/hashCode 不可控，用 `@Getter @Setter @Builder @RequiredArgsConstructor`
3. 继承场景下 Lombok 默认 `callSuper=true`，通常需显式指定 `@EqualsAndHashCode(callSuper = false)`

---

## 3. Controller 规范

> **由 [04-api-rules.md](04-api-rules.md) 统一定义：类注解、URL、参数绑定、返回值、Swagger、请求校验。**

---

## 4. Service 层规范

### 4.1 注解声明（强规则）

| 服务类型 | 注解 | 说明 |
|---------|------|------|
| 业务服务（编排领域逻辑） | `@Service` + `@Slf4j` | 主逻辑所在 |
| 基础设施服务（JDBC、TCP 等） | `@Component` + `@Slf4j` | 技术性支撑 |

```java
// 业务服务
@Service
@Slf4j
public class CdnDomainService {
    private final CdnDoRepository cdnDoRepository;

    public CdnDomainService(CdnDoRepository cdnDoRepository) {
        this.cdnDoRepository = cdnDoRepository;
    }
}

// 基础设施服务
@Component
@Slf4j
public class TaosJdbcService {
    private final NamedParameterJdbcTemplate jdbcTemplate;

    public TaosJdbcService(NamedParameterJdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
}
```

### 4.2 依赖注入

> **由 [02-architecture-rules.md §7](02-architecture-rules.md#7-依赖注入强规则) 统一定义：构造器注入，循环依赖用 `@Lazy`。**

### 4.3 事务管理

> **由 [03-persistence-rules.md §5](03-persistence-rules.md#5-事务管理) 统一定义：写操作必须 `@Transactional(rollbackFor = Exception.class)`。**

### 4.4 配置属性注入（强规则）

```java
@Value("${gcdn.scheduler.interval:30000}")
private Long interval;
```

- 使用 `@Value("${key:default}")`
- **必须提供默认值**，避免因漏配导致启动失败

### 4.5 Service 设计原则（强规则）

- Service 直接注入 `*DoRepository`，不经过额外 Gateway 层
- **禁止**跨模块复制通用服务（如 `RedisService`），需复用则抽取到 `commons-lib`
- Service 为具体类，无需接口（领域服务除外）
- 业务校验在 Service 中完成，校验失败直接抛出异常（不返回错误码）

### 4.6 MapStruct 对象映射

> **由 [04-api-rules.md §1.4](04-api-rules.md#14-dto--do-转换强规则) 统一定义：MapStruct 编译期生成，**禁止 `BeanUtils.copyProperties`**。**

### 4.7 Spring Cache 缓存（强规则）

业务代码统一使用 Spring Cache 注解：

```java
@Cacheable(value = "users", key = "#id")
public UserDto getUser(Integer id) { ... }

@CachePut(value = "users", key = "#result.id")
public UserDto updateUser(UserDto dto) { ... }

@CacheEvict(value = "users", key = "#id")
public void deleteUser(Integer id) { ... }
```

> **禁止**业务代码直接操作 Redis API。参见 [02-architecture-rules.md §3](02-architecture-rules.md#3-缓存规范强规则)。

---

## 5. 异常处理规范

### 5.1 异常类选择（强规则）

| 场景 | 抛出的异常 | 对应 HTTP 状态 |
|------|-----------|---------------|
| 业务校验失败 | `BusinessException(ErrorCode.XXX, message, args)` | 400 |
| 外部 API 调用失败 | `ApiException(code, message)` | 视 code |
| 系统/基础设施错误 | `SystemException(code, message)` | 500 |
| 权限/认证失败 | `AuthException()` | 403 |
| 模块特定错误 | 自定义异常，继承 `RuntimeException` | 视情况 |

### 5.2 错误码（强规则）

- **5 位数字**，定义在 `ErrorCode` 接口常量中
- `40000~49999`：客户端/业务错误
- `50000~59999`：服务端/系统错误
- 国际化消息在 `errorcodes.properties` 中，支持 `{0}` `{1}` `{2}` 占位符

常用错误码：
| 错误码 | 常量名 | 含义 |
|--------|--------|------|
| `40000` | `PARAMS_ERROR` | 参数错误 |
| `40001` | `PARAMS_INVALID` | 参数校验失败 |
| `40006` | `UNAUTHORIZED` | 未授权 |
| `50000` | `INTERNAL_ERROR` | 系统内部异常 |

### 5.3 全局异常处理

> **由 [02-architecture-rules.md §11](02-architecture-rules.md#11-公共组件复用原则强规则) 统一定义：`GlobalExceptionHandler` 在 `commons-exception` 中，各模块不可重复创建。**

### 5.4 异常抛出模式（强规则）

```java
// 参数校验 — 最常见
throw new BusinessException(ErrorCode.PARAMS_ERROR, "id can not be empty");

// 资源未找到
throw new BusinessException(ErrorCode.PARAMS_ERROR, "domain is not found");

// 带数据的异常（部分失败场景）
throw new BusinessException(ErrorCode.CDN_ERROR, "操作失败", errorMap);

// 包装第三方/受检异常
try {
    exportData(response);
} catch (IOException e) {
    response.reset();
    throw new BusinessException(ErrorCode.EXPORT_ERROR, "导出失败", e);
}
```

### 5.5 异常的捕获与传播（强规则）

| 场景 | 策略 |
|------|------|
| **Service 层正常逻辑** | 直接抛出，不捕获 → 交由全局处理器 |
| **Controller 受检异常** | catch 后包装为 `BusinessException` 重抛 |
| **非关键后台任务**（定时、同步循环） | catch + `log.error()` + **吞异常**（不重抛） |
| **异步任务** | `CompletableFuture.whenComplete()` 中记录异常并发送事件 |

---

## 6. 日志规范

### 6.1 日志获取（强规则）

- 统一使用 Lombok `@Slf4j` 生成 Logger
- 在 Controller、Service、Config、Component 上标注
- **禁止**手动创建 `LoggerFactory.getLogger(...)`
- **禁止** `System.out.println()`

### 6.2 日志级别使用（强规则）

| 级别 | 使用场景 |
|------|---------|
| `log.error(msg, e)` | 系统错误、异常捕获，**必须带异常栈** |
| `log.warn()` | 参数校验失败、业务异常、权限拒绝、降级处理 |
| `log.info()` | 关键业务节点（同步开始/结束、状态变更） |
| `log.debug()` | 调试信息、详细参数、中间结果 |

### 6.3 日志内容原则（可选规则）

- 审计操作（权限校验）生成 INFO 级日志，包含操作用户、资源、操作类型
- 避免在循环内打印 INFO 级日志

---

## 7. 代码风格规范

### 7.1 格式（强规则）

| 规则 | 值 |
|------|-----|
| 缩进 | **4 空格**（禁止 Tab 字符） |
| 大括号 | K&R 风格（开括号与声明同行） |
| 行宽 | 不超过 120 字符 |
| 文件编码 | UTF-8 |
| 行尾 | 不留空白字符 |

### 7.2 Import 规范（强规则）

- **显式导入**（`import com.xxx.Foo`），禁止 `.*` 通配符
- 例外：`java.util.*` 可使用通配符
- 顺序（空行分隔）：
  1. 第三方库（Lombok、Spring、Jackson 等）
  2. 项目包（`com.sdo.sysdev.xxx`）
  3. 标准库（`java.*`、`jakarta.*`）

### 7.3 注释规范（强规则）

**类级 Javadoc（必须）**：
```java
/**
 * 类的简短功能描述
 *
 * @author hancong.leon
 * @date 2026/6/9 10:30
 */
```

- 所有新建类必须包含 `@author` 和 `@date`
- Controller 方法使用 `@Operation(summary = "...")` 替代 Javadoc
- 关键逻辑使用 `//` 行内注释
- 禁止行内注释紧跟语句末尾（应放在代码上方）

### 7.4 字段可见性（强规则）

- DTO / DO 的所有字段必须声明 `private`
- **禁止**包级可见（无访问修饰符）

### 7.5 枚举位置

> **由 [02-architecture-rules.md §1.5](02-architecture-rules.md#15-各服务模块标准布局强规则) 统一定义：枚举放 `type/` 包，禁止 `enums/` 包。**

### 7.6 final 关键字（可选规则）

- 构造器注入的依赖字段使用 `private final`
- 局部变量和参数不强制使用 `final`
- 静态工具字段使用 `private static final`

---

## 8. 配置文件规范

> **由 [02-architecture-rules.md §8.3](02-architecture-rules.md#83-配置规范强规则) 统一定义：`.yaml` 后缀、Profile、`AutoConfiguration.imports`。**

---

## 附录 A：规则速查卡

### 强规则（违反不允许合入）

| 编号 | 规则 |
|------|------|
| R01 | 类后缀：`Controller`/`Service`/`DoRepository`/`Dto`/`Do`（非全大写） |
| R02 | DTO 四件套：`@Data @Builder @NoArgsConstructor @AllArgsConstructor` |
| R03 | Controller 返回值：`SingleResponse`/`MultiResponse`/`PageResponse`/`void`（禁止裸类型） |
| R04 | Controller URL：统一 `/api/` 前缀 |
| R05 | Service 日志：`@Slf4j`（禁止 `@Log4j2`） |
| R06 | 构造器注入 → [architecture §7](02-architecture-rules.md#7-依赖注入强规则) |
| R07 | 事务：写操作必须 `@Transactional(rollbackFor = Exception.class)` → [jpa §5](03-persistence-rules.md#5-事务管理) |
| R08 | 配置注入：`@Value("${key:default}")` 必须提供默认值 |
| R09 | 软删除：查询方法名必须含 `AndDeletedIsFalse` |
| R10 | 异常：用 `BusinessException(ErrorCode.XXX, ...)`，只用 unchecked |
| R11 | 错误码：5 位数字，`ErrorCode` 常量接口 |
| R12 | 全局异常：在 `common-exception` 统一定义 → [architecture §11](02-architecture-rules.md#11-公共组件复用原则强规则) |
| R13 | 字段可见性：DTO/DO 字段必须 `private` |
| R14 | 枚举位置：`type/` 包（禁止 `enums/` 包）→ [architecture §1.5](02-architecture-rules.md#15-各服务模块标准布局强规则) |
| R15 | Import：显式导入（禁止 `.*`，`java.util.*` 除外） |
| R16 | 格式：4 空格缩进、K&R 大括号、UTF-8 |
| R17 | 类注释：必须含 `@author` 和 `@date` |
| R18 | 禁止 Lombok：`@Log4j2`/`@SneakyThrows`/`@Cleanup`/`@With`/`@NonNull`/`@Synchronized`；Entity 禁止 `@Data` |
| R19 | Swagger：Controller `@Tag` + 方法 `@Operation` + DTO 字段 `@Schema` |
| R20 | 配置格式：`.yaml` + `AutoConfiguration.imports` → [architecture §8.3](02-architecture-rules.md#83-配置规范强规则) |

### 可选规则（推荐但可调整）

| 编号 | 规则 |
|------|------|
| O01 | `@Accessors(chain = true)` 替代 `@Builder` 用于 JPA 实体 |
| O02 | 只读 Service 加 `@Transactional(readOnly = true)` → [jpa §5.1](03-persistence-rules.md#51-事务声明强规则) |
| O03 | 日志分离：审计 INFO、业务 WARN、系统 ERROR |
| O04 | `@Version` 乐观锁用于并发更新的表 → [jpa §2.3](03-persistence-rules.md#23-必须字段强规则) |
| O05 | 继承 DTO 用 `builderMethodName` 或 `@SuperBuilder` |
