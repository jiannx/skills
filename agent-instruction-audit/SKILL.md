---
name: agent-instruction-audit
description: Audit and reduce a repository's agent-facing instructions, skills, rules, and architecture or specification Markdown. Use when the user explicitly requests an evidence-based instruction audit, conversion of prose rules into enforceable mechanisms, or a controlled ablation of agent context.
disable-model-invocation: true
---

# Agent instruction audit

Audit the repository's agent-facing prose and reduce it only when evidence supports doing so. Preserve the user's requested scope and any repository-specific requirements. Treat the current instruction set as a condition to measure, not as inherently correct or redundant.

## Workflow

1. **Set scope and baseline.** Identify repository and worktree boundaries, tracked and untracked candidate files, agent-facing Markdown and rule files, available checks, and current local changes. Preserve unrelated edits. Define what counts as a document and report exclusions.
2. **Inventory claims.** List each in-scope file and byte size. Break instructions into individual claims and classify each as duplicated by code/types, mechanically enforceable, or irreducibly judgmental. Record evidence and proposed action for each claim; do not classify an entire document as one claim.
3. **Mechanize first.** For enforceable claims, inspect existing mechanisms and affected call sites. Add the smallest suitable compiler/type check, linter, test, or CI check. Verify it catches the targeted failure before removing prose that only states the same rule. Keep rationale or judgment that the mechanism cannot encode.
4. **Evaluate before retaining or deleting judgmental text.** For each relevant set of remaining instructions, use the controlled ablation in [references/ablation-protocol.md](references/ablation-protocol.md). Pre-register tasks, scoring, pressure tests, thresholds, conditions, and exclusions before running trials. Run the full protocol when the environment supports it; report blockers and do not present incomplete runs as causal evidence.
5. **Prune and synchronize.** Remove duplicated, stale, or mechanically enforced text. Keep judgmental instructions only when the preregistered evidence supports their context cost. Update indexes such as README when skills are added, renamed, or their scope changes. Respect existing local edits.
6. **Verify and report.** Run relevant existing validators and checks, inspect links/frontmatter and the final diff. Report inventory and classification, mechanisms added, removals and retained text with evidence, ablation scorecard, files actually opened versus merely made available in prompts, limitations, and validation results.

## Completion criteria

The audit is complete when every in-scope claim has a disposition, enforceable claims have a demonstrated mechanism or a documented blocker, every retained or removed judgmental text set has a valid preregistered evaluation (or is explicitly marked unevaluated and left unchanged), and the report distinguishes observed evidence from inference. Do not delete text solely because it was not opened in one run; include that observation in the ablation evidence.
