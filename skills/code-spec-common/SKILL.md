---
name: code-spec-common
description: >-
  Shared upper layer for requirement directories
  docs/features/{YYYYMM}/{timestamp}-{title}/, status in docs/features/STATUS.md, SemVer,
  and docs/CHANGELOG.md. Read this before code-spec-design or code-github-deploy.
  Does not
  design a requirement or ship a release.
---

# 需求文档约定

本技能是通用层。只定义需求目录、状态、版本、CHANGELOG 和共同约束。不设计方案，不发布。

专用技能开始前先读本文件，只写自己的流程，不重复下文：

- `code-spec-design`：方案设计；用户明确要求后才实现
- `code-github-deploy`：GitHub 托管下的发版或重新部署（Part A：annotated tag 含版本日志并 push；不强制 watch；不写文档）
- `code-github-ci`：GitHub Actions / Part B（PM2 或 Docker；成功后 `ship-docs` 回写 STATUS/CHANGELOG；失败删 tag）
- `code-docker-pack`：Docker 镜像与 Compose 产物约束
- `code-docker-deploy`：Docker Compose 目标机部署 / 回滚 / 保留版本（通用）
- `code-business-log`：业务 / 审计日志（独立文件、原则级、默认保留 ≤ 30 天；不绑语言框架）
- `code-sensitive-data`：敏感数据落库（非明文；加密或单向哈希；密钥不进库 / 源码；不绑语言框架）
- `code-env`：环境变量模板注释（用途、默认值、是否必填；不绑语言框架）
- `code-review`：代码审查；只约束对话中的输出内容与格式（不落盘、不改业务代码）

在含 `docs/` 的产品仓库中使用。下文路径是文档角色，不代表某种开发语言、框架或命令。

## 术语

- **版本** = SemVer（如 `1.2.0`），与需求目录时间戳无关。
- **当前产品版本** = `docs/CHANGELOG.md` 最上一条 `## X.Y.Z`。没有任何 `## X.Y.Z` 区段 = 尚未发版。不以源码里的版本号反推。
- **需求** = `docs/features/{YYYYMM}/{timestamp}-{title}/`。一个目录一个需求。**文件夹名**（末级 `{timestamp}-{title}`）创建后不再改。
- **需求状态**只写在 `docs/features/STATUS.md`，不写进目录名。顺序：

  `方案设计中`（新建默认）→ `方案设计完成` → `已实现` → `待部署` → `已部署`

- **源码版本号**：仓库源码中的版本字段。设计、实现、发版、重新部署都不改。发布版本只出现在发布产物和 CHANGELOG。
- **发版**：圈定状态为 `待部署` 的需求，给出一个新 SemVer；**待发布流水线（含健康检查）成功之后**，再写 CHANGELOG，并把这些行改为 `已部署`。成功前不改 STATUS / CHANGELOG。
- **重新部署**：用当前顶版再发布上线。不升版，不改需求状态，不改已有变更条目；流水线成功后可更新 `LAST_SHIPPED` 并追加 `redeploy` 行。
- **GitHub 路径**：Part A 只负责 annotated `v{SemVer}`（消息体带版本日志与需求目录名）并 push；**文档回写与失败删 tag 由 Part B CI 完成**，Agent 不因「要写 CHANGELOG」而监视 CI。细则见 `code-github-deploy` / `code-github-ci`。

谁推进哪一步状态、如何触发流水线，由专用技能决定（GitHub 见 `code-github-deploy` + `code-github-ci`）。

## 需求目录

目录路径 = `docs/features/{YYYYMM}/{timestamp}-{title}/`。文件夹名 = `{timestamp}-{title}`，是需求的唯一标识：STATUS「目录」列、发版 annotation 的目录名、旧需求互相引用都用它，不带月份桶。

- `YYYYMM` = 创建时的年月，取 `timestamp` 前 6 位。同月需求放同一月桶。
- `timestamp` = 创建时的本地时间 `YYYYMMDDHHmmss`（14 位）。
- `title` = 短标题。中文或英文，词与词只用 `-` 连接。不含空格、状态、`/` 和标点。
- 例：`docs/features/202601/20260101140530-关键词匹配应用清单/`。
- 先对照已有目录和 `STATUS.md`。重名，或短标题拿不准时，先问用户。不另起时间戳，不改已有目录名。
- 引用旧需求时用它实际的文件夹名。
- 仓库若仍存平铺的旧需求目录，按同一规则迁入对应 `{YYYYMM}` 月桶：只移动位置，不重命名文件夹、不改目录内容。

## 状态文件

`docs/features/STATUS.md` 是需求状态的唯一登记处。不存在则创建。

```markdown
# 需求状态

目录名创建后不变。状态只改本表对应行。

| 目录 | 状态 |
| --- | --- |
| 20260101140530-关键词匹配应用清单 | 方案设计中 |
```

- `目录` 列等于文件夹名（`{timestamp}-{title}`），不含月份桶、不带 `docs/features/`。
- 新需求插在表头下第一行（新的在上）。
- 一行一个需求。状态只允许术语里的五个。
- 不删行，不改其他需求的状态，不把状态写进目录名，不另建第二份清单。

## 文档位置

| 文件 | 作用 |
| --- | --- |
| `docs/features/{YYYYMM}/{timestamp}-{title}/` | 一个需求的方案。状态不在目录名里 |
| `docs/features/STATUS.md` | 状态的唯一登记处 |
| `docs/CHANGELOG.md` | 仅发版、重新部署且**流水线成功后**写（GitHub 上由 CI `ship-docs` 写，非 Part A） |
| `docs/DB.md` | 数据模型全量。有结构或字段变化才改 |
| `docs/architecture/` | 技术架构真源（独立目录，按技术模块分文件；范围见「技术架构」节）。有变化才改对应模块文件 |
| `docs/PLANNED-FEATURES.md` | 明确留到以后的能力。一条一个能力 |
| `docs/cases/` | 用例文档。只在实现时按模块增量更新 |

专用技能决定自己这一步改其中哪些。

## 技术架构（docs/architecture/）

技术架构是**跨需求的技术真源**：只记录**当前生效的技术结论**。产品内容归 SPEC / BRD / PLANNED-FEATURES 等，不进本目录。

### 目录与模块

- 使用独立目录 `docs/architecture/`，**按技术模块分文件**：`docs/architecture/{module}.md`。
- `{module}` = 技术模块短名（如运行时、部署、网络、存储、某服务边界）；命名跟随仓库已有文件；没有约定先问。不按产品功能或需求标题拆文件。
- 一模块一文件；只改本需求触及的模块文件。无对应文件且确有新的技术模块边界时再新增，不堆成单文件大杂烩。
- 仓库若仍有旧的 `docs/ARCHITECTURE.md`：迁入本目录并按模块拆分后删除该单文件，不双轨并行。

### 只写技术、只留结论

**应写（技术结论，有则写、无则不硬凑）：**

| 技术主题（可对应模块文件） | 记什么 |
| --- | --- |
| 技术栈与运行时 | 语言、框架、运行时/引擎及版本约束（非产品发布版本、非源码版本号） |
| 运行环境 | OS、CPU/架构、容器或进程运行时、资源与系统依赖 |
| 部署与发版通道 | 部署形态、构建与部署位置、发版通道、镜像/产物来源（技术路径，非发版说明文案） |
| 网络与边界 | 端口、主机别名、入站/出站、暴露面、健康检查入口 |
| 路由与入口 | URL/API 前缀、管理面/公开面/静态资源等**技术入口**划分 |
| 前端工程形态 | 构建与托管方式及与后端的技术衔接 |
| 数据存储 | 引擎与关键存储、持久化拓扑；字段级模型在 `docs/DB.md`，不在此重复 |
| 技术模块边界 | 服务/代码模块的技术边界、依赖方向、共享与适配落位（原则见 `code-architecture`） |
| 外部集成 | 第三方系统/SDK 的接入方式与技术边界（架构级，不逐接口） |
| 横切技术约束 | 鉴权、日志、敏感数据保护、错误处理等统一技术做法与非功能指标 |

**不应写：**

- **产品内容**：能力清单、用户场景、业务规则、交互文案、产品路线图、成功标准等（归 SPEC / BRD / PLANNED-FEATURES）
- **过程记录**：讨论过程、备选对比留痕、会议纪要、「曾经…后来…」演进叙事、按需求追加的变更流水
- 逐需求实现细节（归该需求 TECH）、全量字段（归 `docs/DB.md`）、接口逐条契约、用例（归 `docs/cases/`）、产品发布版本与源码版本号（归 CHANGELOG / 源码）

### 与需求的同步

- 某需求改变技术架构时：在 TECH 写本需求技术增量，并**改写** `docs/architecture/` 中受影响模块文件里的过时结论，使目录始终反映**当前最终态**。
- 同步方式是更新结论原文，不是在文末追加过程或历史。没有架构级技术变化则不改本目录。

## CHANGELOG

```markdown
# Changelog

LAST_SHIPPED: YYYYMMDDHHmmss

## X.Y.Z (YYYY-MM-DD)

- feat: …
- fix: …
```

- 新版本在上。`## X.Y.Z (YYYY-MM-DD)` 的日期是该版本首次发版日。
- 条目前缀用需求正文里的变更类型（`feat` / `fix` / `docs` / `chore`）。一条说清对外变化。纯文本，不写仓库路径或文件链接。
- `LAST_SHIPPED` 是最近一次记录的上线时刻（`YYYYMMDDHHmmss`）。
- 同版本多次上线：标题日期保持首次发版日。只在该区段下追加 `- redeploy: YYYYMMDDHHmmss`，不新开版本号。
- 设计与实现阶段不写、不改本文件（含 `LAST_SHIPPED`）。

## 共同约束

- 文档必须简洁：在表述清楚、无歧义的前提下尽量精炼，可推导、重复、已废弃的内容一律不写；宁可少写，不写不必要的话。防止文档随需求增长而膨胀。
- 业务、数据、接口、流程以读到的代码或已有文档为依据。读不到、对不上、有多种解释：先问，禁止补故事。
- 功能实现优先评估仓库已有能力与成熟库，对照本需求后让用户选择；细则见 `code-architecture` 与 `code-spec-design`。
- 不改旧需求目录里的方案文档（SPEC / TECH / BRD 等），不重命名任何需求目录。
- 不改源码中的版本号。
- 不自动提交。
- 不规定开发语言、框架、运行命令或工程目录。跟随仓库已有约定；没有约定先问，不另造一套。
