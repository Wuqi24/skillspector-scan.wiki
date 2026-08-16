[[English|Home.en]] | [[简体中文|Home]]

# 🛡️ skillspector-scan Wiki

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Release](https://img.shields.io/github/v/release/Wuqi24/skillspector-scan)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-5391FE)

> Offline, evidence-driven, auditable static security scanner for AI agent skills: detects 16+ risk categories — prompt injection, data exfiltration, supply-chain, dangerous code calls, and more — producing easy-to-read security reports.

The minimal audit unit is a **single skill**: 1 skill → 1 Target → 1 Scan Result → 1 review decision. It never installs or executes any script from the target skill; risk labels are automatic inference, not a substitute for human review.

## 🚀 Quick Start

```powershell
# Install (repo name = skill name; clone directly into the skills directory)
git clone https://github.com/Wuqi24/skillspector-scan.git "$HOME\.codex\skills\skillspector-scan"

# Scan all installed skills
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1" -AllInstalled

# Scan a single skill (brief mode)
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1" -Path <skill-directory> -Brief

# Pre-publish gate (run before pushing to GitHub)
powershell -NoProfile -ExecutionPolicy Bypass -File "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1" -Path <release-source-directory> -PrePublish
```

## 🧭 Navigation

- 📘 [[Usage.en]]: full usage docs (path semantics, CLI parameters, report interpretation, brief mode, verified records)
- 📝 [[Changelog.en]]: v1.0.0 → v1.2.2 additions / optimizations / fixes / removals
- ❓ [[常见问题]]: common questions (privacy, false positives, no-install options, security boundaries)
- 📋 [[Rules.en]]: rule registry structure & category overview
- 💬 Inside Codex conversations you don't need to remember parameters: just describe what you need (e.g., "pre-publish check", "scan all skills"); the model picks the mode automatically

## 🔒 Security & Responsibility

- This tool is **heuristic static review**: `score` / `severity` / `decision_recommendation` are automatic inference and policy suggestions — **not a security guarantee**
- Before installing, approving, or executing any skill, independently verify the report evidence; you bear the consequences of your decision
- Full statement: repo [SECURITY.md](https://github.com/Wuqi24/skillspector-scan/blob/main/SECURITY.md) and the README "Security Boundaries & Disclaimer" section

## 🔗 Related Repositories

- 🏠 Mother repo (skill index): https://github.com/Wuqi24/codex-skills
