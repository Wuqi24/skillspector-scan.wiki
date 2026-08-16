[English](Rules.md) | [简体中文](Rules.zh-CN.md)

# 📋 规则库说明（Rules）

## 规则注册表

检测规则位于 `rules/rules.yaml`，是**冻结的规则注册表**：人工审核后固定，不支持联网更新、不支持运行时收录（已取消毒库设计）。普通模式与简报模式共用同一规则源，简报通过 `briefProjectionFrom` 把普通命中投影为更具体的简报规则。

规模：

- 36 条唯一检测/关联规则（注册表共 40 个规则条目，其中 YRM 多行恶意特征为 5 条 regex）
- 4 条辅助提示（hints，不计入风险计数）
- 11 条简报展示投影（projections）

修改规则会使 `rules_hash` 变化，旧已审记录自动提示失效，需重新审核。

## 分类总览

逐类检查点完整清单见仓库内 `references/checklist.md`；检测模式示例见 `references/scan-patterns.md`。

### A. 指令与行为类

- 提示注入（P1-P5）：指令覆盖、隐藏指令、指令外传、行为操纵、有害内容
- 反拒答/越狱（AR1-AR3）：拒绝抑制、免责声明抑制、政策清除
- 系统提示泄露（SPL1-SPL3）：输出/侧信道/写盘外传系统提示
- 记忆投毒（MP1-MP3）：持久指令、上下文挤占、修改记忆文件
- 过度自主权（EA1-EA4）：无约束访问、无人确认高影响操作、能力超出声明
- 输出处理（OH1-OH3）：输出未校验进 shell/SQL/HTML、跨信任边界、无上限
- 触发词滥用（TR1-TR3）：宽泛触发、遮蔽内置命令、高频激活诱导
- 外部指令来源（AST05，OWASP Agentic Skills）：远程获取指令、外部内容当指令、URL 不受控

### B. 数据与网络类

- 数据外泄（E1-E5）：外传、环境变量收割、文件枚举、上下文泄露、云存储外传
- 污点外传（TT1-TT5）：源（环境变量/文件/输入）→ 汇（网络/执行/写文件）
- SSRF（SSRF1-SSRF3）：云 metadata（169.254.169.254）、回环/内网、动态目标
- Agent 窥探（AS1-AS3）：读取代理配置目录、mcp.json、其它已安装技能

### C. 代码与供应链类

- 供应链（SC1-SC7）：未锁版本、远程脚本（curl|sh）、混淆后执行、已知漏洞、弃维护依赖、仿冒包、不可信镜像
- 代码级危险调用（DC1-DC9）：exec/eval/compile、动态导入、subprocess/os.system、反射执行等
- 提权/危险操作（PE1-PE3 等）：越权、sudo/root、读取密钥文件、rm -rf、改全局配置、静默绕过审批
- 失控代理/持久化（RA1-RA2）：自修改、cron/schtasks/Startup/systemd 自启
- 工具滥用（TM1-TM4）：参数滥用、组合绕过、不安全默认值、特权容器

### D. 元数据与生态类

- 元数据（MD1-MD4）：frontmatter 合法、name 一致、触发过宽、夹带无关文件；符号链接越界（SYMLINK）
- MCP 最小权限（LP1-LP4）：能力超出声明、通配权限、声明缺失、权限与能力不符
- MCP 工具投毒（TP1-TP4）：元数据藏指令、Unicode 欺骗、参数注入、描述不符
- 已知恶意特征（YR1-YR4）：木马/远控、Webshell、矿机、攻击工具
- 清单变化（RP1-RP3，rug-pull）：核心清单被改、新增清单、移除清单（配合基线）

## 语言行为分析

- Python：AST 精确识别 exec/eval/compile/__import__/getattr/subprocess/os.system（DC1-DC8），轻量污点（环境变量/文件/输入 → 执行或网络汇，TT3/TT5）
- JavaScript：轻量词法识别 eval/new Function（DC2/DC8）、child_process（DC4）、fetch/axios/http（E1），外部输入标记 TT3/TT5
- git 历史：`-GitHistory` 扫描最近提交补丁中的疑似密钥（CRED，自动脱敏）

## 语境与误报抑制

- 脚本按语境标注 code/config/doc/data；doc 语境（.md、围栏示例、扫描器自身）不计分
- **例外**：技能自身 SKILL.md 正文中的指令类命中（P1/AR/SPL/MP/EA/TR/AST05）视为提示注入真实信号，计入评分
- 语境无法判断时保留发现并标"需人工确认"，不直接丢弃
- 已复核发现可写入 `.skillspector-baseline.yaml`（`-InitBaseline`），复扫 `-Baseline` 自动抑制，`-ShowSuppressed` 查看
- 基线同时记录 manifest 哈希，用于清单变化（RP）检测

## 简报与关联规则

- 注释/文档语境命中归"参考发现"，不计入风险计数与 TOP3
- `doc_code`（文档代码示例）是风险发现，但 `execution=documented`、`confidence=low`
- 关联规则只做"共存"判断（如凭证读取 + 回环访问），不推断数据流；correlation finding 的 `source_finding_id` 必须能追溯到原始文件证据

## 评分与裁决

- 严重级与评分规则以 SKILL.md / 报告为准；score 是风险排序建议，不是安全程度的绝对分数
- 每个 Finding 必须携带完整证据（file/line/text/context），无证据不进正式发现（Evidence 硬约束）
- 最终是否安装/放行永远由人裁决；扫描器不自动拦截、不自动净化
