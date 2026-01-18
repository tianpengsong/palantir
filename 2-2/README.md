# Palantir Foundry 技术调研报告

## 概述

本调研基于 Palantir Foundry 平台的系列技术文档,深入分析了该平台的技术框架、核心功能和最佳实践。Palantir Foundry 是一个企业级数据集成与分析平台,主要用于构建可靠的数据管道和数据转换工作流。

---

## 技术框架

### 1. Code Repositories（代码仓库）

Code Repositories 是 Palantir Foundry 中用于编写数据转换逻辑的核心工具。

**核心特性:**
- 使用 Python 和 PySpark 编写数据转换代码
- 支持从单输入/单输出到复杂的多输入/多输出数据管道
- 提供两种主要装饰器:
  - `@transform_df`: 处理简单的单输出任务
  - `@transform`: 处理复杂的多输出任务

**关键功能:**
- 数据预览 (Preview): 基于样本数据快速验证逻辑
- 完整构建 (Build): 在完整数据集上运行计算
- 数据血缘 (Data Lineage): 可视化数据管道结构

### 2. 增量转换（Incremental Transforms）

增量转换是优化大规模数据处理性能的关键技术。

**核心理念:**
- 仅计算新增数据,而非重新计算全部历史数据
- 大幅缩短计算时间,从小时级降至秒级

**关键机制:**
- **追加事务 (Append Transaction)**: 新文件名触发增量计算
- **更新事务 (Update Transaction)**: 同名文件替换触发全量重算
- **语义版本控制 (Semantic Versioning)**: 通过提升版本号强制全量重算

**最佳实践:**
- 使用处理时间戳验证增量构建效果
- 理解文件事务类型对增量性的影响
- 合理使用 `semantic_version` 参数管理代码变更

### 3. 测试框架

#### 单元测试 (Unit Testing)

**环境配置:**
- 使用 pytest 作为测试框架
- 在 `build.gradle` 中激活 pytest 插件
- 创建 `test` 包遵循 pytest 命名规范

**PySpark 测试要点:**
- 提取业务逻辑为独立函数便于测试
- 使用 `spark_context` Fixture 创建测试数据
- 避免使用 `is` 比较字符串,应使用 `==`
- 利用 IDE 的 Linter 功能避免常见错误

### 4. 库管理系统

#### 创建 Python 库

**步骤:**
1. 创建 Repository 并选择 "Python Library" 类型
2. 组织代码结构,重命名包名
3. 提交代码后创建 Tag 触发发布

#### 使用库

**步骤:**
1. 在新分支中添加库依赖
2. 修改 `meta.yaml` 文件添加库引用
3. 从库中导入所需函数
4. 处理 Python 版本兼容性问题

**注意事项:**
- 修改依赖配置会触发 Conda 重新解析,可能延长 CI 时间
- 可通过固定版本号优化依赖解析性能

### 5. 数据质量管理

#### Data Expectations（数据期望）

**核心价值:**
- 防止脏数据在管道中传播
- "过期优于错误"的设计理念
- 在数据源头进行质量控制

**实现方式:**
- 逻辑检查: 如验证出发时间早于到达时间
- 格式验证: 使用正则表达式验证数据格式
- 支持输入和输出双向验证

**失败策略:**
- 终止构建 (默认): 阻止不良数据传播
- 仅警告: 记录问题但允许继续执行

### 6. 文件处理

#### Excel 文件解析

**技术要点:**
- 上传到无架构数据集 (Without Schema)
- 使用 `@transform` 而非 `@transform_df`
- 导入 `xlrd` 库处理 Excel 文件
- 手动定义 Schema 并创建 DataFrame

**处理流程:**
1. 读取文件系统获取文件列表
2. 以二进制模式打开 Excel 文件
3. 解析工作表提取表头和数据
4. 构建 PySpark DataFrame 并输出

---

## 开发流程与最佳实践

### 1. 代码审查 (Code Review)

**核心原则:** 代码应当是显式的、有上下文关联的且易于阅读的

**可读性提升:**
- 处理过长代码行,使用隐式续行
- 使用显式命名,避免中间变量
- 注重代码局部性,变量定义靠近使用处
- 使用空白行区分逻辑段落

**PySpark 最佳实践:**
- 使用 `unionByName` 替代普通 `union`
- Join 操作使用关键字参数
- 显式指定 Join 类型
- 先清理后 Join,避免列名冲突
- 对小表使用 `broadcast` hint 优化性能

**应避免的反模式:**
- 将数据拉取到 Driver 端处理
- 不必要的类型转换
- 使用 `concat` 构建主键(可能产生 null)
- 无参数的 `drop_duplicates`
- 过度使用 `fillna`

### 2. 开发工作流

**分支管理:**
- 保护 Master 分支,设置审批机制
- 所有开发在独立分支进行
- 使用描述性分支名称

**迭代与调试:**
- 使用 Preview 快速验证(基于 10,000 行样本)
- 配置自定义输入策略进行针对性调试
- 使用断点调试器分析复杂逻辑
- 查看 DataFrame 元数据和 Schema

**构建与提交:**
- 编写描述性的提交信息
- 使用 RID 替代文件路径提高稳健性
- 构建前确保代码检查完成
- 避免在 Monocle 中过早构建

### 3. Pull Request 最佳实践

**创建前准备:**
- 与 Master 分支同步,避免冲突
- 自我审查代码,删除测试代码

**PR 描述清单:**
1. **变更摘要**: 简明列出具体更改
2. **构建链接**: 证明数据集及下游成功构建
3. **结构对比**: 提供与 Master 的 Schema 和数据对比
4. **内容验证**: 使用 Contour 分析验证业务逻辑
5. **后续行动**: 明确合并后的操作事项

**审核与合并:**
- 使用 "Work in Progress" 标记未完成的 PR
- 要求通过自动检查和管理员审批
- 合并后在 Master 上构建验证
- 等待 Ontology 同步完成

---

## 如何应用

### 数据管道构建

1. **创建数据仓库**: 初始化 Code Repository 为 "Data Transforms in Python"
2. **编写转换逻辑**: 使用 PySpark 实现数据转换
3. **多数据源整合**: 通过 Join 操作合并多个数据集
4. **质量控制**: 添加 Data Expectations 验证数据质量
5. **增量优化**: 对大规模数据启用增量转换

### 代码复用

1. **创建共享库**: 将通用逻辑封装为 Python Library
2. **版本管理**: 使用 Git Tag 发布库版本
3. **跨项目引用**: 在 meta.yaml 中添加库依赖
4. **函数导入**: 从库中导入所需功能

### 团队协作

1. **分支开发**: 创建功能分支进行开发
2. **代码测试**: 编写单元测试保证代码质量
3. **代码审查**: 遵循最佳实践进行代码审查
4. **Pull Request**: 提供完整的验证证据
5. **持续集成**: 通过自动化检查保证质量

### 数据处理场景

**场景 1: 批量数据ETL**
- 使用 Code Repository 构建 ETL 管道
- 启用增量转换处理新数据
- 添加 Data Expectations 验证数据质量

**场景 2: 复杂文件处理**
- 解析 Excel 等非结构化文件
- 自定义 Schema 定义
- 转换为标准数据集供下游使用

**场景 3: 数据质量监控**
- 定义业务规则作为 Data Expectations
- 设置失败策略阻止脏数据传播
- 通过 Data Health 视图监控数据质量

---

## 技术栈

- **编程语言**: Python
- **数据处理框架**: PySpark
- **测试框架**: pytest
- **版本控制**: Git
- **依赖管理**: Conda
- **构建工具**: Gradle

---

## 文档清单

本调研基于以下 10 篇技术文档:

1. [Code Repositories](01-Code%20Repositories.md) - 代码仓库基础
2. [How to Write Incremental Data Transforms](02-How%20to%20Write%20Incremental%20Data%20Transforms%20in%20Palantir%20Foundry.md) - 增量转换
3. [How to Unit Test PySpark](03-How%20to%20Unit%20Test%20PySpark%20in%20Palantir%20Foundry.md) - 单元测试
4. [How to Create a Python Library](04-How%20to%20Create%20a%20Python%20Library%20in%20Palantir%20Foundry.md) - 创建库
5. [How to Consume a Library](05-How%20to%20Consume%20a%20Library%20in%20Palantir%20Foundry.md) - 使用库
6. [How to Use Data Expectations](06-How%20to%20Use%20Data%20Expectations%20in%20Palantir%20Foundry.md) - 数据期望
7. [How to Parse Excel Files](07-How%20to%20Parse%20Excel%20Files%20into%20a%20Usable%20Dataset%20in%20Palantir%20Foundry.md) - Excel 处理
8. [Reviewing Code and Best Practices](08-Reviewing%20Code%20and%20Best%20Practices.md) - 代码审查
9. [Development Process and Pipeline Craftsmanship](09-Development%20Process%20and%20Pipeline%20Craftsmanship%20in%20Palantir%20Foundry.md) - 开发流程
10. [Best Practices for Creating Pull Requests](10-Best%20practices%20for%20Creating%20Pull%20Requests%20in%20Palantir%20Foundry.md) - PR 最佳实践

---

## 总结

Palantir Foundry 是一个功能强大的企业级数据平台,通过 Code Repositories、增量转换、数据质量管理等核心功能,为用户提供了完整的数据管道构建和管理解决方案。平台强调代码质量、测试驱动开发和团队协作,通过一系列最佳实践帮助企业构建可靠、高效、可维护的数据处理系统。

**核心优势:**
- 强大的数据转换能力(基于 PySpark)
- 智能的增量处理机制
- 完善的数据质量控制
- 规范的开发流程和最佳实践
- 良好的代码复用和库管理机制

**适用场景:**
- 大规模数据 ETL 处理
- 复杂数据管道构建
- 企业级数据集成
- 数据质量监控与治理
- 团队协作的数据开发项目
