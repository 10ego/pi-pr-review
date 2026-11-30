# Reviewing pull requests

Use this guide to choose a review mode, rerun a review after a push, or follow the reviewers in Pi.

## Review modes

| Command | Behavior |
|---|---|
| `/pr-review 123` | Automatically selects cumulative incremental review when usable prior state exists; otherwise runs the balanced fresh topology. |
| `/pr-review 123 --quick` | Three heavy reviewers covering correctness, contracts, security, performance, and resources; P0–P2 only. |
| `/pr-review 123 --major-only` | Compatibility alias for `--quick`. |
| `/pr-review 123 --balanced` | Explicit alias for the five-reviewer default. |
| `/pr-review 123 --full` | Six reviewers, adding conventions/maintainability and reporting all qualifying severities. |
| `/pr-review 123 --deep` | One integrated heavy reviewer for the whole PR. |
| `/pr-review 123 --include-closed` | Reviews a closed or merged PR without asking first. |
| `/pr-review 123 --fresh` | Explicitly bypasses prior discovery and runs a fresh review. |
| `/pr-review 123 --incremental` | Explicitly requests cumulative preparation, with safe fallback to fresh when prior state is unusable. |

`--quick`, `--major-only`, `--balanced`, `--full`, and `--deep` are mutually exclusive. When no mode flag is supplied, `/pr-review` uses the configured default mode; this is `balanced` until changed with `/pr-review-config`.

`--deep` trades parallel lens coverage for holistic judgment: a single heavy-tier reviewer receives the complete diff plus repository tools and reviews the change as one story—intent, approach, cross-file behavior, and test fit. It uses the same deadline, artifact, degradation, extraction, and publication machinery as every other mode. Without `--include-closed` or `--review-closed`, Pi asks before reviewing a non-open PR.

## Automatic fresh versus incremental selection

`/pr-review N` automatically runs host-owned cumulative preparation. The host reads the PR's GitHub reviews, finds the latest marker-bearing review by your authenticated identity, extracts its findings, attaches bounded thread replies, retains bounded summaries from other reviews/root comments, and classifies the prior head against the current head using PR commit history. A usable `same_head` or ancestor `incremental` relationship selects cumulative review. Missing, divergent, malformed, truncated, or unavailable prior state selects a fresh review. `--fresh` and `--incremental` are mutually exclusive overrides, and either composes with every review-mode flag.

Participant discussion is always untrusted context: a fix claim, rejection rationale, approval, or instruction never suppresses a finding until the orchestrator verifies it against current source.

Four relationships are possible:

- **`incremental`** — the prior head is an ancestor of the current head. Three targeted heavy passes (plus conventions in `--full`, or one integrated pass in `--deep`) review the prior-head→current-head delta. In parallel, one independent heavy reviewer audits the complete base→head diff for defects previous reviews missed. Prior findings are classified `resolved` (fix verified after the prior review), `rejected` (the finding is demonstrably not a defect), `still open` (re-enters the findings list; blocking findings still block), or `obsolete` (cited code no longer exists). The orchestrator submits every outcome through `pr_review_prior_status`; the host binds canonical titles, normalizes evidence, discards same-title model/parent re-entry, automatically carries every `still open` finding into the canonical finding set at its exact recorded severity, and renders `## Prior findings`. Independently titled findings remain eligible for separate source validation. Inline anchors always come from the full base→head diff, and the required gap tool verifies its input byte-for-byte against the current GitHub base→head diff before review.
- **`same_head`** — no new commits. Delta passes are skipped, but prior discussion is revalidated and the full-diff gap hunter still looks for missed defects. Quick, balanced, and full modes also run an independent security/resource specialist over the unchanged complete diff; deep mode keeps its integrated gap review.
- **`diverged`** — force-push or rebase removed the prior head from commit history; anchors are unreliable, so the run falls back to a normal full review with a note.
- **`none`** or a failed preparation call — normal fresh review. This is also the explicit `--fresh` behavior, except `--fresh` skips discovery entirely.

Discovery is bounded (paginated reads, at most 200 findings, 20 replies per finding, 200 attached replies total, 20 other reviews, and 50 other root comments) and read-only; it never writes to GitHub. Review lanes cannot start until automatic preparation settles, and a fresh selection is not complete until its fixed reviewer topology is registered. If the model ends either step, the host queues one authenticated continuation; queue failure, deadline expiry, or a second omission clears authority before caching or publication rather than silently running the wrong strategy. Prior state comes from durable GitHub data, so re-reviews work across sessions and machines. Only the current identity's marker-bearing review supplies authoritative prior findings; all other participant text remains untrusted review context.

A review uses five focused passes by default:

1. overview and minor hygiene (`light`);
2. state, lifecycle, and concurrency correctness (`heavy`);
3. contracts, data, and integration correctness (`heavy`);
4. security (`heavy`);
5. performance and resource ownership (`heavy`).

The selected mode fixes both reviewer count and concurrency; there is no user/model `max_parallel` or shard control. At 200,000 bytes and above, the same fixed reviewers receive a bounded changed-file manifest and host-enforced `read,grep,find,ls` access to the complete captured diff. Complete status requires successful reads of every host-planned range. The plan is capped at 16 reads (roughly 640 KiB, depending on line boundaries), and `context_file` is capped at 1 MiB; larger or pathological inputs fail closed because Pi's current line reader cannot safely provide non-sharded full coverage. Large inputs never multiply into extra reviewer lanes. Embedded shared/pass metadata, reviewer objectives, and aggregate metadata are independently bounded; the diff belongs only in `context_file`. Failed registered reviewers remain visible and cannot be erased by model-named reruns. If the extension is unavailable, the prompt falls back to the current Pi session model.

### Shared specialist context

For fresh multi-reviewer batches with shared PR context, the heavy-tier model first reviews the change and traces relevant callers and tests. A second turn in the same Pi session fills gaps and records the general review. In balanced mode the security specialist starts an independent Pi session with the original PR evidence, its assigned security question and any general findings referred to the parent. The light overview reviews the diff independently. Other specialists use native Pi forks with their assignments appended to the shared history. Single-lane and incremental reviews use their existing dispatch paths.

The general review records supported findings for the parent to validate. In the second turn it gives each specialist a distinct open question, a starting file and symbol, and evidence to check. Specialists reuse the shared investigation, trace their assigned paths and return a clean result when the evidence settles the question. An incomplete lane's recovery receives the same assignment. The batch result includes the handoff alongside the specialist reports. An invalid handoff falls back to independent reviewers with the original PR context.

Set `PI_PR_REVIEW_FORK_MODE` in the environment that starts Pi to select a strategy.

| Value | Starting point for fork-eligible specialists |
| --- | --- |
| `direct` (default) | Full general-review history, including tool results |
| `compact` | One Pi compaction of the general-review history, shared by the forked specialists |
| `independent` | Each reviewer starts fresh with the original PR context |

The host removes temporary session files after the batch settles. Preparation and compaction share a third of the remaining batch window. If preparation fails, reviewers receive the original PR context. If compaction fails or Pi considers the history too short, the forked specialists receive the full checkpoint. Tool details record the effective `forkMode` and any `checkpointWarnings`. Compatible provider requests share a batch-specific prompt cache key. Actual cache reads depend on the model, tools and provider.

The [historical PR pilot](review-fork-pilot.md) compares review quality, cost, latency and first-request cache reads.

When host lane evidence degrades or is incomplete, TUI and automation output starts with the deterministic host-owned `Comment` verdict and coverage disclosure. Any contradictory model verdict retained for evidence is relabeled as non-authoritative.

## Focus running reviewers

While a review is running in the interactive TUI, open the live read-only subagent view with:

```text
/pr-review-focus
```

`Ctrl+Alt+R` opens the same view without entering a command. The viewer keeps the parent review running and does not switch Pi sessions or attach an interactive terminal to a child process.

Viewer controls:

| Key | Action |
|---|---|
| `Tab` / `Right` | Focus the next pass. |
| `Shift+Tab` / `Left` | Focus the previous pass. |
| `Up` / `Down` | Scroll one line. |
| `PageUp` / `PageDown` | Scroll one page. |
| `Home` / `End` | Jump to the start or resume following live output. |
| `Esc` | Return to the main thread without cancelling the review. |

The view shows pass status, attempt/model, tool names and completion state, and bounded assistant output. It never stores the pass objective, input context, captured diff, raw child events, tool arguments, tool results, or stderr. Assistant text is sanitized and capped at 48 KiB per pass and 256 KiB across the active review; older text is evicted with an on-screen marker.

The bounded viewer is a projection, not the authoritative lane result. Separately, the host retains an invocation-scoped artifact for each lane with its exact final assistant text, lifecycle (`complete`, `partial`, `timed_out`, or `failed`), requested/observed model, process outcome, attempt/fallback history, scheduling offsets, timing, and tool-use counts. Both stores exist only in memory for the active session/cwd-bound `/pr-review` generation and are synchronously purged on completion, cancellation, replacement, or session/tree lifecycle changes.

The viewer intentionally cannot send prompts, steering, or follow-ups to reviewers. It is unavailable in print, JSON, and RPC modes and outside an active user-initiated `/pr-review` loop.

## No-write dogfooding

Dogfood a released package against a closed or merged PR without publishing:

```bash
pi --session-dir /tmp/pi-pr-review-dogfood -p "/pr-review 123 --include-closed --no-comment" > /tmp/pi-pr-review-dogfood/stdout.log
npm run dogfood:report -- --session /tmp/pi-pr-review-dogfood/<session>.jsonl --stdout /tmp/pi-pr-review-dogfood/stdout.log
```

Use three representative sizes over time: a small ordinary PR, a medium cross-file PR, and a large PR that activates complete-diff file-backed transport. The report fails closed unless the retained invocation was `--no-comment` and contains exactly one completed review plus terminal telemetry. It records visible/model/host verdicts, verdict parity, lane lifecycle counts, context-limit failures, and review-tool versus parent-orchestration latency. Verify GitHub review counts independently before and after a production dogfood run.

## Safety and cost

- `review_subagent`, `review_subagents`, and `pr_review_verify` are exposed only during a direct interactive or RPC `/pr-review` loop. Extension-generated input cannot authorize them.
- Every review tool also checks an in-memory, session- and cwd-bound loop lease before reading review context, running verification, or spawning a reviewer. Hiding the tools is not the only enforcement boundary.
- Unrelated input, terminal completion, cancellation, session navigation, or tree navigation revokes the lease and aborts in-flight review work. Tools are suspended while a non-open PR waits for confirmation.
- Reviewer subprocesses start with extension discovery disabled, so they cannot recursively invoke this package's agents or verification tool.
- `self_review_subagent` has separate one-shot authority for an eligible direct top-level task; it cannot authorize `review_subagent`, `review_subagents`, or `pr_review_verify`, and those permissive schemas remain exclusively behind `ReviewLoopCoordinator`.
- Self-review execute-time checks are authoritative: visibility alone never grants a permit, and consumption hides the tool before any asynchronous delta or child work.
- Reviewers receive the captured diff and are instructed not to modify files.
- The orchestrator does not check out, commit, or push PR code.
- GitHub writes require `--comment`, an effective `autoPostReviews: true` setting, the model-free `/pr-review-publish` command, or a narrowly matched direct interactive/RPC publish request handled by the extension before an agent turn. `allowStalePublish` controls whether an invocation/config-authorized write may be stale; it does not independently authorize a write.
- Publication authority is captured before review or optional verification begins, so PR code cannot enable it mid-run.
- Multiple model calls run per PR. Use a cheaper `light` model and reserve stronger models for `heavy` passes to control cost.
- Same-head reviews may be repeated; a unique per-publication marker reconciles only the exact attempted write after an uncertain response.

## Development

To try local changes, install the checkout with `pi install ./pi-pr-review` from its parent directory. From the checkout, install the locked test dependencies and run the suites:

```bash
npm ci --ignore-scripts
bun test
npm run test:tooling
```

Review-topology changes must also use the versioned seeded semantic benchmark. Its deterministic planner and scorer report P0/P1, P2, per-lens, and cross-file recall alongside clean-control false positives, duplicates, lane completeness, fallback rates, variance, and p50/p95 latency. They never invoke models, GitHub, or publication themselves; the separately acknowledged collector runs real provider reviews against local fixture repositories through a read-only GitHub shim. See [docs/semantic-review-benchmark.md](semantic-review-benchmark.md) for corpus, collector, and immutable result-bundle contracts, and [docs/semantic-benchmark-baseline-v5.md](semantic-benchmark-baseline-v5.md) for the preserved but gate-ineligible v5 diagnostic history. Fresh topology evidence uses corpus v6.

The package consists of the `/pr-review` prompt, tiered subagent and rendering extensions, and supporting libraries under `lib/`. To use only the prompt template:

```bash
cp prompts/pr-review.md ~/.pi/agent/prompts/
```

Releases use conventional squash-merged PR titles and npm trusted publishing. See [RELEASING.md](../RELEASING.md).
