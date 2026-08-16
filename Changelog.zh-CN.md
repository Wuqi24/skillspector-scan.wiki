[[English|Changelog]] | [[简体中文|Changelog.zh-CN]]

# 📝 更新历程（Changelog）

## v1.2.2（2026-08-16）

**新增**

- Exception Asset 完整性校验：`test/fixtures/MANIFEST.json` 建立独立 trusted hash 域（`$ExceptionAssetHashes`，与 SelfHashes 分离）；存在必须匹配官方哈希，篡改即禁用豁免并恢复完整扫描（T73）
- 审计完整性：`target.inventory[]`（真实扫描边界）+ `target.completeness{}`（7 维覆盖质量，独立于 score）+ `target.content_hash`（内容审计身份）+ `inspection[].error`（独立原因字段）（T74-T77）
- Verification 结果指纹：`finding_fingerprint` / `evidence_fingerprint`（正式风险 Finding 与其引用 Evidence 的 ID 聚合哈希）；新状态 `stale_result` / `unbound`，旧记录不冒充 valid（T78-T80）
- Decision Policy 层：`data/policy.yaml`（severity→ALLOW/REVIEW/BLOCK 建议）、`policy_hash` 进 audit/ledger/verified/baseline、baseline 版本绑定（不匹配禁用 suppression+warning）、`-Reviewer` 审计字段（T81-T84）
- Decision 展示收敛：CLI/Brief「决策建议」行（只读投影）、`decision_reason[]`（severity + policy_rule 同源）、多 target policy aggregation（BLOCK > REVIEW > ALLOW）（T85-T87）

**修复**

- 夹具移出 release tree 后的自扫豁免信任边界：此前修改 MANIFEST 可登记恶意文件并静默扩大豁免（score=0 绕过），现已封堵；修改 Exception Asset 不会静默扩大扫描豁免
- verified 目录跨平台：USERPROFILE 为空时回退 HOME（Linux/macOS 容器可用）

**删除**

- fixtures（`test/fixtures/`、`docker/fixtures/`）移出 release tree，保留在独立 `fixtures` 分支，仅用于开发与 CI 回归恢复；安装后的技能包不再含夹具 SKILL.md（缓解技能枚举卡顿）

## v1.2.1（2026-08-16）

**新增**

- 云端 CI workflow 跨仓库引用完整可用：workflow_call 输入定义、目标/扫描器双 checkout、默认扫描路径、布尔输入类型修正
- README 新增云端 CI 使用章节，含完整可复制的调用示例

**优化**

- 扫描器 checkout 移出目标仓库工作区，避免自扫范围污染
- 移除 artifact 上传等写权限，配合仓库默认只读 token 即可运行
- 用真实公开 skill 仓库（provencher/codex-skills）模拟验证：跨仓库引用开箱即用，云端完整扫描通过

**修复**

- 跨仓库引用启动失败：显式最小权限 `permissions: contents: read`，消除 `actions: write` 校验错误；README / Wiki 示例同步
- 发布门禁自扫误报 CRITICAL：workflow / README 变更后未刷新自扫哈希白名单，发布流程补充 `-RebakeSelfHashes`
- Docker 恶意夹具校验假失败：`docker run` 检出 CRITICAL 返回 1 导致步骤提前退出，改为由 Python 按报告内容判定

## v1.2.0（2026-08-15）

**新增**

- Docker 容器化扫描：`docker/Dockerfile` + 使用文档 + evil-test 验证夹具，`docker run` 免安装扫描
- 云端 CI workflow：`.github/workflows/skill-scan.yml`，可被其他仓库引用（workflow_call），无本地环境也能扫
- Evidence 层：JSON 新增 `evidence[]`、`evidence_refs`、`target_id`；硬约束：无证据不进正式 Finding
- Provenance 全链路：`engine / extractor / rule_id / source_type / parent_evidence_ids`，Finding 新增 `analyzer`
- Inspection Ledger：`audit.inspection_run_id` + `inspection[]`（engine 生命周期 + 冻结 reason_code），旁路不改变评分
- 规则成对夹具：9 个 rule-pair（positive/negative）+ SSRF 地址分类 semantic 矩阵 + MANIFEST 控制
- 高风险隔离建议：score ≥ 51 报告自动提示“建议 Docker / 云端 CI 隔离复扫”
- 外部扫描器显式配置：`SKILLSPECTOR_AGUARA` / `SKILLSPECTOR_SKILL_SCANNER` 环境变量

**优化**

- 自扫豁免扩展：test/fixtures 由 MANIFEST 控制，reason-codes 契约纳入核心文件集
- 测试体系：52 → 72 项（架构不变量 T53-T60、Evidence T61-T64、Provenance T65-T67、Ledger T68-T72）
- 文档：产品定位语、skill-vetter 致谢、Ledger 说明

**修复**

- 跨平台：USERPROFILE 空值保护 + pwsh 回退（Linux / 容器可用）

## v1.1.1（2026-08-14）

**新增**

- `-PrePublish` 发布前门禁：黑名单文件（.env/密钥文件）+ 内容疑似密钥 + git 历史疑似密钥；只提醒不拦截（exit 0=通过 / 1=有风险 / 2=参数错误）
- Codex 对话速查表：用户无需记参数，直接说需求（“发布前检查”“扫描全部技能”）即可

**优化**

- README / SKILL.md 文档同步；NVIDIA SkillSpector 致谢

## v1.1.0（2026-08-13，迁移至独立仓库 skillspector-scan）

**新增**

- 发布布局重构：母仓库索引 + 每技能独立子仓库
- Skill 最小审核单位：`-Path` 自动识别技能根（SKILL.md）并拆分目标，Scope 输出
- 外部扫描器适配：自动探测 `aguara` / `skill-scanner`，命中归一为 `EXT_AGUARA` / `EXT_SKILLSCANNER`；缺失 SKIP 不报错，`-NoExt` 关闭
- JSON 报告 `engines` 检查器状态（on/skipped/disabled/degraded）
- `-CheckDeps` 检查器可用性输出
- 显式裁决协议：只读审查，是否安装/放行永远由用户决定

**优化**

- 自扫豁免三层加固：内容指纹（目录名 + frontmatter + 哨兵）+ 文件集白名单 + 核心文件哈希白名单
- 描述表合一（engineMap 单表）、`-RegistryStats` 注册表统计
- BOM 保留（Windows PowerShell 5.1 中文兼容）、测试 CODEX_HOME 确定性

**修复**

- TT3 下标污点（`os.environ["X"]` 流入执行入口）

**删除**：毒库设计残留（规则注册表冻结单源）

## v1.0.0（2026-08-12，首次公开发布）

**新增**

- 技能骨架 + 16+ 类静态安全审查：提示注入、反拒答/越狱、系统提示泄露、记忆投毒、过度自主权、触发词滥用、外部指令来源（OWASP AST05）、数据外泄、污点外传、SSRF、供应链、危险代码调用、提权、持久化、工具滥用等
- 简报模式（`-Brief`）：事实 + 推断两段式、行为概要、TOP3、注释词法识别、关联规则
- 规则注册表（冻结，非毒库）：唯一规则源，不支持联网更新
- 已审记录（`-MarkVerified`）：文件 SHA-256 清单 + 结论 + 日期，内容变化自动失效
- 离线依赖分析、Python AST / JS 行为分析、base64 解码复查、符号链接越界检测、git 历史密钥、编码探测
- OWASP Agentic Skills 分类映射

