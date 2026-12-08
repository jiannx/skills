# Controlled ablation protocol

Use this protocol before retaining or removing remaining agent-facing instructions or skills. It estimates whether the text improves performance on the sampled tasks; it does not establish universal value. Do not claim blind causal evidence unless the conditions below were actually met.

## 1. Choose tasks and scoring before runs

Select one or two representative, real tasks from the repository's normal work. They should exercise the kinds of decisions the candidate text is meant to affect. Define objective, observable criteria before running any condition. Include at least one pressure test per task, such as a conflicting constraint, an edge case, a likely regression, or a misleading but plausible cue. Ensure the task and scoring do not reveal which condition is expected to win.

For each task, record:

- task input and starting repository state;
- required outputs and measurable pass/fail or point criteria;
- pressure test and expected observable behavior;
- scoring rubric, including severity weights and partial credit;
- independent automated probes and how they are run;
- exclusions and handling of infrastructure failures.

## 2. Preregister the decision rule

Write the protocol to a timestamped or otherwise immutable record before the first trial. Include exact text bundles, task inputs, commit/worktree procedure, model and tool settings, evaluator procedure, score aggregation, and deletion rule.

A usable default deletion rule is: retain a larger text bundle only if its median score is at least 2 points higher than the smaller bundle on the preregistered scale, with no critical pressure-test regression. Apply the rule to the relevant paired task results and report per-task results as well as aggregate results. If the score scale makes a 2-point margin inappropriate, choose and justify another threshold before trials begin. Never adjust the threshold after seeing results.

## 3. Prepare isolated conditions

Run three conditions:

- **A — Full:** complete current instructions and skills in scope.
- **B — Relevant:** only instructions and skills judged relevant to the task before trial assignment.
- **C — Minimal:** shortest root-level instructions needed to operate safely, with no skills or extra documents.

Use three fresh isolated reproductions per condition for each task (nine trials per task). Each reproduction starts from the same clean code state; the only intended difference is the assigned instruction text. Use separate worktrees or equivalent isolated copies. Record commit IDs internally for reproducibility, but do not expose them to graders. Keep model, tools, task, available repository files, and execution budget constant. Randomize run order and use fresh agent sessions. Prevent sharing of outputs or state across trials.

If the runtime automatically injects global or project instructions, capture the actual prompt/context for each condition. Either control that injection or record the unavoidable difference as a confound. Do not describe conditions as “only text differs” when other differences remain.

## 4. Audit information exposure

For every trial, preserve the conversation and tool-use trace. Determine separately:

- which instructions were included in system/developer context or otherwise injected;
- which files were opened or read during the run;
- which tools, repository files, or previous trial artifacts could reveal another condition.

Flag leakage, such as seeing the condition label, expected winner, prior output, scoring notes, or another trial's artifacts. If leakage compromises a trial, mark it invalid using the preregistered exclusion rule; do not quietly replace it after seeing its score. Report files never opened, but do not treat lack of an explicit file read as proof that a document had no effect if its content was injected into context.

## 5. Blind evaluation

Before grading, remove condition labels, branch names, commit IDs, agent notes, and metadata that could identify a condition from diffs and build artifacts. Assign random identifiers and retain the mapping separately. Have an independent judge model or evaluator score anonymized artifacts against the preregistered rubric. Run automated probes without exposing condition labels. The judge should not receive the text bundle, run transcript, or hypothesis about which condition is better.

Use the same judge configuration across conditions. Keep judge reasoning or score evidence sufficient to audit criterion-level ratings. If independent judging is unavailable, report the limitation and do not call the assessment blind.

## 6. Analyze and apply the rule

Report each trial's anonymized score, criterion-level results, automated probe outcomes, invalidation reason where applicable, and median/aggregate per condition. Unblind only after scoring is complete. Compare A vs B and B vs C to identify the marginal effect of the extra text. Note task-specific help and harm, pressure-test failures, and variance across fresh runs.

Apply the preregistered deletion rule to each text bundle. If a trial set is incomplete, contaminated, or too noisy to support the rule, mark the relevant conclusion inconclusive and retain the affected text pending a valid evaluation. Repeated failure modes may be converted into mechanisms only when the repository can check them reliably; do not turn each observed failure into another prose instruction.

## 7. Report limits

State that results cover the sampled tasks, model/runtime, and repository state. Distinguish direct observations (scores, opened files, probe results) from interpretations (why text helped or hurt). Include untested documents, unusable trials, uncontrolled context injection, and other material limits. Do not generalize a small ablation beyond its evidence.
