[English](Changelog.md) | [简体中文](Changelog.zh-CN.md)

[English](Changelog.md) | [简体中文](Changelog.zh-CN.md)

# 📝 Changelog

## v1.2.2 (2026-08-16)

**Added**

- Exception Asset integrity check: `test/fixtures/MANIFEST.json` gets an independent trusted-hash domain (`$ExceptionAssetHashes`, separated from SelfHashes); if present it must match the official hash — tampering disables exemptions and restores full scanning (T73)
- Audit completeness: `target.inventory[]` (real scan boundary) + `target.completeness{}` (7-dimension coverage quality, independent of score) + `target.content_hash` (content audit identity) + `inspection[].error` (independent reason field) (T74-T77)
- Verification result fingerprint: `finding_fingerprint` / `evidence_fingerprint` (aggregated hash of formal risk Finding IDs and their referenced Evidence IDs); new states `stale_result` / `unbound`; old records never pretend to be valid (T78-T80)
- Decision Policy layer: `data/policy.yaml` (severity→ALLOW/REVIEW/BLOCK suggestion), `policy_hash` into audit/ledger/verified/baseline, baseline version binding (mismatch disables suppression + warning), `-Reviewer` audit field (T81-T84)
- Decision display consolidation: CLI/Brief "Decision Recommendation" line (read-only projection), `decision_reason[]` (severity + policy_rule same source), multi-target policy aggregation (BLOCK > REVIEW > ALLOW) (T85-T87)

**Fixed**

- Self-scan exemption trust boundary after fixtures moved out of the release tree: previously editing MANIFEST could register malicious files and silently widen exemptions (score=0 bypass); now sealed; modifying Exception Assets never silently widens scan exemptions
- verified directory cross-platform: falls back to HOME when USERPROFILE is empty (Linux/macOS containers)

**Removed**

- Fixtures (`test/fixtures/`, `docker/fixtures/`) moved out of the release tree, kept in the separate `fixtures` branch, only restored for development and CI regression; installed skill packages no longer contain fixture SKILL.md files (eases skill-enumeration lag)

## v1.2.1 (2026-08-16)

**Added**

- Cloud CI workflow fully usable across repositories: workflow_call input definitions, target/scanner double checkout, default scan path, boolean input type fix
- README cloud CI section with a complete copyable reference example

**Optimized**

- Scanner checkout moved out of the target repo workspace to avoid self-scan scope pollution
- Removed write permissions such as artifact upload; works with the repo's default read-only token
- Verified with a real public skill repo (provencher/codex-skills): cross-repo reference works out of the box, full cloud scan passes

**Fixed**

- Cross-repo reference startup failure: explicit least-privilege `permissions: contents: read` eliminates the `actions: write` validation error; README / Wiki examples synced
- Release-gate self-scan false CRITICAL: self-scan hash allowlist not refreshed after workflow/README changes; release flow now runs `-RebakeSelfHashes`
- Docker malicious-fixture verification false failure: `docker run` returning 1 on CRITICAL detection exited the step early; changed to judge by report content in Python

## v1.2.0 (2026-08-15)

**Added**

- Docker containerized scanning: `docker/Dockerfile` + usage docs + evil-test verification fixture; `docker run` scans without install
- Cloud CI workflow: `.github/workflows/skill-scan.yml`, referenceable by other repos (workflow_call); scan without a local environment
- Evidence layer: JSON adds `evidence[]`, `evidence_refs`, `target_id`; hard constraint: no evidence → no formal Finding
- Full provenance chain: `engine / extractor / rule_id / source_type / parent_evidence_ids`; Finding adds `analyzer`
- Inspection Ledger: `audit.inspection_run_id` + `inspection[]` (engine lifecycle + frozen reason_code), side-channel, never changes scoring
- Rule-pair fixtures: 9 rule-pairs (positive/negative) + SSRF address-classification semantic matrix + MANIFEST control
- High-risk isolation suggestion: score ≥ 51 auto-hints "suggest isolated re-scan with Docker / cloud CI"
- Explicit external-scanner config: `SKILLSPECTOR_AGUARA` / `SKILLSPECTOR_SKILL_SCANNER` env vars

**Optimized**

- Self-scan exemption extended: test/fixtures controlled by MANIFEST; reason-codes contract into the core file set
- Test suite: 52 → 72 items (architecture invariants T53-T60, Evidence T61-T64, Provenance T65-T67, Ledger T68-T72)
- Docs: product positioning, skill-vetter credits, Ledger notes

**Fixed**

- Cross-platform: USERPROFILE empty-value guard + pwsh fallback (Linux / containers)

## v1.1.1 (2026-08-14)

**Added**

- `-PrePublish` pre-release gate: blacklisted files (.env/secret files) + content that looks like secrets + git-history secrets; warn-only, not blocking (exit 0=pass / 1=risk / 2=argument error)
- Codex conversation quick-reference table: users don't need to remember parameters, just describe needs ("pre-publish check", "scan all skills")

**Optimized**

- README / SKILL.md synced; NVIDIA SkillSpector credits

## v1.1.0 (2026-08-13, migrated to standalone repo skillspector-scan)

**Added**

- Release layout refactor: mother-repo index + per-skill standalone sub-repo
- Skill as minimal audit unit: `-Path` auto-detects skill roots (SKILL.md) and splits targets; Scope output
- External scanner adapters: auto-detects `aguara` / `skill-scanner`, normalizing hits to `EXT_AGUARA` / `EXT_SKILLSCANNER`; SKIP (not error) when missing; `-NoExt` disables
- JSON report `engines` checker status (on/skipped/disabled/degraded)
- `-CheckDeps` checker availability output
- Explicit review protocol: read-only review; install/approve decisions always stay with the user

**Optimized**

- Self-scan exemption hardened in three layers: content fingerprint (dir name + frontmatter + sentinel) + file-set allowlist + core-file hash allowlist
- Unified description table (single engineMap), `-RegistryStats` registry stats
- BOM preservation (Windows PowerShell 5.1 Chinese compatibility), deterministic CODEX_HOME tests

**Fixed**

- TT3 subscript taint (`os.environ["X"]` flowing into an execution entry point)

**Removed**: poison-library design remnants (frozen single-source rule registry)

## v1.0.0 (2026-08-12, first public release)

**Added**

- Skill skeleton + 16+ category static security review: prompt injection, refusal evasion/jailbreak, system prompt leakage, memory poisoning, excessive autonomy, trigger-word abuse, untrusted external instruction sources (OWASP AST05), data exfiltration, tainted outbound transfer, SSRF, supply-chain, dangerous code calls, privilege escalation, persistence, tool abuse, etc.
- Brief mode (`-Brief`): fact + inference two-part report, behavior summary, TOP3, comment-aware lexical analysis, correlation rules
- Rule registry (frozen, not a poison library): single rule source, no online updates
- Verified records (`-MarkVerified`): file SHA-256 manifest + conclusion + date; content changes auto-invalidate
- Offline dependency analysis, Python AST / JS behavior analysis, base64 decode re-check, symlink escape detection, git-history secrets, encoding detection
- OWASP Agentic Skills classification mapping
