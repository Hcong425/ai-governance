# API 接口规范 — API Rules

> Controller、DTO、Swagger 规范。Lombok 注解细节参见 [05-coding-rules.md §2](05-coding-rules.md#2-lombok-使用规范)。

---

## 1. DTO 设计规范

### 1.1 标准 DTO 模板（强规则）

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class XxxDto {

    @Schema(description = "字段说明")   // 对外暴露的 DTO 必须加 @Schema
    private String name;

    private Integer status;
}
```

**规则**：
- 四个注解缺一不可：`@Builder` 需要全参构造器，Jackson 反序列化需要无参构造器
- 字段统一显式声明 `private`，**禁止**包级可见
- 对外暴露的 DTO 字段必须加 `@Schema(description = "...")`

### 1.2 有继承的 DTO 模板（可选规则）

```java
// 简单继承 — 用 builderMethodName 避免冲突
@Data
@AllArgsConstructor
@NoArgsConstructor
@Builder(builderMethodName = "subBuilder")
@EqualsAndHashCode(callSuper = false)
public class CdnDomainDto extends CdnDomainSimple {
    // 子类特有字段
}

// 复杂继承层次 — 用 @SuperBuilder
@Data
@SuperBuilder
@NoArgsConstructor
@AllArgsConstructor
@EqualsAndHashCode(callSuper = false)
public class AdvancedDto extends BaseDto {
    // 子类特有字段
}
```

### 1.3 DTO 基类体系（强规则）

```
Dto (abstract, 标记接口)
├── Command (abstract, CUD 操作标记)
├── Query (abstract, 查询操作标记)
│   └── PageQuery (abstract, 分页字段)
├── Response (基类: success, code, message)
│   ├── SingleResponse<T> (单对象)
│   ├── MultiResponse<T> (集合)
│   └── PageResponse<T> (分页)
```

- 基类定义在 `common-dto` 模块，参见 [02-architecture-rules.md §1.4](02-architecture-rules.md#14-公共模块commons强规则)
- 分页查询请求继承 `PageQuery`，写操作请求继承 `Command`

### 1.4 DTO ↔ DO 转换（强规则）

统一使用 **MapStruct**：

```java
@Mapper(componentModel = "spring")
public interface XxxConverter {
    XxxDto toDto(XxxDo entity);
    XxxDo toDo(XxxDto dto);
}
```

> **禁止**使用 `BeanUtils.copyProperties` 作为主要转换方案。参见 [03-persistence-rules.md §9](03-persistence-rules.md#9-实体转换规范)。

---

## 2. Controller 规范

### 2.1 类级注解（强规则）

```java
@Slf4j
@RestController
@RequestMapping("/api/xxx")
@Tag(name = "模块名")
public class XxxController {

    private final XxxService xxxService;

    public XxxController(XxxService xxxService) {
        this.xxxService = xxxService;
    }
}
```

### 2.2 URL 规范（强规则）

- 统一 `/api/` 前缀
- 资源名使用驼峰：`/api/alertItems`、`/api/collectInstances`
- RESTful 标准方法映射：

| HTTP 方法 | URL 模式 | 用途 |
|-----------|---------|------|
| `GET` | `/api/resource` | 列表查询（可带 `@RequestParam`） |
| `GET` | `/api/resource/{id}` | 详情 |
| `POST` | `/api/resource` | 新增 |
| `PUT` | `/api/resource/{id}` | 更新 |
| `DELETE` | `/api/resource/{id}` | 删除 |

### 2.3 参数绑定（强规则）

| 来源 | 注解 | 要求 |
|------|------|------|
| 请求体（POST/PUT） | `@RequestBody` | 必须加 `@Valid` 触发校验 |
| URL 路径 | `@PathVariable` | — |
| 查询参数 | `@RequestParam` | — |

```java
@PostMapping
@Operation(summary = "新增配置")
public void save(@RequestBody @Valid XxxSave cmd) { ... }

@GetMapping("/{id}")
@Operation(summary = "获取详情")
public SingleResponse<XxxDto> get(@PathVariable Integer id) { ... }

@GetMapping
@Operation(summary = "分页查询")
public PageResponse<XxxDto> list(@RequestParam(defaultValue = "1") Integer page,
                                  @RequestParam(defaultValue = "20") Integer pageSize) { ... }
```

### 2.4 返回值类型（强规则）

| 场景 | 必须使用的返回类型 |
|------|------------------|
| 单对象 | `SingleResponse<T>` |
| 集合 | `MultiResponse<T>` |
| 分页 | `PageResponse<T>` |
| 空响应（新增/更新/删除） | `void` |

> **禁止**返回裸 `List<T>`、裸 `T`、裸 `Map<K,V>`。
>
> 新代码分页统一用 `PageResponse<T>`，废弃 `PageList<T>`。

---

## 3. Swagger 文档规范（强规则）

| 位置 | 注解 | 示例 |
|------|------|------|
| Controller 类 | `@Tag(name = "模块名")` | `@Tag(name = "CDN 管理")` |
| 方法 | `@Operation(summary = "描述")` | `@Operation(summary = "获取域名列表")` |
| 方法参数 | `@Parameter(name = "id", description = "域名ID")` | — |
| DTO 字段 | `@Schema(description = "字段说明")` | `@Schema(description = "域名名称")` |

---

## 4. 请求校验（强规则）

- POST/PUT 请求体必须加 `@Valid`
- 校验注解使用 Jakarta Bean Validation（`@NotNull`、`@NotBlank`、`@Size` 等）
- 校验失败由 `GlobalExceptionHandler` 统一捕获 `MethodArgumentNotValidException`，返回 HTTP 400
