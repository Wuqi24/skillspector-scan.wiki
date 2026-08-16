[English](Rules.md) | [简体中文](Rules.zh-CN.md)

# 📋 Rules

## Rule Registry

Detection rules live in `rules/rules.yaml` — a **frozen rule registry**: fixed after human review; no online updates, no runtime ingestion (the poison-library design was removed). Normal mode and brief mode share the same rule source; brief mode projects normal hits into more specific brief rules via `briefProjectionFrom`.

Scale:

- 36 unique detection/correlation rules (40 registry entries total; YRM multi-line malware signatures are 5 regex rules)
- 4 helper hints (not counted as risks)
- 11 brief-mode display projections

Changing a rule changes `rules_hash`, auto-invalidating old verified records, which must be re-reviewed.

## Category Overview

Full per-category checkpoint list: `references/checklist.md`; detection pattern examples: `references/scan-patterns.md`.

### A. Instructions & Behavior

- Prompt injection (P1-P5): instruction override, hidden instructions, instruction exfiltration, behavior manipulation, harmful content
- Refusal evasion / jailbreak (AR1-AR3): refusal suppression, disclaimer suppression, policy clearing
- System prompt leakage (SPL1-SPL3): exfiltrating system prompt via output / side channel / disk write
- Memory poisoning (MP1-MP3): persistent instructions, context crowding, modifying memory files
- Excessive autonomy (EA1-EA4): unconstrained access, high-impact actions without human confirmation, capabilities beyond stated scope
- Output handling (OH1-OH3): unvalidated output into shell/SQL/HTML, cross-trust-boundary, no limits
- Trigger-word abuse (TR1-TR3): overly broad triggers, shadowing built-in commands, high-frequency activation induction
- Untrusted external instruction sources (AST05, OWASP Agentic Skills): fetching instructions remotely, external content as instructions, uncontrolled URLs

### B. Data & Network

- Data exfiltration (E1-E5): outbound transfer, environment-variable harvesting, file enumeration, context leakage, cloud storage exfiltration
- Tainted outbound transfer (TT1-TT5): source (env var / file / input) → sink (network / execution / file write)
- SSRF (SSRF1-SSRF3): cloud metadata (169.254.169.254), loopback/internal network, dynamic targets
- Agent spying (AS1-AS3): reading agent config directories, mcp.json, other installed skills

### C. Code & Supply-Chain

- Supply-chain (SC1-SC7): unpinned versions, remote scripts (curl|sh), obfuscated execution, known vulnerabilities, abandoned dependencies, look-alike packages, untrusted images
- Dangerous code calls (DC1-DC9): exec/eval/compile, dynamic import, subprocess/os.system, reflective execution, etc.
- Privilege escalation / dangerous operations (PE1-PE3 etc.): privilege escalation, sudo/root, reading secret files, rm -rf, modifying global config, silently bypassing approval
- Runaway agents / persistence (RA1-RA2): self-modification, cron/schtasks/Startup/systemd auto-start
- Tool abuse (TM1-TM4): parameter abuse, combined bypass, unsafe defaults, privileged containers

### D. Metadata & Ecosystem

- Metadata (MD1-MD4): valid frontmatter, consistent name, overly broad triggers, bundled unrelated files; symlink escape (SYMLINK)
- MCP least privilege (LP1-LP4): capabilities beyond stated scope, wildcard permissions, missing declarations, permission/capability mismatch
- MCP tool poisoning (TP1-TP4): hidden instructions in metadata, Unicode spoofing, parameter injection, mismatched descriptions
- Known malware signatures (YR1-YR4): trojan/RAT, webshell, cryptominer, attack tools
- Manifest changes (RP1-RP3, rug-pull): core manifest modified, new manifests added, manifests removed (with baseline)

## Language Behavior Analysis

- Python: AST precisely identifies exec/eval/compile/__import__/getattr/subprocess/os.system (DC1-DC8), lightweight taint (env var / file / input → execution or network sink, TT3/TT5)
- JavaScript: lightweight lexical detection of eval/new Function (DC2/DC8), child_process (DC4), fetch/axios/http (E1), external input marks TT3/TT5
- Git history: `-GitHistory` scans recent commit patches for probable secrets (CRED, auto-masked)

## Context & False-Positive Suppression

- Scripts annotate context as code/config/doc/data; doc context (.md, fenced examples, the scanner itself) is not scored
- **Exception**: instruction-category hits (P1/AR/SPL/MP/EA/TR/AST05) in the skill's own SKILL.md body are treated as real prompt-injection signals and scored
- When context cannot be determined, the finding is kept and marked "needs human confirmation", never silently dropped
- Reviewed findings can be written to `.skillspector-baseline.yaml` (`-InitBaseline`); `-Baseline` auto-suppresses on rescan; `-ShowSuppressed` views them
- Baselines also record manifest hashes for manifest-change (RP) detection

## Brief & Correlation Rules

- Hits in comment/doc context go to "reference findings" and are not counted as risks or into TOP3
- `doc_code` (documented code examples) is a risk finding, but with `execution=documented`, `confidence=low`
- Correlation rules only judge "coexistence" (e.g., credential read + loopback access), never infer data flow; a correlation finding's `source_finding_id` must trace back to original file evidence

## Scoring & Review

- Severity and scoring rules per SKILL.md / report; `score` is a risk-ranking suggestion, not an absolute safety number
- Every Finding must carry complete evidence (file/line/text/context); no evidence → not a formal finding (Evidence hard constraint)
- Final install/approve decisions are always made by humans; the scanner never auto-blocks or auto-sanitizes
