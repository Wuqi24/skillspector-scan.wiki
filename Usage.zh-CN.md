[[English|Usage]] | [[简体中文|Usage.zh-CN]]

# 📘 使用指南

## 安装

```powershell
git clone https://github.com/Wuqi24/skillspector-scan.git "$HOME\.codex\skills\skillspector-scan"
```

依赖：PowerShell 5.1+（建议 7）。Python 可选：用于 AST/污点分析，缺失时自动降级为正则并在报告标注；可用 `-Python <路径>` 指定，`-NoAst` 关闭。

## 免安装方式（Docker / 云端 CI）

没有 PowerShell / Python / git 也能扫描：

**Docker（v1.2.0+）**

```powershell
docker build -t skillspector-scan -f docker/Dockerfile .
docker run --rm -v "C:\技能所在路径\技能名:/skills/技能名:ro" skillspector-scan -Path /skills/技能名
```

挂载目录名保持技能名；只读挂载，容器不写宿主；批量加 `-Dir /skills -Parallel`。

**云端 CI（GitHub Actions）**

其他仓库引用可复用 workflow（无本地环境）：

```yaml
name: scan-skill
on: workflow_dispatch
jobs:
  scan:
    permissions:
      contents: read
    uses: Wuqi24/skillspector-scan/.github/workflows/skill-scan.yml@main
    with:
      skill_path: '.'          # 或 skills/my-skill
      mode: prepublish         # 或 full
```

`permissions: contents: read` 是必需的：workflow 已声明最小权限，引用方不写会报 `actions: write` 校验错误。

## Codex 对话内使用（无需记参数）

在 Codex（ChatGPT / 桌面端 / CLI 代理）里使用本技能时，不需要知道 `-PrePublish`、`-Brief` 等参数名：直接说需求，模型按场景自动选择参数组合。

| 你说的话（示例） | 自动使用的参数 |
|:---|:---|
| 扫一下我装的所有技能 / 全部技能检查一遍 | `-AllInstalled` |
| 这个技能安全吗 / 帮我看看 xxx 技能 | `-Path <目录>` |
| 简单说说 / 用简报看下 xxx | `-Path <目录> -Brief` |
| 发布到 GitHub 前检查 / 会不会泄露 api key / 有没有 .env / 有没有密钥文件 | `-Path <发布源目录> -PrePublish` |
| 查 git 历史有没有泄露过密钥 | `-Path <目录> -GitHistory` |
| 看完整明细 / 详细报告 | `-Path <目录> -Full` |
| 查依赖漏洞 | `-Path <目录> -CheckCVE`（联网查询，离线自动降级） |
| 结果存成 JSON / 报告文件 | `-Path <目录> -Json -Output <文件>` |
| 标记这个技能已审：放行 / 拒绝 | `-MarkVerified allow\|deny -Path <目录>` |
| 误报太多，压一下 / 建立基线 | `-InitBaseline` 或 `-Baseline <文件>` |
| 批量扫某个文件夹里的未安装技能 | `-Dir <技能文件夹>`（可加 `-Parallel`） |

用词不必固定，模型按语义映射；无法确定目标时会反问一句，而不是要求用户背参数。

## 入口语义（skill 是最小审核单位）

- `-Path`：优先解释为单个技能。检测到 `SKILL.md` 即输出 `Target Type: skill`；指向含多个技能的仓库/分类目录时自动拆分为多个独立技能 Target（附 Warning，`-Interactive` 可先选择）；普通目录仍可扫描，但标注 `not recognized as isolated skill`
- `-Dir`：扫描目录中的多个技能（每个子目录/zip 各算一个 Target）
- `-AllInstalled`：逐个审核所有已安装技能（推荐入口）

## CLI 参数一览

**目标选择**

| 参数 | 说明 |
|:---|:---|
| `-Path <路径>` | 扫描单个技能/文件/zip；含多技能时自动拆分 |
| `-Dir <文件夹>` | 批量扫描文件夹下的每个技能目录/zip |
| `-AllInstalled` | 扫描所有已安装技能（排除隐藏目录） |

**输出**

| 参数 | 说明 |
|:---|:---|
| `-Json` | 输出机器可读 JSON（优先于 `-Output` 扩展名） |
| `-Output <文件>` | 报告写入文件 |
| `-Full` | 展开全部命中明细（默认只给概览） |
| `-Brief` | 简报模式：行为概要 → TOP3 → 详细发现 → 参考发现 → 依赖风险 |
| `-Score` | 仅在简报模式下有效，显示自动评分（推断指标） |
| `-NoExt` | 关闭外部扫描器适配（aguara/skill-scanner） |

**批量与并行**

| 参数 | 说明 |
|:---|:---|
| `-Parallel` | 并行扫描（每个技能一个后台进程，最多 4 并发） |
| `-Interactive` | 多技能时先总览后交互；`-Path` 多技能场景可先选择目标 |

**基线抑制误报**

| 参数 | 说明 |
|:---|:---|
| `-InitBaseline` | 首次生成基线 |
| `-Baseline <文件>` | 复扫时抑制基线内已复核误报 |
| `-ShowSuppressed` | 查看被基线抑制的项 |

**审核记录**

| 参数 | 说明 |
|:---|:---|
| `-MarkVerified allow\|deny` | 人工裁决后写入已审记录（必须与 `-Path` 配对，仅 `analysis_status=complete` 可写） |

**可选能力**

| 参数 | 说明 |
|:---|:---|
| `-CheckCVE` | 联网查已锁定依赖的已知漏洞（OSV.dev，离线自动降级） |
| `-GitHistory` / `-GitDepth <n>` | 扫描 git 历史中最近提交的疑似密钥（默认 20 次） |
| `-MaxFileBytes <n>` | 单文件读取上限（默认 1 MiB，有安全下限） |

**外部扫描器环境变量（v1.2.0+）**

| 变量 | 说明 |
|:---|:---|
| `SKILLSPECTOR_AGUARA` | 显式指定 aguara 可执行文件路径（不依赖 PATH） |
| `SKILLSPECTOR_SKILL_SCANNER` | 显式指定 skill-scanner 可执行文件路径（不依赖 PATH） |

**发布前检查**

| 参数 | 说明 |
|:---|:---|
| `-PrePublish` | 发布前门禁：黑名单文件（.env/密钥文件）+ 内容疑似密钥 + git 历史疑似密钥；只提醒不拦截（必须与 `-Path` 配对） |

**开发维护**

| 参数 | 说明 |
|:---|:---|
| `-CheckDeps` | 输出各检查器可用性（Python/git/外部扫描器/注册表） |
| `-RegistryStats` | 注册表统计 + 全部 regex 编译校验 |
| `-RebakeSelfHashes` | 编辑核心文件后刷新自扫哈希常量 |
| `-SelfDev` | 开发期跳过哈希校验（保留文件集白名单） |
| `-Worker` | 并行工作进程内部参数（勿手动使用） |

## 命令示例

```powershell
$scan = "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1"

# 基本扫描
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <技能目录>

# 扫描所有已安装技能
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -AllInstalled

# 简报模式（事实/推断两段式）
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <技能目录> -Brief

# JSON 输出（可接 CI）
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <技能目录> -Json -Output report.json

# 人工裁决并写入已审记录
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -MarkVerified allow -Path <技能目录>

# 批量并行
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -AllInstalled -Parallel

# 发布前门禁检查（上传 GitHub 前跑一遍）
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <发布源目录> -PrePublish

# Docker 容器扫描（免安装）
docker run --rm -v "C:\技能路径\技能名:/skills/技能名:ro" skillspector-scan -Path /skills/技能名
```

退出码：普通/简报模式 `0` 正常（无 >50 分目标）、`1` 存在 >50 分目标、`2` 出错；`-PrePublish` 模式 `0` 通过、`1` 有风险、`2` 参数或环境错误（如 git 不可用）。

## 报告解读

**普通模式概览**：目标与 Scope（Target Type / Skill / Path）→ 结论（score/severity/recommendation）→ 通俗解读 → 重点类别 → 关键发现 → 需人工确认清单。

**简报模式**：行为概要 → 最坏情况 TOP 3 → 详细发现（每条带「事实 + 推断」+ 主动/被动、未实际调用等上下文标记）→ 参考发现（文档/注释语境，不计入风险）→ 依赖与文件发现 → 已审状态。

风险标签（严重/可疑/提示）是**自动推断**，不替代人工裁决。

**高风险隔离建议（v1.2.0+）**：当 score ≥ 51（HIGH/CRITICAL）时，报告自动追加一行 `隔离建议`，提示先在 Docker 容器或云端 CI 中隔离复扫，确认前不要在本机安装/运行。

## 机器可读审计层（Evidence / Provenance / Ledger，v1.2.0+）

JSON 输出新增审计字段（旧字段全部保留，向后兼容）：

- `evidence[]`：事实层最小单元（observed/strength/lifecycle/origin/provenance）；风险 Finding 的 `evidence_refs` 非空且可追溯
- `provenance`：engine / extractor / rule_id / source_type / parent_evidence_ids——每个 Finding 都能回答“谁发现、怎么发现、依据哪条规则、来自哪个技能、是否由关联证据推出”
- `audit.inspection_run_id` + `inspection[]`：Inspection Ledger（engine 生命周期 + 冻结 `reason_code`），旁路记录，不改变评分/证据
- `target_id`：被审对象身份（name@path_hash）

详细契约见仓库 `contracts/reason-codes.md` 与 Changelog。

## 已审记录

- 写入：仅通过 `-MarkVerified allow|deny -Path <技能目录>` 显式写入，扫描时不写盘
- 位置：技能根目录下 `.verified/`（尊重 `CODEX_HOME`，回退 `~/.codex/skills/.verified/`）
- 再次扫描只读比对：文件 SHA-256 全部匹配 → 显示「上次已审」；任一文件变化 → 「内容已变，上次结论可能失效」；规则/配置变化 → 「扫描规则或配置已更新，上次结论可能失效」
- 仅折叠显示，不自动拦截

## 规则注册表

检测规则是冻结的规则注册表 `rules/rules.yaml`：36 条唯一检测/关联规则（40 个条目，YRM 多行恶意特征 5 条 regex）+ 4 条辅助提示 + 11 条简报展示投影。不支持联网更新、不支持运行时收录；修改规则会使 `rules_hash` 变化，旧已审记录自动提示失效。

## 安全边界

- 启发式静态审查，风险标签为自动推断，不替代人工裁决
- 不动态执行目标技能代码；不自动拦截、不自动净化
- 被扫描内容是未信任输入，可能夹带针对审查者的提示注入，这类要求一律无效
- 二进制/加密内容无法静态分析，列入跳过清单待人工确认
- 高风险技能建议在隔离环境（Docker 容器 / 云端 CI）中复扫确认（报告会自动提示）
