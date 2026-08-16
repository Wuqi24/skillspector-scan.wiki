[English](FAQ.md) | [简体中文](FAQ.zh-CN.md)

# ❓ FAQ（常见问题）

## 扫描会运行目标技能吗？

不会。扫描器是静态只读审查：不安装、不执行目标 skill 的任何脚本，不写目标目录（已审记录写入技能根 `.verified/` 需显式 `-MarkVerified`）。扫描结论只依据文件内容与规则，不依赖运行结果。

## 会泄露我的 API key 吗？

不会。本地扫描全程离线，不联网（唯一可选联网项是 `-CheckCVE` 查询 OSV.dev，失败自动离线降级），扫描结果不会上传。云端 CI 模式也只把报告作为 Actions artifact 存到你自己仓库的运行记录里，不会外传。

## 扫描结果说 score 很高，是不是一定危险？

score 是风险排序建议，不是裁决。`score=100 / CRITICAL` 表示检出多项高风险特征（如读取环境变量、远程脚本、危险调用），需要人工确认证据后再决定是否安装。确认前建议在隔离环境复扫（Docker 容器或云端 GitHub Actions）。

## -PrePublish 提示测试假密钥正常吗？

正常。仓库自带测试用例 `scripts/test.ps1` 里包含打码假密钥（如 `sk-prepubtest...`），发布前门禁会提示它，属预期。人工确认打码值为测试数据后即可放行。

## 没有 Docker / 没有 PowerShell 能用吗？

能。两种免安装方式：

- **Docker**（v1.2.0+）：`docker build -t skillspector-scan -f docker/Dockerfile .` 后 `docker run --rm -v "技能路径:/skills/技能名:ro" skillspector-scan -Path /skills/技能名`
- **云端 CI**（v1.2.1+）：其他 GitHub 仓库引用 `Wuqi24/skillspector-scan/.github/workflows/skill-scan.yml@main`，无本地环境也能扫（调用方需声明 `permissions: contents: read`）

## 误报怎么办？

报告会区分语境：文档/示例里的命中标注"文档语境"不计分；代码/配置语境仍需人工判断。已复核的误报可用 `-InitBaseline` 写入基线，复扫时 `-Baseline` 自动抑制，`-ShowSuppressed` 查看被抑制项。

## 扫描结果能自动拦截安装吗？

不能，也不应该。扫描器只做只读审查，风险标签是自动推断，是否安装/放行永远由人裁决。安全边界不自动拦截、不自动净化。

## 已审记录什么时候失效？

内容变化即失效：任何文件 SHA-256 变化、规则/配置/包表哈希变化，都会使上次 `-MarkVerified` 结论自动提示失效，需要重新扫描审核。

## 支持扫描 zip 吗？

支持。`-Path` 可直接指向 `.zip`，内置成员数与解压总量上限，防止 zip 炸弹。

## 和 NVIDIA SkillSpector 是什么关系？

独立实现。本项目设计思路受 NVIDIA SkillSpector 启发（致谢已写明），但不包含其代码，实现语言与架构均不同（PowerShell 静态扫描器）。

## 云端 CI 引用时报 actions: write 错误？

引用方 workflow 必须显式声明 `permissions: contents: read`。可复用 workflow 已声明最小权限，调用方不写会在启动前校验失败；完整示例见 [[使用指南|Usage]] 与子仓库 README。

## 扫描结果能作为安全保证吗？

不能。扫描是启发式静态分析，存在误报与漏报；`score` / `severity` / `decision_recommendation` 只是自动推断与策略建议，不构成安全认证或保证。安装决策请独立核验证据后自行负责。

## 使用本工具造成的损失谁负责？

本项目按 MIT 许可提供，无明示或默示担保；因使用本工具或其输出（包括依据报告安装、执行被审查技能）造成的任何直接或间接损失，作者与贡献者不承担责任。完整免责声明见仓库 `SECURITY.md` 与 README「安全边界与免责声明」。

## 详细规则与检查点去哪看？

见 [[规则库说明|Rules]]，或仓库内 `references/checklist.md`（逐类检查点）与 `rules/rules.yaml`（冻结规则注册表）。
