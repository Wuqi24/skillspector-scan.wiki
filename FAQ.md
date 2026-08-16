[English](FAQ.md) | [简体中文](FAQ.zh-CN.md)

# ❓ FAQ

## Does scanning run the target skill?

No. The scanner is static read-only review: it never installs or executes any script from the target skill and never writes to the target directory (verified records go to the skill root `.verified/` only when you explicitly use `-MarkVerified`). Conclusions are based only on file content and rules, never on runtime behavior.

## Will my API keys leak?

No. Local scans are fully offline (the only optional online feature is `-CheckCVE` against OSV.dev, which auto-degrades offline on failure), and scan results are never uploaded. Cloud CI mode only stores the report as an Actions artifact in your own repository's run records; it is never sent elsewhere.

## The report says a high score — is it definitely dangerous?

`score` is a risk-ranking suggestion, not a verdict. `score=100 / CRITICAL` means multiple high-risk features were detected (e.g., reading environment variables, remote scripts, dangerous calls) and require human confirmation of the evidence before deciding whether to install. Until confirmed, re-scan in an isolated environment (Docker container or cloud GitHub Actions).

## Is it normal for -PrePublish to flag fake test secrets?

Yes. The repo's test cases in `scripts/test.ps1` contain masked fake secrets (e.g., `sk-prepubtest...`), and the pre-publish gate flags them — expected. After confirming the masked values are test data, you may proceed.

## Can I use it without Docker / PowerShell?

Yes. Two no-install options:

- **Docker** (v1.2.0+): `docker build -t skillspector-scan -f docker/Dockerfile .`, then `docker run --rm -v "skill-path:/skills/skill-name:ro" skillspector-scan -Path /skills/skill-name`
- **Cloud CI** (v1.2.1+): reference `Wuqi24/skillspector-scan/.github/workflows/skill-scan.yml@main` from another GitHub repo — no local environment needed (callers must declare `permissions: contents: read`)

## What about false positives?

The report distinguishes context: hits in docs/examples are marked "document context" and not scored; code/config context still needs human judgment. For confirmed false positives, use `-InitBaseline` to write a baseline; on rescan `-Baseline` auto-suppresses them and `-ShowSuppressed` lists suppressed items.

## Can scan results auto-block installation?

No, and they shouldn't. The scanner only performs read-only review; risk labels are automatic inference; whether to install/approve is always a human decision. The security boundary never auto-blocks or auto-sanitizes.

## When do verified records become invalid?

When content changes: any file SHA-256 change, or a rule/config/package-table hash change, auto-invalidates the previous `-MarkVerified` conclusion, requiring a rescan and re-review.

## Is zip scanning supported?

Yes. `-Path` can point directly to a `.zip`, with built-in member-count and total-extraction-size limits to prevent zip bombs.

## What is the relationship with NVIDIA SkillSpector?

Independent implementation. This project's design is inspired by NVIDIA SkillSpector (credited), but contains none of its code; implementation language and architecture differ (PowerShell static scanner).

## Cloud CI reference fails with actions: write error?

The caller workflow must explicitly declare `permissions: contents: read`. The reusable workflow declares least-privilege permissions; callers that don't will fail validation before startup. Full example: [[Usage]] and the sub-repo README.

## Can scan results be used as a security guarantee?

No. Scanning is heuristic static analysis with possible false positives and false negatives; `score` / `severity` / `decision_recommendation` are automatic inference and policy suggestions, not security certification or a guarantee. Verify evidence independently before making install decisions.

## Who is liable for losses from using this tool?

This project is provided under the MIT license without express or implied warranty; the author and contributors are not liable for any direct or indirect loss caused by using this tool or its output (including installing or executing reviewed skills based on reports). Full disclaimer: repo `SECURITY.md` and the README "Security Boundaries & Disclaimer" section.

## Where can I find detailed rules and checkpoints?

See [[Rules]], or `references/checklist.md` (per-category checkpoints) and `rules/rules.yaml` (frozen rule registry) in the repo.
