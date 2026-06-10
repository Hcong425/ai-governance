# Java项目规范索引器（Spec Index）

## 一、系统说明

本文件是整个规范体系的**入口索引文件（Entry Point）**。

Claude Code 在执行任何规范相关操作前，必须优先读取本文件，用于：

- 理解规范体系结构
- 确认文件职责边界
- 判断修改影响范围
- 建立依赖关系图
- 避免跨文件冲突

---

## 二、规范文件总览

本项目包含以下规范文件：

### 01 - 技术选型层（Technology Stack）
📄 01-technology-stack.md

职责：
- Java版本
- Spring Boot版本
- ORM框架（JPA / jOOQ）
- 数据库选型
- 构建工具
- 序列化方案
- 日志框架
- 中间件选型

⚠️ 优先级：最高（不可被其他规范覆盖）

---

### 02 - 架构层（Architecture Rules）
📄 02-architecture-rules.md

职责：
- 分层架构设计（传统三层架构）
- 模块划分
- 包结构规范
- 依赖方向控制（Controller → Service → Repository）
- 模块通信方式

---

### 03 - 数据访问层（Persistence Rules）
📄 03-persistence-rules.md

职责：
- JPA 实体（DO）设计规范
- Repository / jOOQ 设计规范
- 软删除规范
- 事务管理
- JDBC Template 规范
- Flyway 数据库迁移

---

### 04 - 接口层（API Rules）
📄 04-api-rules.md

职责：
- DTO 设计规范（含基类体系、实体转换）
- Controller 规范（URL、参数绑定、返回值）
- Swagger 文档规范
- 请求校验

---

### 05 - 编码层（Coding Rules）
📄 05-coding-rules.md

职责：
- Java编码规范
- 命名规则
- Lombok使用规范
- MapStruct规范
- 异常处理规范
- 日志规范

---

### 06 - 测试层（Testing Rules）
📄 06-testing-rules.md

职责：
- 单元测试规范
- 集成测试规范
- Mock策略
- 测试数据构造
- 覆盖率要求
- 测试分层策略

---

## 三、依赖关系图（非常重要）

规范之间存在严格依赖关系：

```text
technology-stack
        ↓
architecture-rules
        ↓
persistence-rules
        ↓
api-rules
        ↓
coding-rules
        ↓
testing-rules
```