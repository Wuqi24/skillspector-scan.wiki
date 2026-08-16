[English](Home.md) | [简体中文](Home.zh-CN.md)

# 🛡️ skillspector-scan Wiki

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Release](https://img.shields.io/github/v/release/Wuqi24/skillspector-scan)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE)

> 离线、证据驱动、可审计的 AI Agent Skill 静态安全审查器：识别提示注入、数据外泄、供应链、危险代码调用等 16+ 类风险，输出通俗安全报告。

最小审核单位是**单个 skill**：一个 skill → 一个 Target → 一个 Scan Result → 一个审核决策。不安装、不运行目标技能的任何脚本；风险标签为自动推断，不替代人工裁决。

## 🚀 快速开始

```powershell
# 安装（仓库名 = 技能名，直接克隆到技能目录）
git clone https://github.com/Wuqi24/skillspector-scan.git "$HOME\.codex\skills\skillspector-scan"

# 扫描所有已安装技能
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1" -AllInstalled

# 扫描单个技能（简报模式）
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1" -Path <技能目录> -Brief

# 发布前门禁检查（上传 GitHub 前跑一遍）
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1" -Path <发布源目录> -PrePublish
```

## 🧭 页面导航

- 📘 [[使用指南|Usage]]：完整使用文档（入口语义、CLI 参数、输出解读、简报模式、已审记录）
- 📝 [[更新历程|Changelog]]：v1.0.0 → v1.2.2 各版本新增 / 优化 / 修复 / 删除
- ❓ [[FAQ]]：常见问题（隐私、误报、免安装方式、安全边界）
- 📋 [[规则库说明|Rules]]：规则注册表结构与分类总览
- 💬 在 Codex 对话内无需记参数：直接说需求（如“发布前检查”“扫描全部技能”），模型自动选择模式

## 🔒 安全与责任

- 本工具是**启发式静态审查**：`score` / `severity` / `decision_recommendation` 均为自动推断与策略建议，**不构成安全保证**
- 安装、放行或执行任何技能前，请独立核验报告证据；决策后果由使用者自行承担
- 完整声明见仓库 [SECURITY.md](https://github.com/Wuqi24/skillspector-scan/blob/main/SECURITY.md) 与 README「安全边界与免责声明」

## 🔗 相关仓库

- 🏠 母仓库（技能索引）：https://github.com/Wuqi24/codex-skills
