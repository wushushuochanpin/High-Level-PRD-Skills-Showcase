---
name: prd-writing
description: 【展示节选】PRD 书写规范入口。总则、角色矩阵、六项硬约束、交付物边界为可读样例；完整工作流、闸门、references 与脚本见商业授权版。
---

# PRD 书写规范（Skill）— 展示节选

将自然语言需求转为**可结构化解析、可评审、可落地开发与测试**的“机器友好 PRD”。核心：把说明性文本升级为可计算的结构化字段，并在**页面 ↔ 接口 ↔ 数据表 ↔ 权限 ↔ 埋点**之间建立一一对应映射。

本 skill 为**一个入口、多方向详述**：主文说明用途与总则，各方向完整模板与 Checklist 见 **references** 下对应文件，**不要精简内容**，按需查阅。

> **【展示版】** 本文件自「## 新增：需求澄清」起的**完整正文**、与授权版 `references/` 全文，仅随商业授权提供。**洽询微信：wushushuochanpin。**

## 何时使用本 Skill

- 撰写新 PRD 或把需求整理成 PRD 时。
- 评审 PRD 是否具备“可读、可实现、可验证”三要素时。
- 需要统一 PRD 目录结构、决策记录、章节写作要点时。
- 撰写前端逐页、后端接口、数据表与迁移、权限与安全、测试与验收、或机器可读格式与 AI Prompt 时，按方向查阅下方 reference 文件。

## 适用范围与角色矩阵

- **适用**：功能较完整的业务模块，尤其多角色协作的中后台/运营系统。
- **角色-关注点**（建议在 PRD 头部固定）：
  - 产品：需求边界、目标指标、功能拆解、决策依据、验收标准、上线灰度与兜底。
  - 设计：页面入口、页面导航、信息架构、交互规则、状态/异常/空态、组件复用、无障碍与响应式。
  - 前端：逐页字段（列/筛选/排序/操作）、接口契约、错误处理、埋点、权限控制点。
  - 后端：职责分解、接口设计、幂等/事务/一致性、权限校验、性能与限流、数据迁移与回滚。
  - 测试：功能/接口/权限/安全测试点、回归范围、验收用例与门槛。
  - 数据：埋点与日志粒度、宽表/汇总表口径、指标定义与观测、历史兼容。

## 六项写作 Skill（硬约束）

生成或评审 PRD 时，以下六项必须满足：

- **Skill A：从入口到容错**。写清入口路径、入口带参、参数缺失处理、重试阈值、告警与兜底；UI 交互与后端容错绑定（如短时重复点击 → 后端幂等校验）。
- **Skill B：把“成本/风险”显式写成策略**。如灰度走后端配置、灰度维度（比例/用户/地区/标签）与生效方式。
- **Skill C：每个关键链路都有可量化指标**。OKR/KR 级写关联准确率、延迟、覆盖率等，并说明如何观测。
- **Skill D：页面级规则写到字段粒度**。列表筛选项、默认值、时间范围、表头显示/自定义、hover、提示文案、权限过滤提示，用表格逐项枚举。
- **Skill E：数据记录先定粒度/主键/字段含义/必传**。埋点与日志表写清记录粒度、字段表、必传/选传、样例值。
- **Skill F：变更可追溯**。修改日志、评审纪要、决策理由可回溯。

## 交付物边界（硬约束）

生成或评审任何**面向业务方、研发、测试、设计**的交付物（含 PRD 正文、附录、评审意见、验收清单、机器可读 PRD-Struct / YAML、表格与说明）时：

- **不得**写入本 skill 仓库的**版权与商业授权元数据**（例如各 Markdown 文末「版权声明」与「洽询微信」段落、根目录 README 中的许可与禁止转售条款、授权洽询与联系方式、shell 脚本末尾版权/洽询注释的原文或同义改写）。
- 上述内容**仅**属于 skill 仓库文件，**不属于** PRD 或业务文档；即使用户要求「按 skill 全文输出」，也须**排除**这些元数据段落。
- 业务文档中如需记录成文信息，仅使用 PRD 惯例字段（如成文日期、时效性免责、修订记录），**不**套用本仓库的版权声明、洽购或联系方式措辞。

## 完整版 SKILL 目录（仅标题索引）

以下章节在**授权版** `SKILL.md` 中为**全文**，此处仅列名：

- 新增：需求澄清 + 现状能力优先（含 10 步工作流、档位与产物最小要求）
- 新增：PRD 新建与存储规范（`docs/prd/` 命名与质量检查）
- 新增：改造策略确认闸门（Replace / Migrate / Hybrid）
- 新增：相同或类似功能禁止重复建设
- 必选章节目录与设计理念（摘要）— 详表见 `references/structure-and-chapters.md`（授权版）
- 内置脚本说明（授权版含可执行脚本）

## 按方向查阅（references）

| 书写/评审内容 | 参考文件 |
|---------------|----------|
| 档位判定、small 单文档边界、各档位产物最小要求 | [references/tiering-and-deliverables.md](references/tiering-and-deliverables.md)（**本仓库全文样例**） |
| 必选章节目录完整表、示例句式、评审 Checklist、设计理念字段化模板 | [references/structure-and-chapters.md](references/structure-and-chapters.md) |
| 前端页面逐页、列表/详情/新增编辑/弹窗/设置、强制标注字段、无障碍与响应式、完整模板与 Checklist | [references/frontend.md](references/frontend.md) |
| 后端四层职责、接口契约、分页/排序/筛选、幂等、错误码、接口设计模板完整字段、权威参考 | [references/backend-api.md](references/backend-api.md) |
| 数据表设计、新增表 vs 改造表决策表、迁移步骤与回滚、权限与安全模板与 Checklist | [references/data-migration-permission.md](references/data-migration-permission.md) |
| 测试要点、验收用例（Given-When-Then）、三类测试清单、验收用例表示例 | [references/test-acceptance.md](references/test-acceptance.md) |
| 机器可读 PRD-Struct（YAML）、Prompt 模板、示例输入输出、交付物、Mermaid 示例 | [references/machine-format-prompt.md](references/machine-format-prompt.md) |

## 内置脚本（scripts）

> **【展示版】** 授权版提供 `next_prd_index.sh`、`init_prd_package.sh`、`validate_prd_package.sh` 的**完整实现**。本仓库仅含**占位脚本**，执行将提示洽询。

（授权版路径约定：`scripts/next_prd_index.sh`、`scripts/init_prd_package.sh`、`scripts/validate_prd_package.sh`，统一服务于 `docs/prd`。）

---

**版权声明**：出处 wushushuochanpin。本文件为**展示节选**，非完整授权版。

洽询微信：wushushuochanpin（商业授权、永久许可与更新）
