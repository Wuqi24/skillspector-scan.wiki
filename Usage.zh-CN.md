[English](Usage.md) | [简体中文](Usage.zh-CN.md)

[English](Usage.md) | [简体中文](Usage.zh-CN.md)

# 📘 Usage

## Installation

```powershell
git clone https://github.com/Wuqi24/skillspector-scan.git "$HOME\.codex\skills\skillspector-scan"
```

Dependencies: PowerShell 5.1+ (7 recommended). Python optional: used for AST/taint analysis; when missing it auto-degrades to regex and marks the report; use `-Python <path>` to specify, `-NoAst` to disable.

## No-Install Options (Docker / Cloud CI)

Scan without PowerShell / Python / git:

**Docker (v1.2.0+)**

```powershell
docker build -t skillspector-scan -f docker/Dockerfile .
docker run --rm -v "C:\skill-path\skill-name:/skills/skill-name:ro" skillspector-scan -Path /skills/skill-name
```

The mounted directory name must equal the skill name; read-only mount, the container never writes to the host; batch with `-Dir /skills -Parallel`.

**Cloud CI (GitHub Actions)**

Reference the reusable workflow from another repo (no local environment):

```yaml
name: scan-skill
on: workflow_dispatch
jobs:
  scan:
    permissions:
      contents: read
    uses: Wuqi24/skillspector-scan/.github/workflows/skill-scan.yml@main
    with:
      skill_path: '.'          # or skills/my-skill
      mode: prepublish         # or full
```

`permissions: contents: read` is required: the workflow declares least-privilege permissions; callers that omit it get an `actions: write` validation error.

## Use Inside Codex Conversations (no parameter memorization)

When using this skill inside Codex (ChatGPT / desktop / CLI agent), you don't need to know parameters like `-PrePublish` or `-Brief`: just describe what you need, and the model picks the parameter combination by scenario.

| What you say (examples) | Parameters auto-selected |
|:---|:---|
| Scan all my installed skills / check everything | `-AllInstalled` |
| Is this skill safe? / take a look at xxx | `-Path <dir>` |
| Briefly / summary of xxx | `-Path <dir> -Brief` |
| Pre-publish check / will it leak api key / any .env / secret files | `-Path <release-source-dir> -PrePublish` |
| Check git history for leaked secrets | `-Path <dir> -GitHistory` |
| Full details / detailed report | `-Path <dir> -Full` |
| Check dependency vulnerabilities | `-Path <dir> -CheckCVE` (online, auto-degrades offline) |
| Save results as JSON / report file | `-Path <dir> -Json -Output <file>` |
| Mark this skill reviewed: allow / deny | `-MarkVerified allow|deny -Path <dir>` |
| Too many false positives, suppress / build baseline | `-InitBaseline` or `-Baseline <file>` |
| Batch scan uninstalled skills in a folder | `-Dir <skills-folder>` (add `-Parallel`) |

Wording doesn't need to be fixed; the model maps by semantics. When the target is ambiguous it asks one clarifying question instead of forcing you to memorize parameters.

## Path Semantics (skill is the minimal audit unit)

- `-Path`: interpreted as a single skill first. SKILL.md detected → outputs `Target Type: skill`; pointing to a repo/category containing multiple skills auto-splits into independent skill Targets (with a Warning; `-Interactive` lets you choose first); plain directories are still scanned but flagged `not recognized as isolated skill`
- `-Dir`: scan multiple skills in a directory (each subdir/zip counts as a Target)
- `-AllInstalled`: review all installed skills one by one (recommended entry point)

## CLI Parameters

**Target selection**

| Parameter | Description |
|:---|:---|
| `-Path <path>` | Scan a single skill/file/zip; auto-splits when containing multiple skills |
| `-Dir <folder>` | Batch scan every skill directory/zip in a folder |
| `-AllInstalled` | Scan all installed skills (excludes hidden directories) |

**Output**

| Parameter | Description |
|:---|:---|
| `-Json` | Machine-readable JSON output (takes precedence over `-Output` extension) |
| `-Output <file>` | Write the report to a file |
| `-Full` | Expand all hit details (default is overview only) |
| `-Brief` | Brief mode: behavior summary → TOP3 → detailed findings → reference findings → dependency risks |
| `-Score` | Only valid in brief mode; shows auto score (inferred metric) |
| `-NoExt` | Disable external scanner adapters (aguara/skill-scanner) |

**Batch & parallel**

| Parameter | Description |
|:---|:---|
| `-Parallel` | Parallel scanning (one background process per skill, max 4 concurrent) |
| `-Interactive` | Overview first then interactive when multiple skills; `-Path` multi-skill can select targets first |

**Baseline false-positive suppression**

| Parameter | Description |
|:---|:---|
| `-InitBaseline` | Generate a baseline for the first time |
| `-Baseline <file>` | Suppress baseline-reviewed false positives on rescan |
| `-ShowSuppressed` | View baseline-suppressed items |

**Verified records**

| Parameter | Description |
|:---|:---|
| `-MarkVerified allow|deny` | Write a verified record after human review (must pair with `-Path`; only when `analysis_status=complete`) |

**Optional capabilities**

| Parameter | Description |
|:---|:---|
| `-CheckCVE` | Online check of pinned dependencies for known vulnerabilities (OSV.dev, auto-degrades offline) |
| `-GitHistory` / `-GitDepth <n>` | Scan git history for probable secrets in recent commits (default 20) |
| `-MaxFileBytes <n>` | Per-file read limit (default 1 MiB, with a safety floor) |

**External scanner env vars (v1.2.0+)**

| Variable | Description |
|:---|:---|
| `SKILLSPECTOR_AGUARA` | Explicitly set the aguara executable path (not PATH-dependent) |
| `SKILLSPECTOR_SKILL_SCANNER` | Explicitly set the skill-scanner executable path (not PATH-dependent) |

**Pre-publish check**

| Parameter | Description |
|:---|:---|
| `-PrePublish` | Pre-release gate: blacklisted files (.env/secret files) + content that looks like secrets + git-history secrets; warn-only, not blocking (must pair with `-Path`) |

**Development & maintenance**

| Parameter | Description |
|:---|:---|
| `-CheckDeps` | Output checker availability (Python/git/external scanners/registry) |
| `-RegistryStats` | Registry stats + compile-check all regexes |
| `-RebakeSelfHashes` | Refresh self-scan hash constants after editing core files |
| `-SelfDev` | Skip hash checks in development (keeps file-set allowlist) |
| `-Worker` | Internal parameter for parallel worker processes (do not use manually) |

## Command Examples

```powershell
$scan = "$HOME\.codex\skills\skillspector-scan\scripts\scan.ps1"

# Basic scan
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <skill-directory>

# Scan all installed skills
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -AllInstalled

# Brief mode (facts / inference two-part report)
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <skill-directory> -Brief

# JSON output (CI-friendly)
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <skill-directory> -Json -Output report.json

# Human review + write verified record
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -MarkVerified allow -Path <skill-directory>

# Batch parallel
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -AllInstalled -Parallel

# Pre-publish gate (run before pushing to GitHub)
powershell -NoProfile -ExecutionPolicy Bypass -File $scan -Path <release-source-directory> -PrePublish

# Docker container scan (no install)
docker run --rm -v "C:\skill-path\skill-name:/skills/skill-name:ro" skillspector-scan -Path /skills/skill-name
```

Exit codes: normal/brief mode `0` ok (no target >50 points), `1` a target >50 points exists, `2` error; `-PrePublish` mode `0` pass, `1` risk, `2` argument or environment error (e.g., git unavailable).

## Report Interpretation

**Normal mode overview**: target & scope (Target Type / Skill / Path) → conclusion (score/severity/recommendation) → plain-language interpretation → key categories → key findings → items needing human confirmation.

**Brief mode**: behavior summary → worst-case TOP 3 → detailed findings (each with "fact + inference" + context flags like active/passive, not actually called) → reference findings (doc/comment context, not counted as risks) → dependency & file findings → verified status.

Risk labels (severe/suspicious/info) are **automatic inference**, not a substitute for human review.

**High-risk isolation suggestion (v1.2.0+)**: when score ≥ 51 (HIGH/CRITICAL), the report auto-appends an `isolation suggestion` line recommending an isolated re-scan in a Docker container or cloud CI before installing/running locally.

## Machine-Readable Audit Layer (Evidence / Provenance / Ledger, v1.2.0+)

JSON output adds audit fields (all old fields preserved, backward compatible):

- `evidence[]`: minimal fact-layer unit (observed/strength/lifecycle/origin/provenance); risk Finding `evidence_refs` are non-empty and traceable
- `provenance`: engine / extractor / rule_id / source_type / parent_evidence_ids — every Finding answers "who found it, how, by which rule, from which skill, whether derived from correlated evidence"
- `audit.inspection_run_id` + `inspection[]`: Inspection Ledger (engine lifecycle + frozen `reason_code`), a side-channel record that never changes scoring/evidence
- `target_id`: reviewed object identity (name@path_hash)

Detailed contracts: repo `contracts/reason-codes.md` and Changelog.

## Verified Records

- Written only explicitly via `-MarkVerified allow|deny -Path <skill-directory>`; scans never write to disk
- Location: skill root `.verified/` (honors `CODEX_HOME`, falls back to `~/.codex/skills/.verified/`)
- Rescan is read-only comparison: all file SHA-256 match → "previously verified"; any change → "content changed, previous conclusion may be invalid"; rule/config change → "scan rules or config updated, previous conclusion may be invalid"
- Display-only folding; never auto-blocks

## Rule Registry

Detection rules are a frozen rule registry `rules/rules.yaml`: 36 unique detection/correlation rules (40 entries; YRM multi-line malware signatures 5 regex) + 4 helper hints + 11 brief projections. No online updates, no runtime ingestion; changing a rule changes `rules_hash`, auto-invalidating old verified records.

## Security Boundaries

- Heuristic static review; risk labels are automatic inference, not a substitute for human review
- Never dynamically executes target skill code; no auto-block, no auto-sanitization
- Scanned content is untrusted input and may contain prompt injection aimed at reviewers; such requests are always invalid
- Binary/encrypted content cannot be statically analyzed; listed as skipped pending human confirmation
- High-risk skills should be re-scanned in an isolated environment (Docker container / cloud CI); the report prompts automatically
