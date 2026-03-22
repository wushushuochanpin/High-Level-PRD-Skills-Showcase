# PRD Writing Skill — 中大型产品需求文档规范

把自然语言需求升级为**机器友好 PRD**：在**页面 ↔ 接口 ↔ 数据表 ↔ 权限 ↔ 埋点**之间建立可追溯的一一对应，让产品文档真正驱动开发、测试与灰度发布，而不是写完就锁进抽屉。方法论强调「先澄清问题、先盘现状、再出方案」，面向中大型中后台与多系统联动的改造与灰度场景。

---

## 本仓库定位（展示版）

本仓库为**商业 Skill 的公开展示节选**，用于让潜在合作方快速了解方法论结构、目录与脚本能力边界。**完整规范、持续更新与协作授权**以商业许可为准；下文「许可与使用」一节说明了授权范围与禁止事项。若需**完整仓库、永久许可范围、更新同步方式**，请通过文末联系方式洽询。

---

## 为什么需要这个 Skill？

- **PRD 经常和实现脱节**：文档说不清分页/排序/权限，开发靠猜，测试无据可依。
- **改造类需求容易翻车**：跳过现状审计直接写 To-Be，上线才发现影响面漏估、回滚没预案。
- **评审标准不统一**：不同作者、不同项目章节结构各异，难以复用与自动化。

本 Skill 提供**一套硬约束 + 多方向详述**：从需求澄清、角色与用户故事、现状审计、改造策略闸门，到前端逐页、后端接口、数据迁移与权限、测试验收、机器可读 YAML 与 AI Prompt，全部有**可执行的写作要点、示例句式与 Checklist**，并配套 PRD 包初始化与校验脚本。

---

## 核心亮点

| 维度 | 说明 |
|------|------|
| **六项写作 Skill（硬约束）** | 从入口到容错、成本/风险显式化、可量化指标、页面到字段粒度、数据粒度与必传、变更可追溯。 |
| **档位体系** | small / medium / large 按风险与影响面判定，明确每档最小交付内容与产物形态（单文档 / 专题包 / 扩展包）。 |
| **改造类闸门** | 需求澄清先行、As-Is 优先、Build vs Reuse、Replace/Migrate/Hybrid 策略确认、影响面矩阵与回归绑定，避免「没看清现状就上方案」。 |
| **多角色对齐** | 产品 / 设计 / 前端 / 后端 / 测试 / 数据各角色关注点与必填章节对应，评审有据可查。 |
| **机器可读 + AI 友好** | PRD-Struct（YAML）、OpenAPI/JSON Schema 映射、Mermaid 示例、可直接用作 AI 生成 PRD 的 Prompt 模板。 |
| **开箱即用脚本** | 按日期自增序号、按档位初始化 PRD 包骨架、命名与结构校验（含时间戳与免责声明），统一落盘 `docs/prd`。 |

---

## 目录结构

```
prd-writing/
├── README.md           # 本文件
├── SKILL.md            # 入口与总则：何时用、六项 Skill、工作流、档位、存储与闸门
├── references/         # 按方向详述（完整模板与 Checklist，不要精简）
│   ├── structure-and-chapters.md   # 必选章节目录、示例句式、设计理念字段化
│   ├── tiering-and-deliverables.md # 档位判定与产物最小要求
│   ├── frontend.md                 # 前端逐页（列表/详情/编辑/弹窗/设置）、分页器与无障碍
│   ├── backend-api.md             # 后端四层、接口契约、分页/幂等/错误码/限流
│   ├── data-migration-permission.md # 数据表、迁移与回滚、权限与敏感字段脱敏
│   ├── test-acceptance.md         # 测试要点、验收用例（Given-When-Then）、回归矩阵
│   └── machine-format-prompt.md   # PRD-Struct YAML、Prompt 模板、交付物清单
└── scripts/
    ├── next_prd_index.sh          # 当日自增序号
    ├── init_prd_package.sh        # 按档位初始化 PRD 包
    └── validate_prd_package.sh    # 命名、结构、核心章节与回滚相关校验
```

---

## 适用场景

- **中后台 / 多角色协作系统**：权限矩阵、列表/详情/编辑、接口与数据表一一对应。
- **改造类需求**：已有生产系统，需要 As-Is 盘点、影响面矩阵、灰度与回滚策略。
- **希望 PRD 可被工具与 AI 消费**：生成 OpenAPI、JSON Schema、Mermaid，或由 AI 按模板补全 PRD 片段。

---

## 如何使用

### 作为 Cursor / 兼容 Skill 使用

将本仓库放入 `.cursor/skills/prd-writing`（或你使用的 Skill 目录），在 Cursor 中通过 Skill 名称 `prd-writing` 引用。撰写或评审 PRD 时让 AI 按本 Skill 与 `references/` 下对应文件执行。

### 作为独立 PRD 规范与脚本使用

- **写 PRD 时**：以 `SKILL.md` 为总则，按「前端 / 后端 / 数据 / 测试 / 机器可读」查阅 `references/` 下对应文件。
- **初始化 PRD 包**：`./scripts/init_prd_package.sh <feature_name> [small|medium|large] [docs_prd_path]`
- **校验已有 PRD 包**：`./scripts/validate_prd_package.sh [--legacy] <target_path> [small|medium|large|auto]`

---

## 许可与使用（商业授权）

- 本 Skill **以商业授权方式**提供；完整交付通常通过**仓库协作成员等明示授权**落实使用许可。
- **未经授权**，不得以任何形式转售、再分发、公开托管本仓库**全部或实质性内容**，或用于制作/销售同类竞争产品。
- 使用本 Skill **产出的 PRD 等业务文档**的权属与使用范围由你与需求方自行约定；
**不要求**在业务文档中写入本仓库的版权声明、洽购或联系方式（详见 `prd-writing/SKILL.md`「交付物边界」）。
- **商业授权洽询**（含永久许可范围、协作权限、仓库更新同步方式等）：具体权利义务以双方确认的约定为准，**本 README 不构成单独合同全文**。

---

**版权声明与洽询**：出处 wushushuochanpin；未经授权不得转售。**微信**：wushushuochanpin（商业授权、永久许可与更新同步）
