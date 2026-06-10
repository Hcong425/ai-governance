# 持久层规范 — Persistence Rules

---

## 1. ORM 选择策略

> **由 [02-architecture-rules.md §2.1](02-architecture-rules.md#21-orm-策略强规则) 统一定义。**
>
> JPA（CRUD）→ jOOQ（动态查询）→ JDBC Template（特殊 SQL/DDL）

---

## 2. JPA 实体（DO）设计规范

### 2.1 命名与位置（强规则）

- 类名后缀：`*Do.java`（**禁止**使用 `*DO.java`）
- 位置：`domain/dataobject/`（参见 [02-architecture-rules.md §1.5](02-architecture-rules.md#15-各服务模块标准布局强规则)）
- 与数据库表一一对应

### 2.2 标准 DO 模板（强规则）

```java
@Getter
@Setter
@Builder
@RequiredArgsConstructor
@Entity
@Table(name = "m_xxx")
public class XxxDo {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;

    @Version
    @Column(name = "version", nullable = false)
    private Integer version;

    @CreationTimestamp
    @Temporal(TemporalType.TIMESTAMP)
    @Column(name = "create_time")
    private Date createTime;

    @UpdateTimestamp
    @Temporal(TemporalType.TIMESTAMP)
    @Column(name = "update_time")
    private Date updateTime;

    @Column(name = "deleted", nullable = false)
    private boolean deleted;

    // 业务字段...
}
```

> **JPA 实体禁止 `@Data`**，使用 `@Getter @Setter @Builder @RequiredArgsConstructor`。

### 2.3 必须字段（强规则）

| 字段 | 类型 | 注解 | 说明 |
|------|------|------|------|
| `id` | `Integer` | `@Id` + `@GeneratedValue(strategy = GenerationType.IDENTITY)` | 自增主键 |
| `version` | `Integer` | `@Version` + `@Column(nullable = false)` | 乐观锁（**可选**，涉及并发更新的表建议使用） |
| `createTime` | `Date` | `@CreationTimestamp` + `@Temporal(TIMESTAMP)` | 创建时间 |
| `updateTime` | `Date` | `@UpdateTimestamp` + `@Temporal(TIMESTAMP)` | 更新时间 |
| `deleted` | `boolean` | `@Column(nullable = false)` | 软删除标记 |

> **`@Version` 为可选字段**：GIMS 项目在所有 DO 上使用 `@Version` 乐观锁；GAgent/GCDN 未使用。建议涉及并发更新的表使用 `@Version`。

### 2.4 枚举字段（强规则）

```java
@Enumerated(EnumType.STRING)  // 持久化为字符串，不是序数
@Column(name = "area")
private Area area;
```

- 使用 `@Enumerated(EnumType.STRING)` — **禁止**使用 `EnumType.ORDINAL`

### 2.5 JPA 继承（可选规则）

当需要 JPA 实体继承时：

```java
@Getter
@Setter
@SuperBuilder
@RequiredArgsConstructor
@EqualsAndHashCode(callSuper = false)
@Entity
@Inheritance(strategy = InheritanceType.JOINED)
public class NumberNodeDo { ... }

@Getter
@Setter
@SuperBuilder
@RequiredArgsConstructor
@EqualsAndHashCode(callSuper = true)
@Entity
public class NumberNodeVirtualDo extends NumberNodeDo { ... }
```

- 父类和子类都必须使用 `@SuperBuilder` 替代 `@Builder`
- 子类 `callSuper = true` 确保 equals/hashCode 包含父类字段

### 2.6 @Accessors vs @Builder（可选规则）

两种流式构建方式二选一：

```java
// 方式 A：@Builder（推荐）
@Getter
@Setter
@Builder
@RequiredArgsConstructor
public class EntityDo { ... }
// 使用：EntityDo.builder().name("foo").deleted(false).build()

// 方式 B：@Accessors(chain = true)
@Getter
@Setter
@Accessors(chain = true)
@Entity
public class EntityDo { ... }
// 使用：new EntityDo().setName("foo").setDeleted(false)
```

> **建议**：DTO 统一用 `@Builder`；DO 可用 `@Accessors(chain = true)` 替代（尤其在需要 JPA 实体修改后链式 setter 的场景）。

---

## 3. Repository 设计规范

### 3.1 命名与位置（强规则）

- 接口命名：`XxxDoRepository`
- 位置：`repository/`（参见 [02-architecture-rules.md §1.5](02-architecture-rules.md#15-各服务模块标准布局强规则)）
- 示例：`UserDoRepository` 操作 `UserDo` 实体

### 3.2 接口继承（强规则）

```java
public interface XxxDoRepository
        extends JpaRepository<XxxDo, Integer> {         // 必须：标准 CRUD

    // 派生方法名查询
    List<XxxDo> findByDeletedIsFalse();
    XxxDo findByIdAndDeletedIsFalse(Integer id);

    // @Query 查询（简单场景）
    @Query("select o from XxxDo o where o.deleted = false")
    List<XxxDo> findAllActive();
}
```

| 父接口 | 必须/可选 | 用途 |
|--------|----------|------|
| `JpaRepository<Do, ID>` | **必须** | 提供标准 CRUD、分页、排序 |

> 动态查询/复杂 SQL 用 **jOOQ**，不使用 `JpaSpecificationExecutor`。

### 3.3 不需要的注解（强规则）

- **不需要** `@Repository` 注解 —— Spring Data JPA 自动代理
- **不需要** `@NoRepositoryBean`（除非是基类 Repository）

### 3.4 查询方式优先级

| 优先级 | 方式 | 适用场景 |
|--------|------|---------|
| 1 | 派生方法名 | 简单等值查询（1-3 个条件） |
| 2 | `@Query` JPQL | 固定复杂查询、多表 JOIN |
| 3 | **jOOQ** | 动态条件筛选、复杂 SQL |
| 4 | `@Query(nativeQuery = true)` | 必须使用数据库特有函数时 |

### 3.5 @Modifying 更新/删除（强规则）

```java
@Modifying
@Query("update XxxDo o set o.status = :status where o.id = :id")
void updateStatus(@Param("id") Integer id, @Param("status") String status);

@Modifying
@Query("update XxxDo o set o.deleted = true where o.id = :id")
void softDelete(@Param("id") Integer id);
```

- 更新/删除操作必须加 `@Modifying`
- 调用方必须在事务内执行（Service 层加 `@Transactional`）

---

## 4. 软删除规范

### 4.1 软删除模式（强规则）

所有 DO 必须遵守软删除模式：

1. **DO 字段**：必须包含 `boolean deleted` 字段
2. **查询过滤**：派生方法名追加 `AndDeletedIsFalse`；JPQL 追加 `where o.deleted = false`
3. **删除操作**：设置 `deleted = true` 后 `save()` 或 `saveAll()`，**不物理删除**
4. **不使用** Hibernate 的 `@Where` 或 `@SQLDelete` 注解（透明性差）

```java
// 查询示例
List<XxxDo> findByUserIdAndDeletedIsFalse(String userId);

// JPQL 示例
@Query("select o from XxxDo o where o.name = :name and o.deleted = false")
XxxDo findActiveByName(@Param("name") String name);

// 原生 SQL 示例
@Query(value = "select * from m_xxx where name = :name and deleted = 0", nativeQuery = true)
XxxDo findActiveByNameNative(@Param("name") String name);

// 删除示例
public void delete(Integer id) {
    XxxDo entity = repository.findByIdAndDeletedIsFalse(id)
        .orElseThrow(() -> new BusinessException(ErrorCode.PARAMS_ERROR, "not found"));
    entity.setDeleted(true);
    repository.save(entity);
}
```

---

## 5. 事务管理

### 5.1 事务声明（强规则）

| 场景 | 声明方式 |
|------|---------|
| 写操作 Service | `@Transactional(rollbackFor = Exception.class)`（类级别或方法级别） |
| 纯读 Service | 不标注 `@Transactional`，依赖 Repository 默认事务 |
| 只读读服务 | `@Transactional(readOnly = true)`（类级别，可选优化） |

### 5.2 rollbackFor（强规则）

- 所有 `@Transactional` 必须显式指定 `rollbackFor = Exception.class`
- 确保受检异常也能触发回滚

### 5.3 批量操作的 saveAll（可选规则）

```java
@Transactional(rollbackFor = Exception.class)
public void saveDomains(List<XxxDo> domains) {
    repository.saveAll(domains);  // 批量保存，自动在事务内
}
```

---

## 6. JDBC Template 规范

### 6.1 使用场景

仅在不支持 ORM 的数据源（如 TDengine）或极端复杂 SQL 场景使用。

### 6.2 注入方式

```java
@Component
@Slf4j
public class TaosJdbcService {
    private final NamedParameterJdbcTemplate namedJdbcTemplate;

    public TaosJdbcService(NamedParameterJdbcTemplate namedJdbcTemplate) {
        this.namedJdbcTemplate = namedJdbcTemplate;
    }
}
```

- 使用 `@Component`（不是 `@Repository`）
- 优先使用 `NamedParameterJdbcTemplate`（命名参数安全）

### 6.3 RowMapper

- 优先使用 `BeanPropertyRowMapper`（自动映射）
- 需要自定义映射时使用内联 lambda：`(rs, rowNum) -> { ... }`

---

## 7. Flyway 数据库迁移（强规则）

- 所有数据库变更通过 **Flyway** 管理
- SQL 文件放在 `db-migration/src/main/resources/db/migration/`
- 命名：`V1__init.sql`、`V2__user.sql` 等

**禁止**手工修改生产数据库。

---

## 8. jOOQ 动态查询（强规则）

jOOQ 替代 `JpaSpecificationExecutor`，提供编译期类型安全的 SQL：

```java
@Component
@Slf4j
public class CdnDao {
    private final DSLContext dsl;

    public CdnDao(DSLContext dsl) {
        this.dsl = dsl;
    }

    public List<CdnDo> findActiveByName(String name) {
        return dsl.selectFrom(CDN)
            .where(CDN.NAME.eq(name))
            .and(CDN.DELETED.isFalse())
            .fetchInto(CdnDo.class);
    }
}
```

- 命名：`XxxDao`，放在 `repository/`
- 注入 `DSLContext`，构造器注入

---

## 9. 实体转换规范

> **由 [04-api-rules.md §1.4](04-api-rules.md#14-dto--do-转换强规则) 统一定义：MapStruct，**禁止 `BeanUtils.copyProperties`**。**
