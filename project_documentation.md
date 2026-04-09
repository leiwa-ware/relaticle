# Relaticle CRM 工程解读文档

## 1. 背景 (Background)

Relaticle 是一款专为 AI Agent（如 Claude, GPT 等）打造的开源 CRM（客户关系管理）系统。在传统的 CRM 市场中（如 HubSpot, Salesforce），定制化通常较为复杂，且对最新的 AI Agent 集成（特别是 MCP，即 Model Context Protocol）支持有限或闭源。

Relaticle 的出现填补了这一空白，它为开发者主导的团队、AI 初创公司以及中小型企业提供了一个**无供应商锁定**、**隐私优先（自托管、AGPL-3.0 协议）**的现代 CRM 基础设施。

## 2. 目的 (Purpose)

- **AI 原生集成**：通过内置的生产级 MCP Server，使外部 AI 助手能够安全、直接地进行 CRM 数据的增删改查。
- **极致的扩展性**：提供强大的自定义字段（Custom Fields）引擎，用户无需修改底层数据库结构即可灵活增减业务字段。
- **多团队/多租户隔离**：支持 SaaS 级别的多团队工作区隔离（Multi-Team Isolation），保证数据安全。
- **现代化体验**：为最终用户提供现代化、响应式的操作台体验，同时为开发者提供完善的 REST API。

## 3. 实现方法 (Implementation Method)

### 3.1 前台实现 (Frontend)
前台主要采用了 **TALL Stack** 架构，并重度依赖 **Filament 5** 构建后台管理界面：
- **Tailwind CSS**：提供现代化、原子化的 UI 样式。
- **Alpine.js**：处理轻量级的前端交互状态。
- **Laravel Blade & Livewire 4**：基于 `app/Livewire/` 和 `resources/views/`，提供类似 SPA（单页应用）的无刷新响应式体验。
- **Filament PHP**：位于 `app/Filament/`，主要利用 `Resources`（如 `CompanyResource.php`, `OpportunityResource.php`）快速构建出数据表格、表单和数据统计看板。

### 3.2 后台实现 (Backend)
后台基于 **PHP 8.4** 和 **Laravel 12** 构建，代码结构严谨：
- **设计模式**：采用 Action 模式（位于 `app/Actions/`）封装核心业务逻辑（如 `CreateCompany`, `DeleteTask`），确保 Web 界面、API 和 MCP 工具可以复用同一套逻辑。
- **AI/MCP 层**：在 `app/Mcp/` 目录下实现了独立的 MCP Server，内置了多达 30 个 Tool（如 `CreateOpportunityTool.php`, `ListNotesTool.php`），使得大语言模型可以直接调用。
- **REST API & 中间件**：`app/Http/Controllers/API` 和丰富的 Middleware 实现了数据对外的标准化暴露。
- **异步与队列**：结合 Redis 和 Laravel Horizon 处理异步任务（如发送邮件、AI 总结生成 `RecordSummaryService`、批量导入处理等）。

### 3.3 数据库相关实现 (Database)
数据库（要求 PostgreSQL 17+）的设计非常独特，采用了类似 EAV（实体-属性-值）的高级变种来支持极其灵活的自定义字段：
- **主键设计**：核心业务模型（如 `Company`, `Opportunity`, `People`, `Task`, `Note`）全面采用 **ULID** 作为主键，有利于分布式扩展和按时间排序。
- **多租户隔离**：所有核心实体表和关联表都包含 `team_id` 字段（部分称为 `tenant_id`），并通过 `app/Models/Scopes/TeamScope.php` 实现了底层的全局作用域隔离。
- **轻量级主表与自定义字段分离**：
  - 观察 `opportunities` 或 `companies` 的 Migration 可以发现，主表仅保留了基础元数据（如 `id`, `name`, `team_id`, `creator_id`, `created_at` 等）。
  - 核心的业务数据（如商机金额、阶段、联系人职务等）通过 `Relaticle\CustomFields` 包存储在动态表 `custom_fields`, `custom_field_options`, `custom_field_values` 中。
  - `custom_field_values` 表使用了多态关联（`entity_type`, `entity_id`）并包含多种数据类型的列（`string_value`, `integer_value`, `json_value` 等）来承载所有自定义业务数据。

## 4. 机能的一栏 (Feature List)

1. **核心 CRM 对象管理**：客户/公司 (Companies)、联系人 (People)、商机 (Opportunities)、任务 (Tasks)、笔记 (Notes)。
2. **高级自定义字段引擎**：支持 22 种字段类型、字段级加密、条件可见性、颜色标签和唯一性校验。
3. **MCP Server 代理集成**：内置 30 个标准 MCP Tools，支持 AI 模型上下文协议发现与调用。
4. **多团队/多租户隔离**：支持多工作区、成员邀请及权限控制。
5. **智能导入向导 (Import Wizard)**：基于推断与映射的 CSV/Excel 数据导入模块。
6. **REST API 与令牌管理**：提供基于 Sanctum 的 Personal Access Tokens 以供外部系统集成。
7. **AI 智能摘要 (AI Summary)**：为长文本和实体记录提供 AI 驱动的总结提取功能。

## 5. 详细说明 (Detailed Descriptions)

### 5.1 核心 CRM 实体关系 (Entity Relationships)
- **Company (公司)**：处于 CRM 拓扑的中心。可以关联多个 `People`（联系人）和 `Opportunity`（商机）。
- **People (联系人)**：对应具体的客户个体。
- **Opportunity (商机)**：销售流程的核心，记录交易状态，关联到特定的 `Company` 和 `People`。
- **Task & Note (任务与笔记)**：作为多态模型（Polymorphic Relations），可以同时附加到公司、联系人或商机上（例如，某个会议笔记同时挂载到公司和特定商机记录下）。

### 5.2 自定义字段系统 (Custom Field Architecture)
这是数据库设计的精髓所在（位于 `2025_02_07_192236_create_custom_fields_table.php`）：
- **动态配置**：系统管理员可以在界面上新增字段（如给“商机”新增一个“预计关单日”字段），记录保存在 `custom_fields` 表。
- **无需 Migration**：当用户为某条商机填入该字段值时，数据被写入 `custom_field_values` 表（通过 `date_value` 存储），从而避免了频繁的 DDL 操作（Schema 变更），完美契合 SaaS 平台的诉求。
- **模型集成**：在 Laravel 模型中通过引入 `UsesCustomFields` Trait，使得读写自定义字段就像读写普通 ORM 属性一样自然。

### 5.3 AI 与 MCP (Model Context Protocol) 模块
在 `app/Mcp/` 下，系统提供了面向 AI Agent 的协议支持。
- **Tools 暴露**：例如 `CreateCompanyTool.php` 包含了明确的 Schema，AI 可以读取这些 Schema 知道如何格式化 JSON 请求来创建一个公司记录。
- **权限安全**：MCP 模块完全融入了系统的鉴权（TokenAbilities），确保 AI Agent 仅能访问授权的 `team_id` 下的数据，防止越权访问。

### 5.4 导入与初始化模块 (Import Wizard & OnboardSeed)
- **ImportWizard**：`packages/ImportWizard` 实现了复杂的数据导入流，包含字段猜测推断（`DataTypeInferencer`）和映射匹配机制（`MatchResolver`），帮助新用户快速从旧系统迁移数据。
- **OnboardSeed**：支持使用 YAML 文件声明测试或初始的演示数据结构（Fixture），并通过 Registry 模式自动处理模型间的依赖和自定义字段的注入。
