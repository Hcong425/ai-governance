# 测试规范 — Testing Rules

---

## 1. 测试框架

### 1.1 必须使用的框架（强规则）

| 框架 | 版本来源 | 用途 |
|------|---------|------|
| **JUnit 5 (Jupiter)** | `spring-boot-starter-test` | 测试引擎 |
| **Mockito** | `spring-boot-starter-test` | Mock 框架 |
| **Testcontainers** | `testcontainers` + `mysql` 模块 | 集成测试（必须，禁止 H2 模拟 MySQL） |

> **强规则**：**禁止**使用 JUnit 4（`org.junit.Test`）。

### 1.2 断言库

**AssertJ**：

```java
import org.assertj.core.api.Assertions;
assertThat(result).isNotNull().hasSize(3);
```

---

## 2. 必须存在的测试（强规则）

每个模块**至少**包含 1 个 `contextLoads()` 骨架测试：

```java
@SpringBootTest
class XxxApplicationTests {
    @Test
    void contextLoads() { }
}
```

> 注意：`contextLoads()` 方法体可以为空，仅验证 Spring 上下文能否正常启动。

---

## 3. 测试类型与模式

### 3.1 纯单元测试（无 Spring 上下文）

```java
class XxxTest {                                    // package-private，无 public 修饰符

    @Mock
    private SomeDependency mockDep;

    @InjectMocks
    private XxxService underTest;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);       // 初始化 Mock
    }

    @Test
    @DisplayName("测试的中文描述")
    void methodName_scenario() {
        // Arrange
        when(mockDep.method()).thenReturn(value);

        // Act
        var result = underTest.doSomething();

        // Assert
        Assert.isTrue(condition, "message");
    }
}
```

**关键要点（强规则）：**

| 规则 | 说明 |
|------|------|
| 测试类可见性 | package-private，不加 `public` |
| Mock 初始化 | 在 `@BeforeEach` 中调用 `MockitoAnnotations.openMocks(this)` |
| `@DisplayName` | 必须使用，写中文描述 |
| 测试命名 | `methodName_scenario()` 或 `shouldXxx()` |
| 被测对象 | 使用 `@InjectMocks` |

> **候选方案**：Mock 初始化也可使用 `@ExtendWith(MockitoExtension.class)`（GAgent 风格），与手动 `openMocks` 等效。任选其一，但模块内需统一。

### 3.2 Spring 集成测试

```java
@SpringBootTest
@Slf4j
public class XxxIntegrationTest {

    @MockBean                             // 替换 Spring 容器中的外部依赖
    private ExternalClient mockClient;

    @Autowired
    private XxxService realService;       // 使用真实 Bean

    @Autowired
    private XxxDoRepository realRepo;     // 使用真实 Repository

    @Test
    @DisplayName("集成测试描述")
    public void testSomething() {
        // 使用 Testcontainers 真实数据库（禁止 H2 模拟）
    }
}
```

**常用注解（按需使用）：**

| 注解 | 用途 |
|------|------|
| `@SpringBootTest` | 加载完整 Spring 上下文 |
| `@MockBean` | 替换容器中的 Bean 为 Mock |
| `@TestMethodOrder(MethodOrderer.OrderAnnotation.class)` | 有序执行测试 |
| `@Order(N)` | 指定测试执行顺序 |
| `@Execution(ExecutionMode.SAME_THREAD)` | 单线程执行 |
| `@DirtiesContext(classMode = DirtiesContext.ClassMode.AFTER_CLASS)` | 测试后清理上下文 |
| `@Timeout(30)` | 超时控制 |
| `@TestPropertySource(properties = {...})` | 覆盖配置属性 |
| `@AutoConfigureMockMvc` | 配置 MockMvc（Web 层测试） |

### 3.3 反射注入不可达字段（可选规则）

当需要注入 `@Value` 属性或无 setter 的私有字段时：

```java
@BeforeEach
void setUp() {
    ReflectionTestUtils.setField(underTest, "fieldName", mockValue);
}
```

---

## 4. 测试数据准备

### 4.1 单元测试数据（强规则）

- `@BeforeEach` 中构建测试数据
- 使用 `@Builder` 链式构造（DTO/DO 的 Builder 模式）

```java
@BeforeEach
void setUp() {
    testUser = UserDto.builder()
        .id(1)
        .userName("test")
        .build();
}
```

### 4.2 集成测试数据（强规则）

涉及数据库的集成测试**必须使用 Testcontainers** 提供真实 MySQL 环境：

```java
@SpringBootTest
@Testcontainers
class XxxIntegrationTest {

    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.datasource.username", mysql::getUsername);
        registry.add("spring.datasource.password", mysql::getPassword);
    }
}
```

> **禁止**使用 H2 模拟 MySQL 做集成测试——SQL 方言差异导致测试不可靠。

---

## 5. Mock 规范

### 5.1 when-then 基本模式（强规则）

```java
// Stub 方法调用
when(mockDep.findByUserId(anyString())).thenReturn(mockResult);
when(mockDep.findById(anyInt())).thenReturn(Optional.of(mockEntity));

// Stub void 方法
doNothing().when(mockDep).execute(any());

// Stub 抛异常
doThrow(new RuntimeException("fail")).when(mockDep).execute(any());

// 使用 thenAnswer 动态返回
when(mockDep.findById(anyInt())).thenAnswer(invocation -> {
    Integer id = invocation.getArgument(0);
    return testDataMap.get(id);
});
```

### 5.2 验证调用（强规则）

```java
verify(mockDep, times(1)).execute(any());          // 验证调用次数
verify(mockDep, never()).delete(anyInt());          // 验证未调用
verify(mockDep, atLeastOnce()).save(any());         // 验证至少一次
```

### 5.3 参数捕获（可选规则）

```java
ArgumentCaptor<XxxDo> captor = ArgumentCaptor.forClass(XxxDo.class);
verify(mockRepo).save(captor.capture());
XxxDo saved = captor.getValue();
assertThat(saved.getName()).isEqualTo("expected");
```

---

## 6. 测试命名与位置

### 6.1 测试类命名（强规则）

| 模式 | 示例 | 说明 |
|------|------|------|
| `*Test.java` | `NginxUtilTest.java` | 单元测试 / 集成测试 |
| `*IntegrationTest.java` | `CmdbQueryIntegrationTest.java` | 明确标识集成测试（可选后缀） |
| `*ApplicationTests.java` | `GimsAdminApplicationTests.java` | 骨架冒烟测试 |

### 6.2 测试文件位置（强规则）

- `src/test/java/` 下，包路径与主代码一致
- 测试资源：`src/test/resources/`

### 6.3 测试方法命名（可选规则，三种候选方案）

| 风格 | 示例 | 来源 |
|------|------|------|
| `methodName_scenario` | `createSession_Success` | GAgent |
| `testXxx` | `testDefaultBuild` | GAgent |
| `shouldXxx` | `shouldBuildLinuxCurlCommand` | GAgent |

> 模块内统一使用一种风格即可。

---

## 7. 未使用的测试能力（参考）

以下测试能力在三个项目中几乎未被使用，但可供新项目参考：

| 能力 | 说明 |
|------|------|
| `@DataJpaTest` | Repository 层切片测试（推荐引入） |
| `@WebMvcTest` | Controller 层切片测试（推荐引入） |
| `@JsonTest` | JSON 序列化测试 |
| JaCoCo | 代码覆盖率报告（推荐引入） |

---

## 8. 测试质量要求（可选规则）

1. **Service 层**：每个公开方法至少 1 个正常路径 + 1 个异常路径测试
2. **Repository 层**：每个自定义查询方法至少 1 个测试
3. **Controller 层**：每个端点至少 1 个正常响应 + 1 个错误响应测试
4. **工具类**：每个 public 方法至少 1 个测试
