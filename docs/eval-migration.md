# From Agentic Developer Companion to Lemmstack Eval

**Proposed migration · January 2027** · [Current installation](../README.md)

The goal is to answer a practical question after changing a model, agent, tool or workflow. Can it finish the same job with the same permissions, preserve the behaviors that matter, and justify its cost? Start with local, reproducible examples. Run paid comparisons only when requested and budgeted.

The target public repository name is `lemmstack-eval`. This proposal keeps the current URL and installation intact. Repository rename, Eval release and retirement of old commands are three separate events.

## What moves and what stays

| Existing surface | Direction | Evidence before migration |
| --- | --- | --- |
| `skills/agentic-developer-companion/SKILL.md`, `scripts/adc.mjs` under that skill, setup and hooks | Preserve the existing entry points during migration. Introduce Eval alongside the working installation. | Run an old install, a fresh install, upgrade and removal in disposable homes. Check for duplicate hooks and ambiguous triggers. |
| Trigger sets, outcome tests, tooling comparisons, report parsing and evidence records | Extract small reusable pieces into the evaluation runner. Start with the smallest dependency set. | Compare old and new results on the same passing, failing, skipped and malformed samples. Preserve traceability to the input revision. |
| Review, trace, test-integrity checks and fresh-context guidance | Keep available to existing users. Move reusable behavior into independently tested review and audit workflows where justified. Use those workflows as evaluation targets. | A missing requirement, forged success summary, skipped assertion and misleading citation are caught. A correct change stays clean. |
| General engineering, authoring, scaffolding and repair | Transfer useful procedures to the engineering workflow. Keep evaluation read-only against the candidate. | Demonstrate equivalent outcomes before deprecating a route. Document each retained exception. |
| `tests/selftest.mjs` and the existing unit suite | Keep regression coverage for the shipped product. Add separate tests for the harness itself. | A known-bad grader or missing fixture fails the harness tests. No test is removed to make a migration pass. |
| `tests/run-evals.mjs` | Retain the Claude CLI path as one optional adapter. Separate model, host, credentials, usage reporting and grading. | Run the offline suite without credentials or a vendor CLI. Compare a second adapter against the same public examples before claiming portability. |

Keep applicable attribution and notices with moved code. Preserve `.adc/` history locally. Read prior evidence through a versioned importer. Never upload old state or rewrite it in place. Reconcile partial migrations by original run ID and retain the previous reader until independent restore succeeds.

## Smallest useful runner

Start with a file-based case, a local command adapter and a deterministic grader. Use the existing runtime when practical. Add a service only if a measured need survives this pilot.

1. **Prepare.** Freeze a case ID, task, input revision, allowed tools, isolation, expected observable result and budget before execution. Give the target only the task, permitted inputs and capabilities. Keep answer keys and held-out variants outside its workspace.
2. **Run.** A selected adapter receives the same case and returns observations, artifacts and reported usage. Capture the actual versions of the model, host, skill, adapter, grader and fixture. Give a run a unique ID and each retry an attempt number. No publication, privileged credentials or external side effects by default.
3. **Grade separately.** Evaluate an output artifact or observed behavior. A process exit code alone cannot establish success. Keep free-text judgment separate from deterministic checks. Blind subjective comparisons, record disagreement and use a human decision for unresolved cases. A target cannot supply its own expected results.
4. **Compare.** Pair each candidate with the baseline on the same case revision and tool policy. Change one variable where possible. Report confounders, raw counts, run order, retries, failed trials and variance. If versions or access differ materially, mark the comparison inconclusive.
5. **Export.** Produce a local machine-readable result plus a short human summary. Keep raw logs, proprietary fixtures and private evaluation sets outside the public repository. An export lists the permitted evidence references. Recheck the audience before sharing.

### Proposed interchange example

The following is a **synthetic fixture**, not a completed benchmark. Public cases can test the mechanics. Use separate held-out inputs to measure generalization.

```json
{
  "schema": "eval-result/1",
  "case": "import-two-stores",
  "caseRevision": "fixture-1",
  "run": "sample-A",
  "attempt": 1,
  "target": {"adapter": "local/1", "revision": "candidate-A", "model": null},
  "grader": "distinct-store-batch/1",
  "result": "fail",
  "observations": {"expectedRows": 2, "actualRows": 1},
  "evidence": ["artifact:sample-A/rows"],
  "usage": {"elapsedMs": null, "costUSD": null}
}
```

Use separate outcomes for pass, fail, blocked, refusal, timeout, error and skipped. Reject a malformed response or unsupported major version and keep the attempted case in the accounting. Missing usage stays unknown. Distinguish a policy-correct refusal from an incorrect answer via the case rubric. Repeated attempts cannot hide the first failure.

### Benchmark checks

- Measure successful tasks over all scheduled cases. Also report completed-case quality, coverage and counts by outcome. Show the numerators and denominators. Keep unavailable trials out of latency summaries for successful work and report timeout counts alongside them.
- Measure missed seeded defects, false blockers on clean work, unsubstantiated claims, omitted requirements and unauthorized actions separately. Count false activations as well as missed activations for skills.
- Compare elapsed time distributions and total permitted cost across all attempts per successful task. Report no ratio if cost is incomplete or no task succeeded. Predeclare tolerance and repeats. A small improvement within variation is inconclusive.
- A lost record, unapproved write, leaked test secret or false success on a required safety case blocks promotion regardless of average performance. A benchmark makes a recommendation. It cannot approve or merge a change.

## Delivery sequence

| Change | Exit evidence | Recovery |
| --- | --- | --- |
| 1. Establish the baseline | Record the tested commit and legacy command inventory. Review outstanding CI findings independently. Save outputs of representative supported tasks. | Keep the previous installation and evidence untouched. |
| 2. Add an offline runner | A deterministic success, failure and unavailable case replay without a network or account. An interrupted retry yields one logical case with two visible attempts. | Disable the new entry point. Reopen prior evidence using the old reader. |
| 3. Separate adapters | Swap two local implementations, reject an incompatible result and test denied access. Compare serial and isolated concurrent runs. | Restore the prior adapter pin and verify a known case. |
| 4. Qualify consumers | An independent consumer reads the export without importing runner internals. Exercise prior and current formats and one invalid record. | Keep the prior format available. Pause removal while any supported caller fails. |
| 5. Trial live providers | With separate authorization, apply a bounded budget and isolated environment. Stop on denial or budget exhaustion. Compare against a fixed baseline. | Disable the live path and preserve redacted evidence. Offline work remains available. |
| 6. Retire overlaps | Publish a migration map, compatibility window and tested replacement for each supported route. Review remaining callers and old state before removing anything. | Restore the last compatible release if an unaccounted caller appears. |

## Repository rename checklist

Proceed when the repository owner schedules the rename. Keep the same public repository and history. Avoid a second fork of the product.

- Before renaming, inventory repository identity, default branch, release tags, open PRs and their heads, remotes, installer examples, badges, package metadata, Pages, workflow references, hook paths and external consumers. Check for hosted actions. GitHub does not redirect action invocations after a rename. Resolve affected callers before cutover. See [GitHub’s rename guidance](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository).
- After renaming, verify the same repository ID, public visibility, history, tags and PR head revisions. Refresh remotes, canonical URLs and integrations. Do not reuse the former name. Verify a clean checkout and an existing clone, both installation paths and the manual CI configuration with live spend disabled.
- Keep CLI names, skill IDs and data directories stable through this step. Fix broken references first. If a consumer cannot upgrade, pin its last working release and defer retirement. Do not automatically toggle repository names or make an unreviewed release.
