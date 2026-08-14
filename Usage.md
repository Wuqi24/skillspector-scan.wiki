# 使用指南

## 安装

```powershell
git clone https://github.com/Wuqi24/skillspector-scan.git "$HOME\.codex\skills\skillspector-scan"
```

依赖：PowerShell 5.1+（建议 7）。Python 可选：用于 AST/污点分析，缺失时自动降级为正则并在报告标注；可用 `-Python <路径>` 指定，`-NoAst` 关闭。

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
```

退出码：`0` 正常（无 >50 分目标）；`1` 存在 >50 分目标；`2` 出错。

## 报告解读

**普通模式概览**：目标与 Scope（Target Type / Skill / Path）→ 结论（score/severity/recommendation）→ 通俗解读 → 重点类别 → 关键发现 → 需人工确认清单。

**简报模式**：行为概要 → 最坏情况 TOP 3 → 详细发现（每条带「事实 + 推断」+ 主动/被动、未实际调用等上下文标记）→ 参考发现（文档/注释语境，不计入风险）→ 依赖与文件发现 → 已审状态。

风险标签（严重/可疑/提示）是**自动推断**，不替代人工裁决。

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
