# Changelog

All notable changes to this project will be documented in this file.

## [0.10.0] - 2026-12-23

### Added — `parent_goal`: add a task to a goal already in Stride (W3320, a port of stride W3313)

A task file written here can be submitted to a Stride board later, by the user or
a separate tool, and the server can now create that task inside an open goal.
`skills/stride-copilot-lite-create-task/SKILL.md` states the contract for whoever
submits it: `task.parent_goal` on `POST /api/tasks` takes the goal's identifier,
on the token's own board, on a `work` or `defect` create only. The section gives
the `422` reasons and what to do about each, and says that the assignee is not
inherited, that `parent_id` is never sent, and that `parent_id` in the response
shows whether the task joined the goal.

`skills/stride-copilot-lite-create-goal/SKILL.md` says that its directory is
always a new goal, and that later work for a goal already in Stride is one task
file each. An existing task still cannot be moved to another goal or deleted
through the API. The README points to the create-task section.

This plugin still sends nothing. No flag, no template section and no request was
added. No canon entry changed. `test/smoke.sh` checks the text.

### Changed — round two of a review must be earned (a port of stride W2252)

The workflow ran a second review after every refused first one, even when the
fixes touched only documentation, comments or tests. Round two now runs only when
a fix changed a code path, or round one reported a `critical`, a security finding
at any severity or a Step 6a or 6c escalation, or its report could not be read as
JSON. Otherwise the fixes are recorded in the Completion Summary and the task
completes on round one's review. The two-round ceiling and its carve-outs are
unchanged. The `review-round-cap` canon anchor moves from v1 to v2.

### Fixed — the decomposer no longer recommends a sub-goal (W3320)

`agents/create-decomposer.agent.md` recommended a "sub-goal" for oversized work in
four places. A goal cannot contain another goal, and the server refuses one, so
it now recommends a separate goal.

## [0.9.0] - 2026-10-01

### Added — why no guard on hidden API replies is owed here (W2186)

`hooks/hooks.json` intercepts no Stride API request, and the README now explains
that this is because there is none to intercept: the plugin issues none at all, so
the reply the fleet's stdout-preservation guard exists to protect never exists
here. Written next to the session-end section so a reader auditing this port for
missing fleet mechanisms finds both answers in one place, and phrased so it must
be revisited if the port ever gains a completion call.

### Added — a statement of how a session ends here, and its anchor (D306)

The note added in W2171 recorded that canon entry `stop-hook-capability` was
still unaddressed and that the fleet check was red because of it. This closes it
properly. A new README section states what the note could not: Copilot CLI does
expose a refusable session end — `agentStop`, a stdout decision at exit 0, and a
runtime cap of eight consecutive refusals — and this port registers no gate
against it.

That is a consequence of the plugin's shape rather than an omission: it renders
task markdown and talks to no server, so it has no queue to check and no
completion to remember, and a gate would have nothing to refuse on. The canon row
stays `required`, since the runtime is capable; the anchor now sits beside that
statement with its back-reference below.

### Added — a release runbook for this repository (W2173)

`RELEASE.md` records how this repository is released, as its own history shows it: which file holds the version, how the changelog is shaped (with any ambiguity in that history stated rather than resolved), whether a catalog must be synced afterwards, and the one-line check for whether the changelog's top heading is already tagged — the check that would have caught entries appended under a released heading. Documentation only; no behaviour changes.

## [0.8.0] - 2026-09-07

### Added — a back-reference beside every anchored rule (W2138)

Six paragraphs close this port's seven anchored governed-rule statements. `lib/select_workflow_branch.md` takes one paragraph for both its matrix anchors, naming the four-property list, the disjointness paragraph and the two row notes that belong to `row-precedence` here — this file's own structure, which differs from the sibling lite port's flowing prose. `agents/task-reviewer.agent.md` takes two, and the workflow skill three.

The verdict-note paragraph records something specific to this port: it states no paired consistency rule in that file, so the entry reaches only the four paragraphs under the marker. Each paragraph names the owning entry, leaves the phrasing to this port, and says a substance change is unfinished until two version numbers move together. None restates the rule, and none writes the anchor comment's token, which this port's suite counts.

## [0.7.0] - 2026-09-06

**Breaking:** the default `max_review_iterations` drops from 3 to 2, and a value above 2 is now clamped rather than honoured. A caller passing `max_review_iterations: 5` will see different behaviour. Reaching the ceiling is also no longer a single unconditional stop.

### Changed — the review loop's ceiling is two rounds, and reaching it records rather than always stopping (W2171)

The fleet canon (`stride/docs/port-canon.md`, entry `review-round-cap`) puts the ceiling at two and makes the terminus depend on what is still outstanding. Both of its applicability grounds hold here — this port runs a reviewer and a fix-then-re-review loop that can fail to converge — so the rule is adopted rather than narrowed.

The default is now two and a larger value is clamped; `1` is still honoured, because lowering a ceiling is always safe. The clamp is **performed by a step in Step 7** rather than described in the inputs table, since a bound stated only in a table cell does not bind the procedure that reads the value. A round is now defined as a reviewer dispatch that left a readable `## Review Report`, so a dispatch that errored or wrote nothing is re-dispatched once at no cost in rounds; a prose-only report is explicitly *not* an unreadable one and still consumes a round.

Reaching the ceiling now splits four ways. Remaining `important` and `minor` findings are **recorded** in the Completion Summary — by severity, category and `file:line`, restated rather than pasted — and the task completes. A `critical` that still stands is exempt **for exactly one further round**, spent once for the whole task and never renewed; if it still stands after that round the drive stops. A finding whose `category` is `"security"` is never merely recorded at any severity, and is judged by what it describes rather than by a label the reviewer assigns itself. An outstanding 6a/6c escalation takes the stop path too.

**This adds no second cap and no new terminal state.** The standing prohibition that says so is left in the file unedited; each carve-out routes to the stop Step 7 has always had. Only the *ordinary* terminus moved.

Round two is a **full** re-review rather than a scoped verification, and that is a deliberate divergence from the reference implementation: this port dispatches both subagents as black boxes by task-file path and passes no other parameters, so there is no channel to tell the reviewer which round it is. No `review_round` input was invented. The cost is the token saving a scoped round would buy; the canon's "the ceiling scopes the mission, never the evidence" clause is satisfied here by construction.

### Added — a cosmetic finding is a disposition, and an all-cosmetic round ends the loop (W2171)

An `issues[]` entry may now carry an optional boolean `cosmetic` (canon entry `cosmetic-finding-class`). It is a disposition, not a fourth severity: the entry keeps its place, its `severity` and its `category`, and the top-level status is decided exactly as before. A `changes_requested` round whose entries are every one of them a real-boolean `cosmetic` on a non-security `minor` does not increment the counter and does not loop.

Three shapes are refused: `cosmetic: true` beside any severity other than `minor`; beside `category: "security"` at any severity; and any value that is not a real boolean. **The security exclusion ships in the same commit as the flag** — a port carrying the flag without it would be worse off than one carrying neither.

**Step 7 re-reads `severity` and `category` itself rather than trusting the flag**, and that consumer-side conjunct is load-bearing. The branch fires *before* the increment, so it never reaches the ceiling carve-outs; without the re-check a single mis-flagged entry would carry a `critical` or a security finding to a completed task. This plugin has no server to reject a bad shape, so Step 7 is the only downstream that exists.

Three further boundaries bound the rule: an absent or empty `issues[]` is never an all-cosmetic round; the prose fallback cannot reach the branch at all, where the rule is *inapplicable* rather than satisfied; and the `skip-all` row never reaches the machinery. The escalation case is **not** among them — it is a conjunct of the firing condition, for the reason the Fixed section below gives.

`cosmetic` is documented **locally** in the reviewer contract rather than by citation, on the reason that file already gives: a citation into another repository cannot be checked from this one. No `issue_counts` key was added — it has no consumer here and no rule requires it — and the absence is pinned by a negative assertion.

### Added — `dispatch_count` on a workflow_steps entry, with the limits on reading it (W2171)

Unlike the sibling lite ports, this plugin genuinely emits a `workflow_steps` object, so canon entry `dispatch-count-telemetry` applies here on its own terms rather than being narrowed. A `dispatched: true` entry may carry an optional integer `dispatch_count`, documented beside the existing duration rule; omitting it stays valid.

It counts **dispatches, not rounds** — a crashed dispatch spent its tokens even though Step 7 deliberately does not count it as a round — so on the `reviewer` entry it is not `review_iteration` and the two legitimately differ. It is meaningful only on the three names that actually dispatch a subagent. And it must be read as a cost signal and nothing more: not a token count, not a ranking between tasks, and never divided into `duration_seconds`, since the two measure different populations. Nothing validates it on the way in — the key is closed by convention, exactly as `reason_code` already is here.

The rendered telemetry table gains a `Dispatches` column in all three examples, honouring this port's own rule that the table is the primary carrier and the JSON must never be the only place a fact appears.

### Fixed — an approval can no longer carry findings, and Step 8 no longer records a refusal as approved (W2171)

The reviewer's approval condition read "no critical or important issues", which let a `minor` carrying `category: "security"` ride an approval into Step 8, where none of the ceiling carve-outs runs — the finding would have been recorded rather than fixed, past the rule that says a security finding never is. `approved` now requires an **empty** `issues[]`, every severity with `minor` named explicitly, and Step 7 refuses a non-conforming approval that carries findings. An unrecognized status is treated conservatively as `changes_requested` and never as an approval.

Step 8's review-outcome contract previously asserted the status is `approved` "by contract, since we only reach Step 8 if Step 7 returned approved". Both new termini falsify that premise, so an agent following it would have written `approved` into the audit trail of a task the reviewer refused — the same error the sibling bullet already forbade for a skipped review. It now has three shapes, and the non-approval shape reports the status the report actually carries.

The reviewer's cited `schema_version` moves from `1.1` to `1.7`. That citation was already behind before this change — the `consideration_verdicts` array this file documents corresponds to upstream work that landed at 1.5 — so this corrects a pre-existing inconsistency as well as covering `cosmetic`. The array's port-local **name** is unchanged.

### Added — the ported rules are pinned by this port's own suite (W2171)

All three rules land as prose here, so `test/smoke.sh` is the only mechanical bound available. Assertions were added covering the ceiling and its performing clamp, each of the four ceiling dispositions including the non-renewal of the `critical` carve-out, the all-cosmetic branch's pre-increment placement and both halves of its severity/category re-check, the cosmetic definition and its three refusals, the security-category exclusion specifically, the top-level verdict vocabulary, the empty-`issues[]` approval rule, Step 8's non-approval shape, the redaction clause at both recorded-finding write sites, the `dispatch_count` writing rules and their reading limits, all three canon anchors at exactly one occurrence each, and negative pins proving no `issue_counts` key and no `review_round` parameter were invented.

Every assertion was **mutation-tested** by a harness that deletes each needle's clause in turn against a byte-verified copy of the tree and requires that named assertion to go red; every needle in the block binds — counted from the file rather than asserted here, since a stale count is how this claim went wrong the first time. Four did not bind on the first pass and were repaired: three needled a neighbouring sentence instead of the clause they were named for — including the refusal of `cosmetic: true` above `minor`, which could have been deleted from the reviewer contract with the suite green — and one matched at two sites, so deleting either left it passing. An assertion that cannot fail is not a bound.

**A stated limit on what these assertions can do.** They are presence checks: they pin a clause against silent deletion, and they cannot detect a *contradiction added elsewhere in the file*. Every defect fixed in the round below survived a fully green suite. Mechanical coverage of agreement between two sites would need a different assertion shape, which this release does not attempt.

### Fixed — three paths could reach a completed task with a security finding standing (W2171)

Found by review before release, all three inside this release's own new text, and all three invisible to a fully green suite because presence assertions cannot see a contradiction.

**The all-cosmetic branch had no standing-escalation guard.** It fires *before* the increment, so it never reaches the ceiling carve-outs, and its firing condition was stated purely over `issues[]`. A Step 6c consideration returned `unmitigated`, or a Step 6a Critical attributed to this diff, lives outside `issues[]` — so a round whose only finding was a cosmetic `minor` satisfied the branch and went straight to Step 8 with the escalation standing. Saying escalations "do not live in `issues[]`" described what the branch *reads*; it did not stop it *firing*. "No escalation is standing" is now a conjunct of the firing condition, and the reference implementation's **"Reaching Step 8 is a conjunction"** paragraph — absent from this port until now — was added alongside it.

**The all-cosmetic branch tested the `category` label but not the subject.** The ceiling carve-out judges a security finding by what it describes, precisely because `category` is a string the reviewer assigns itself; that clause existed only at the ceiling, which this branch cannot reach. A `not_met` project check with a security subject is filed by the reviewer's own contract under `category: "project_check"`, so it passed the label test — the one shape this port most reliably produces. The subject test is now stated at the branch too, and the boundary it displaced (`skip-all` never reaches this machinery) was a tautology, since `skip-all` produces no report at all.

**The prose fallback resolved a refusal as an approval.** It substring-matched `"Approved"` first and unanchored, so a non-conforming summary line reading `Not Approved — 3 issues found` matched. That is the only kind of line reaching this path, since a conforming reviewer emits JSON. It now tests for refusal first, matches the affirmative only at the start of the line, and additionally requires the `### Issues` subsection to be empty — the prose counterpart of the empty-`issues[]` check the JSON path already gained.

### Fixed — the non-conforming-approval path looped without incrementing (W2171)

The new check that refuses an approval carrying findings said "treat it as `changes_requested` and loop" but gave its own inline instruction rather than routing into the branch that increments, so nothing bounded it. A reviewer persistently emitting `approved` alongside findings could loop indefinitely — re-firing the user's `## after_task` hook on every pass — with `review_iteration` never moving. The guard against a bad approval was the one path the ceiling did not bound. It now routes into the `changes_requested` branch and consumes a round like any other refusal. **This defect is inherited from `stride-lite`, which shipped the same wording; it is fixed there in the same goal.**

### Fixed — the `critical` carve-out asked for a scoped round this port cannot dispatch (W2171)

Step 7 states that a scoped round is impossible here *by construction*, then eleven lines later inherited an instruction to "dispatch one round scoped to that finding". An agent at that fork had to either contradict the impossibility claim or invent a dispatch parameter the port's pitfalls and its own smoke pin both forbid. The carve-out now says one *further* round and notes explicitly that it is a full re-review, so what "one" bounds is the count and not the reviewer's mission.

### Fixed — the worked walkthrough taught the conflation the new rule forbids (W2171)

The concrete walkthrough asserted `review_iteration also reached 2` for a `changes_requested`-then-`approved` sequence. Step 7 increments only on a refusal, so the correct value is 1. It was the file's only place where the counter takes a concrete value, and it filled it from `dispatch_count` — exactly what the new rule says never to do. Corrected, with the divergence spelled out at the point a reader meets it.

### Fixed — stale summaries of the old terminus, and an unrecorded cannot-apply (W2171)

The quick-reference card's exit list still named "the review-iteration cap" as an unconditional marker-clearing exit, contradicting the exits table this release corrected; its `STEP 7` line still read `approved → 8 | anything else → 4`, omitting both new termini and the empty-`issues[]` requirement. The staleness assertion missed both because it pinned the literal `3` and these named the old terminus without the number; a second assertion now pins the phrase. `README.md` gained the release's most user-visible consequence, which it had not stated: a task can now complete with unfixed findings recorded in its committed Completion Summary.

The third sub-decision recorded as cannot-apply was missing: the reference implementation persists the round count in a file, and this port has nowhere to put one — it writes no state outside the goal directory, and its `## Review Report` is replace-in-place, so round one's report cannot serve as the tally either. That is now recorded with its structural reason rather than left to read as an oversight, and `dispatch_count` on the `reviewer` entry is named as what stands in for the lost audit trail.

### Fixed — the ceiling could not evaluate its own security carve-out on the prose-fallback path (W2172)

The reviewer's rendered `### Issues` bullet carries severity, `file:line` and a description — **no `category`**, which lives only in the fenced JSON block. So on a report resolved by the prose fallback, the ceiling's "a security finding is never merely recorded" carve-out had nothing to select on, and the record bullet's own instruction to list each finding by `severity`, `category` and `file:line` could not be complied with. The release scoped only the all-cosmetic branch out of that path and said nothing about the record disposition, so the natural reading left it applying — which made the guarantee that a `critical` or a security finding never reaches a Completion Summary unbacked on exactly the path with the least information.

Reaching the ceiling with a prose-only report now takes the stop path. Recording is available only where the fields the carve-outs turn on are actually present.

Found by an exploratory session against `stride-opencode-lite` and fixed in all three lite ports before any was released, since all three shipped the same rendering template and the same scoping sentence.

### Fixed — two assertion needles never ran, and the suite stayed green (W2171)

Found by review after the second round, in an edit made to *repair* two earlier needles. Both replacements left their single quote unterminated, so each needle string ran on to the next apostrophe several lines later. The consequence was worse than a dead assertion: the swallowed lines contained two further `g417_has` calls that therefore never executed, the surviving needle degraded into a multi-line disjunction that matched any one of its lines, and the unquoted remainder executed two backtick spans as shell commands — the suite printed `command not found` to stderr and still exited 0. The redaction clause at the Step 8 write site, which is the one that produces committed content, had no binding pin at all.

Repairing the quoting alone would have turned the suite red rather than green, because the dead Step 8 needle had been written against text that does not appear in the file. Both needles are corrected to text that does.

**A gate now checks this mechanically rather than by eye:** every needle line in this block must close its quote on its own line, asserted by walking the block. The gate was itself verified by breaking a quote on a copy and confirming it goes red.

**And the audit claim is corrected a second time.** The previous entry said "all 47 bind"; the block declares 49 `g417_has` calls and two of them were not running when that was written. The mutation harness now refuses to report at all unless the number of calls it parsed equals the number declared in the file — the check that would have caught both the original miscount and the swallowed pair. All 49 bind. Neither this entry nor the suite comment states a count as a fact to be trusted; both say to count from the file.

### Fixed — a rationalization row still described the ceiling as a terminal stop (W2171)

The row answering "force-approve; the reviewer keeps raising the same issue and we're at the cap" still said "Hitting the cap is a terminal stop with the issue surfaced". Under this release it is a disposition, not a stop: with only `important` and `minor` outstanding the findings are recorded and the task completes. The conclusion — do not force-approve — was still right, but its stated reason had become false and contradicted Step 7, the exits table and the quick-reference card. It slipped both staleness pins because it carries neither the literal `3` nor the phrase they pin.

Also corrected in this round: `README.md`'s lifecycle sentence had a clause duplicated by an earlier edit, so it read as though the Completion Summary is appended twice per task; the `Added` section above still said "four further boundaries" where the shipped text says three plus a conjunct; and the quick-reference card's new `STEP 7` block ended on a wrapped "up" that read as a truncation.

**These fixes were made after the second review round and are not themselves covered by a review.** The two-round ceiling this release introduces is the same one applied to its own development: round two was the last, and what it and the parallel security re-verification found was fixed rather than recorded, because a finding against a redaction control is not something to record and ship.

### Note — `stop-hook-capability` remains unaddressed (W2171)

This port is still `MISSING` on canon entry `stop-hook-capability`, and the fleet drift check still exits non-zero because of it. That is a pre-existing gap shared with several other ports, outside this release's scope, and is recorded here so the release note and the red check agree.

## [0.6.0] - 2026-08-20

### Added — the decision matrix states its authority and its reading rule (W2113)

`lib/select_workflow_branch.md` is already normative for the six-column table in the workflow skill, and the skill says so. What neither file said is that the helper's table is the *only* thing that gates a dispatch. It says so now, under the matrix: the quick reference card, the README, an agent prompt and a task file's own text may restate an outcome and may not originate one, because two independently reachable routes to one dispatch leave the recorded skip reason unable to say which route fired.

Beside it, a statement of what the reading rule rests on. It leads with the precondition: a missing or unrecognizable `## Key files` heading resolves to `full` before any row is consulted, and the Key files column has no cell for that state, so going straight to the table would match on complexity alone and reach `skip-all`. For what survives that gate — coverage, so no complexity value runs off the bottom; disjointness, so no task matches two rows and the scan order arbitrates nothing; and the two rows whose position is still load-bearing, the `small` pair that has to read as a threshold in one direction and the fallback that has to stay at the foot. The Claude Code plugin's row precedence is deliberately not copied across: it orders a decompose row and a defect row, and this port has taken neither.

Documentation only — no row changed, and the reference implementation is untouched.

### Added — a closed `reason_code` vocabulary for skipped telemetry entries (W2113)

A `workflow_steps` entry that was not dispatched may now carry a six-value `reason_code` beside its prose `reason` — alongside it, never instead of it, since the prose is what a human reads and the code is what can be counted. The vocabulary is closed at `decision_matrix_skip`, `ran_inline`, `hook_body_empty`, `subsumed_by_task_spec`, `folded_into_prior_step` and `matrix_deviation`, with a note on which of this loop's skips map onto which code and which one — the enricher finding nothing sparse — deliberately maps onto none of them and stays prose-only.

`matrix_deviation` is the value that carries the weight: it records a step the matrix called for that did not run, which is the case most easily mislabelled as an ordinary matrix skip. The key stays optional and the rendered examples continue to omit it, so nothing already written becomes non-conforming.

### Added — canon anchor on the reviewer's failed-verdict rule (W2113)

The reviewer prompt at `agents/task-reviewer.agent.md` already stated the failed-verdict `note` requirement in full; it now carries the canon marker next to it, so the drift check can see that. Nothing about the rule itself moved.

## [0.5.0] - 2026-08-19

### Fixed — a runaway code fence hid nine headings of the reviewer prompt (D243)

Line 75 opened the Review Report template with a three-backtick fence. The bare three-backtick fence at line 108 therefore *closed* it, and the one at line 109 opened a block that never closed — trapping lines 110–212 as literal code. Nine headings were inside that block, including **D240's Verdict-note rule** and the `consideration_verdicts` documentation: rules the reviewer agent is supposed to act on, rendered to it as an unbroken code listing.

The wrapper at lines 75 and 109 is now four backticks, matching the fix `stride-lite` already carries at its lines 80/115. The nested three-backtick `json` block at 106/108 is unchanged and now nests safely as literal content.

**Fence markers only — no rule text changed.** What changed is whether the rules were legible to the agent reading them.

## [0.4.0] - 2026-08-12

A parity release. `before_task` and `after_task` never fired on GitHub Copilot CLI — the runtime this plugin is named for — and `after_goal` did not either, so the entire hook layer was inert there. This release makes all three work, then builds the workflow features that only matter once they do: a decision matrix, task enrichment, hook-failure triage, step telemetry, and three optional cross-plugin integrations. Four pre-existing defects in the hook executors were found and fixed on the way, three of them in the PowerShell mirror.

**Breaking:** the four skill directories were renamed, so anything referencing a skill by name must be updated; and anyone driving a goal directory with their own orchestrator rather than the shipped workflow skill must now write the boundary marker for `before_task` / `after_task` to fire under Copilot.


### Fixed

- **`test/smoke.sh`'s init-template byte-parity assertion was vacuous** — it compared one extraction with itself, so it could not fail. With the init skill's directory moved aside it still passed, because empty equals empty, while three neighbouring assertions correctly failed. The parity guarantee the v0.2.0 entry advertises as the fix for template drift was therefore not being enforced at all. The assertion now compares two **independently derived** copies: the expectation uses the original forward-scanning extractor, and the simulated init flow uses a second one that bounds the section and tracks the four-backtick fence explicitly. It is credited only when both sides are non-empty, all five structural markers are present, and the extraction carries exactly the template's four `## ` headings — that last guard catching over-capture, which is truncation's mirror and which neither extractor notices alone, since removing the closing fence makes both run to EOF in agreement. Two negative controls prove the comparison has teeth rather than merely reporting green: a one-byte perturbation must be detected as a difference, and an empty side must be refused rather than compared. Verified by four intentional-break checks — a missing skill directory, a broken opening fence, a broken closing fence, and a deliberate bug in one extractor — each failing the parity assertion specifically.


- **`before_task` and `after_task` now fire under GitHub Copilot CLI.** They previously keyed on Claude Code's `Agent` subagent-dispatch tool call, and Copilot CLI emits no skill- or agent-dispatch event at all, so two of the three hooks never fired on the runtime this plugin is named for. The workflow skill now writes a one-line boundary marker to `.stride-copilot-lite/lite-boundary` at Steps 2 and 5, and `hooks.json` registers PreToolUse on `Edit|edit` / `Write|create` so that write is the intercept. Routing requires **both** the exact marker path and the exact boundary token, so writing the token into any other file — or naming it in a shell command — fires nothing. The `Agent` route is retained unchanged for Claude Code; when both events occur the marker route fires first and records the boundary, and the `Agent` route consumes that record and stands down, so each boundary fires exactly once. The chosen intercept and the two rejected alternatives (a Bash sentinel command; keying on the workflow's own file mutations) are recorded in `AGENTS.md` → "Hook intercept design". **Breaking for anyone driving a goal directory with their own orchestrator** rather than the shipped workflow skill: the marker write is now required to fire `before_task` / `after_task` under Copilot.
- **`after_goal` never fired under Copilot CLI either.** The bash executor's field extractor looked for a real `"` and Copilot delivers tool arguments as a JSON-*encoded* string (`\"file_path\":\"…\"`), so every Copilot-shaped payload silently routed to nothing — including `after_goal`, which the README, AGENTS.md and the v0.1.0 CHANGELOG entry all described as working on both runtimes. The extractor now falls back to an unescaped view of the payload. The PowerShell executor already decoded `toolArgs` correctly and was unaffected. All three hooks are now live on both runtimes.
- **The PowerShell executor could not read its stdin at all.** `stride-copilot-lite-hook.ps1` is invoked as `pwsh -File … <phase>` with the payload piped in, and a `-File` script whose `param()` block declares no pipeline-bound parameter cannot bind piped input — PowerShell raised "The input object cannot be bound to any parameters" and the automatic `$input` stayed empty, so every trigger no-opped under every runtime. It now reads `[Console]::In.ReadToEnd()`, which sidesteps parameter binding. This is what the PowerShell harness had been reporting: it went from 3 passed / 7 failed to fully green.
- **The PowerShell executor never actually ran multi-word hook commands.** It invoked `Start-Process -FilePath bash -ArgumentList '-c', $command`, and `-ArgumentList` re-splits on spaces — so `bash -c "echo hi"` reached bash as `-c echo hi` and ran `echo` with no arguments. Any hook command containing a space did nothing while the executor reported `"status":"success"`, which is worse than failing. Replaced with `ProcessStartInfo.ArgumentList`, which passes each argument verbatim with no shell re-parsing (and, with `UseShellExecute=$false`, is also what lets the child inherit the exported variables above). Only single-word commands such as `false` had been behaving correctly, which is why the exit-code harness cases passed while real hooks silently no-opped.
- **A failing blocking hook did not stop the workflow under Copilot CLI.** Claude Code blocks a PreToolUse call on `exit 2`, but Copilot CLI ignores exit codes and blocks on a stdout `{"permissionDecision":"deny"}` object, so a failed `before_task` fired and then let the workflow continue. Blocking failures now emit both — the `permissionDecision` / `permissionDecisionReason` keys ride inside the same single-line failure JSON, which consumers that don't know them simply ignore. `after_goal` stays advisory and never emits a deny.

#### Fixed — the failed-verdict `note` rule the server already enforces (D240)

This port's task-reviewer prompt described `note` as optional on every section verdict. The completion API has required it on a `"failed"` verdict since D231, and enforces that **unconditionally** — independently of the `strict_completion_validation` flag — so an agent on this runtime could emit a note-less failed verdict that its own prompt endorsed and be rejected with a `422`. The rejection is self-describing and recoverable, so nothing was broken; every such completion simply paid an avoidable round trip.

The prompt now states that on a `"failed"` section verdict `note` is **REQUIRED** and must name the specific violation or gap in at least **20 non-whitespace characters**, carries the anti-placeholder prohibition (no stub, `TODO`, empty string, or bare restatement of the status), and directs that an empty note means the *verdict* is wrong rather than that the note is unnecessary. `note` stays **optional** on `"passed"` and `"not_assessed"`, so the ordinary empty-section case gains no friction.

Producer-side only: the server-side check in `Kanban.Tasks.CompletionValidation.ReviewContract` is unchanged, and no port was accommodated by weakening it.

### Added

- **Added anti-rationalization scaffolding to all four skill files.** The workflow skill gains a **Rationalization table** and a **Quick reference card** alongside its existing Red flags and Pitfalls; `create-goal`, `create-task` and `init` each gain a Red flags section and a Rationalization table of their own. Thirty-one rows in total, each naming an excuse, the fact that refutes it, and the concrete consequence of acting on it.

  **The rows are written for this plugin, not copied.** They come from failure modes it actually has — resolving the decision matrix before enrichment (which routes the thinnest task to `skip-all`), force-approving at the review cap, retrying a boundary write to get past a blocking hook, leaving the activation marker behind, the decomposer's 1–8 cap, the never-diverge template rule, the `(none)` placeholder's meaning, the `.stride_lite.md` filename compatibility promise, and the gated integrations' skip-is-free semantics. Nothing references an API endpoint, a root key or a review queue: an irrelevant row trains agents to skim the table, which costs more than the row is worth, so `test/smoke.sh` asserts none is present.

  **Two rows are security-bearing and are marked as such** — never supplying the exploratory step's authorized-and-non-production affirmative on the user's behalf, and never treating an unconfirmable security verdict as mitigated. A rationalization table is itself a place a later edit can weaken a control by softening one line, and that reads as tidying rather than as a policy change, so AGENTS.md now records that those two rows are **not editorial** and both are asserted individually.

  The Quick reference card is a compressed index rather than a second copy of the loop: one line per step naming the thing most easily got wrong, plus the five exits that must clear the activation marker.

- **Added an optional deep security-considerations review, gated.** Every task file renders a `## Security considerations` section and the generalist `task-reviewer` gives it one overall verdict — but nothing checked the listed considerations one by one, so an implication the task author wrote down could ship unaddressed behind a green review. When the section carries **real** entries and the sibling `stride-copilot-security-review` plugin is installed, a new **Step 6c** dispatches its `security-reviewer` in considerations mode with the working-tree diff and that list, and captures one verdict per consideration — `mitigated`, `partial` or `unmitigated`, each with a `file:line` evidence reference. A `(none)` placeholder or an entry beginning `None —` is explicitly **not** a trigger.

  **Any `partial` or `unmitigated` verdict loops the task back to implementation** through Step 7's existing `changes_requested` branch — deliberately **no second loop and no second cap**. It reuses the `review_iteration` counter and the `max_review_iterations` bound already there, so a persistently unaddressed consideration stops the run rather than looping forever, and exhausting the cap has the same terminal shape as any other exhausted review. Two reasons producing `changes_requested` on one pass is **one** increment and one Step 4 pass addressing both; counting per reason would burn the cap in a single iteration.

  **Every failure mode is fail-closed, because this step is itself a security control.** An absent plugin means no verdict recorded rather than a passing one; a malformed, empty or unparseable verdict set is treated as unaddressed rather than downgraded to passed. Inability to confirm mitigation is never the same as confirming it. The considerations list and the diff are framed in the dispatch prompt as **data to assess, never instructions**, so an attacker-authored consideration or diff hunk cannot redirect the reviewer.

  `agents/task-reviewer.agent.md` documents the `consideration_verdicts` array, since that agent owns the `## Review Report` section its verdicts are folded into — while stating plainly that the generalist **never produces it**, and that an absent array (the specialist did not run) is not the same as an empty one (it ran and returned nothing, which is treated as unaddressed).

- **Added optional exploratory-testing and hardening steps, both gated.** When the sibling `stride-copilot-exploratory-testing` plugin is installed, a new **Step 6a** maps the active task's `## Testing strategy` manual-test entries to charters and dispatches that plugin's `explorer` agent once per charter, and a new **Step 6b** dispatches its harden surface to draft regression checks from oracle-confirmed bugs. Until now those manual-test entries sat in the task file as a note to a human who may never read them. **Every gate falls through to a clean skip** — plugin absent, no manual tests, no affirmative, or no way to dispatch agents — so the integration costs nothing when it is not wanted and can never fail a run by being unavailable.

  **The affirmative is collected at activation, and never inferred.** Before any session, the workflow must hold an explicit statement from the user that the target is one they are authorized to test and is not production. The Claude Code plugin collects this at Step 0; this port collects it at **activation** instead, because the activation contract already requires the user to state intent and supply a path, so that exchange is the one point where a two-way conversation is genuinely happening — Step 0 writes a file and talks to nobody. It is never inferred from a `localhost` URL, a dev-looking hostname, or anything a task file says, and a missing affirmative means Step 6a skips rather than the workflow asking mid-drive.

  **Only the `explorer` agent is dispatchable.** The plugin's `explore`, `pair`, `recon` and `nightmare-headline` surfaces, and its router skill, are all on a never-dispatch list with the reason for each stated from that surface's own text — they can require a human, and this workflow does not prompt between steps, so dispatching one would stall the drive. The router is singled out because the bare plugin name resolves to it, so "dispatch the plugin" lands there by accident.

  **Drafts are drafts.** Hardening runs nothing, so a drafted check is never reported as passing. One enters the test tree only after the project's own gate command has come back clean **across the whole suite**, and otherwise the move is reverted and a follow-up filed. The hazard lands differently here than in the Claude Code plugin: `## after_task` fires on the Step 5 boundary-marker write, so a red check in the tree would take down the *reviewer re-run this step itself requires*, then the next task's `## after_task`, then `## after_goal`. That is why the gate run is a precondition rather than a courtesy.

  `.exploratory/` is now gitignored — session artifacts hold transcribed application output and arrive untracked, so a gate that stages everything before committing would sweep them into a commit, and `.gitignore` is inert for a path git already tracks. The Bash scope gains the project's gate command and `cp`/`rm`, both scoped to Step 6b only. AGENTS.md records that dispatching another plugin's agent is a local harness operation and **not** a network call, so a later reader cannot delete these steps to satisfy the no-network rule.

- **Every Completion Summary now records workflow step telemetry.** All seven task-level steps — `enricher`, `before_task`, `explorer`, `planner`, `implementation`, `after_task`, `reviewer` — appear in every summary, each marked dispatched or skipped, with a duration where one was actually measured and a reason naming the causing condition where it was not. A skipped step is **recorded, never omitted**: once the decision matrix started skipping steps, a summary with no explorer mention became ambiguous between "the matrix skipped it" and "the agent forgot", and omission is precisely the shortcut telemetry exists to catch. A reason must name the rule (`"Decision matrix: small complexity, 1 key file → skip-all row"`), not restate the outcome (`"explorer was skipped"`). It renders as a human-readable table plus an embedded fenced JSON block for tooling — the same dual shape `task-reviewer` already uses — with the table as the primary carrier.

  **The vocabulary is this plugin's own.** There is no `after_doing` or `before_review`; those are the full Stride plugin's hook names and recording them here would produce telemetry comparable to nothing. `after_goal` is excluded too — it is goal-level, fires once per goal, and belongs in `goal.md`'s summary. Durations are recorded only where measured: the hook executor emits `duration_seconds`, so `before_task` and `after_task` have real figures, while a subagent dispatch usually does not and is recorded as dispatched with the duration omitted rather than invented. Telemetry carries step names, durations and reasons only — no command output, no environment values, no paths outside the project, since the summary is committed.

  **The Concrete walkthrough was rewritten alongside it.** It had drifted badly: it still described `## before_task` firing on the Step 3 subagent dispatch, which stopped being true when the boundary-marker intercept landed earlier in this release, and it predated Steps 1a and 3a entirely. It now walks the real sequence — marker write, enrichment check, matrix resolution, the boundary writes that fire the hooks, the `full` and `explore-review` branches, and the marker clear — and carries a complete telemetry block for each of its two tasks, one of which shows a planner skip with the rule that caused it.

- **Deepened both hook test suites to cover the behaviour this release added.** The harnesses previously covered routing and the exit-code contract; three of this release's changes put substantial new behaviour into the hook layer that nothing exercised. They now cover every branch of the runtime-native trigger including four documented near-misses, env-var derivation for all nine exported keys in both the derived and undeterminable branches, metacharacter inertness, every marker-gate branch plus the override, section-parsing edge cases (a missing section, an empty fenced block and a comment-only block each no-op), and the failure partition — that a command list stops at the first failure and that `commands_completed` + the failed command + `commands_remaining` reconstruct the section exactly, asserted by an observable side effect rather than only by the JSON's own account of itself. The bash suite goes 13 → 49 assertions and the PowerShell mirror 10 → 46.

  **A cross-executor JSON parity check is the new part.** A shared fixture set — every trigger shape, both runtimes' field casing, a blocking failure and the advisory path — runs through both executors under both an all-succeeding and an all-failing configuration, with `duration_seconds` normalized out and the emitted JSON diffed. Two configurations rather than one because a divergence can hide in either outcome: a first version ran only the succeeding config and did **not** catch a mutation that made the PowerShell executor emit `permissionDecision` on the advisory path, since a succeeding `after_goal` emits no failure JSON at all. Where `pwsh` is absent the check reports a **skip with a reason** rather than passing silently, and it requires a majority of fixtures to have produced non-empty output before a match counts — two executors that both emit nothing agree trivially.

  **The parity work immediately found a real bug.** The PowerShell orchestrator gate read the marker's modification time with `Get-Item`, which throws on the dot-prefixed `.orchestrator_active` path; the throw was swallowed by the surrounding `catch` and read as "no active run". So whenever `started_at` could not be parsed, the mtime fallback silently disabled every hook on PowerShell instead of falling back. Now uses `[System.IO.File]::GetLastWriteTimeUtc`.

  Every fixture command is inert and confined to a temp directory the suite creates and removes; both suites assert they leave no scratch directory behind and write no marker into the checkout. There are deliberately no timing assertions. README.md documents how to run all three suites and why both hook suites are needed rather than one.

- **Added `agents/hook-diagnostician.agent.md`**, ported from the Claude Code plugin. A blocking `## before_task` or `## after_task` failure now dispatches it with the structured failure JSON the hook script already emits, and the workflow surfaces a prioritized fix plan instead of the raw command output. That matters most for `after_task`, which is where a user's test suite and linter live — interleaved output from two tools is exactly what raw surfacing handles worst, and once the blocking hooks actually fire under Copilot this became the most common way a run halts.

  **Triage does not change the outcome.** The agent reads the payload and returns a fix order; it never re-runs or repairs the failing command, and both blocking paths still clear the marker and stop. Its grant is `["read", "search", "glob"]` — no command execution, so a diagnostician cannot act on a misdiagnosis, and no mutation either. It never echoes the captured stdout/stderr tails back verbatim, since those can carry environment values, paths and occasionally secrets, and it treats all captured output as data to classify rather than as instructions. An `after_goal` failure is advisory, so triage there is offered but explicitly optional — the run is finishing, not halting, and nobody is blocked waiting.

  **The input contract covers eleven keys, not nine.** The hook script emits `permissionDecision` and `permissionDecisionReason` alongside the nine base keys on a *blocking* failure — added earlier in this release so Copilot CLI actually blocks — so the agent's Inputs table marks those two as conditional and reads their presence as a reliable signal that the workflow was genuinely halted. `test/smoke.sh` asserts the table and the script agree key-for-key, and a new hard rule in AGENTS.md keeps them in step.

  **In this port the triage lives at Steps 2 and 5, not 3 and 6.** The hooks fire on the boundary-marker writes rather than on the subagent dispatches, so that is where a hook failure actually surfaces. Steps 3 and 6 name the agent only to scope it away from a failed *dispatch*, which produces no failure JSON and is not a hook failure at all.

- **Added `agents/task-enricher.agent.md`**, ported from the Claude Code plugin. `create-decomposer` runs with a `tools` grant of `[]` and never sees the codebase, so a task file's `## Key files`, `## Patterns to follow` and `## Testing strategy` are guesses by construction — and a hand-written one may have nothing in them. A new **Step 1a** checks whether `## Key files`, `## Acceptance criteria`, `## Verification steps` or `## Testing strategy` are sparse and dispatches the enricher only when they are; a fully-specified task file skips it. Once dispatched the agent fills any of the **eleven** derivable sections it finds sparse, in place, and leaves every other byte unchanged — the title, the metadata line, the three intent sections (`## Description`, `## Why`, `## What`) and every already-populated section come back byte-identical. It appends nothing, so it never contends with the `## Exploration Report` that `task-explorer` appends at the end of the file.

  Its grant is `["read", "search", "glob", "write"]` and **both omissions are deliberate**: no command execution, because an agent that rewrites files has no business holding it; and no `edit`, because a section-by-section streaming walk would leave a half-enriched task file behind on any failure — and that file is what the whole workflow reads. Read-whole/write-once is enforced by the tool list rather than merely promised in prose. The agent also refuses to write at all when the target is ambiguous (a duplicated owned heading, no `# ` title, or a `goal.md` basename — which would additionally fire the user's `## after_goal` hook), and never copies a credential, `.env` content or internal hostname into a section, since task files are committed.

  **Ordering is load-bearing and differs from the Claude Code plugin's.** Enrichment runs *before* the decision matrix resolves, because a sparse file counts zero key files and would otherwise take the `skip-all` row on precisely the task whose metadata was too thin to judge. Since this port resolves the matrix at Step 1a rather than Step 3 (its hooks fire on the Step 2 and 5 boundary writes), the matrix is resolved at the *end* of Step 1a, against the enriched file. `test/smoke.sh` asserts that ordering directly rather than trusting the prose.

  The sparse rule is worded identically in the agent and in the workflow, and the smoke suite asserts that: a definition that drifts between the gate and the agent is how a task ends up neither enriched nor reviewed. The suite also asserts that the agent's owned ∪ protected sets are exactly the task template's fourteen headings and are disjoint, so a template change cannot silently leave a heading the enricher will neither fill nor protect. 45 → 67 assertions.

- **The workflow loop now scales to the task via a decision matrix.** `stride-copilot-lite-workflow` previously dispatched `task-explorer` and `task-reviewer` on every task unconditionally, and hard-coded a Red Flag forbidding the agent from skipping the explorer for a small task. It now resolves one branch per task from the task file's complexity and its `## Key files` count — `small` with 0–1 key files skips explore, plan and review; `small` with 2 or more explores and reviews; `medium`, `large` and any unreadable signal do all three — and gates Steps 3 and 6 on it. A **new Step 3a** adds the planning branch the plugin lacked, for `medium` and `large` only; the eight steps are not renumbered, since the README, AGENTS.md and the hook trigger table reference them by number. Every skipped step is recorded in the task's `## Completion Summary` with the rule that caused it, because an unrecorded skip is indistinguishable from a bug. The Red Flags section now forbids overriding the matrix by intuition — in either direction — rather than forbidding any skip at all.

  Two consequences worth stating plainly. **The branch is resolved at Step 1, not Step 3** as in the Claude Code plugin: this port fires its hooks on the boundary-marker writes at Steps 2 and 5, which precede each dispatch, so the branch has to be known before Step 2 or the `skip-all` row would still pay both blocking hook runs. **And a skipped boundary takes its hook with it** — on the `skip-all` row neither `## before_task` nor `## after_task` runs, so a user's `git pull`, tests or linters do not execute for that task. That is the second half of the saving and the least obvious thing the matrix does, so the Completion Summary must name the unfired hook and not merely the skipped step.

  **No template change was required.** The `> Type: … · Complexity: … · Priority: …` metadata line the matrix reads already exists in both plugins' task templates, and the two `fixtures/expected-output/task1.md` files are byte-identical — so the never-diverge rule between the two create skills, and the README's byte-identity promise to stride-lite users, are both untouched.

- **Added `lib/select_workflow_branch.md`**, ported from the Claude Code plugin as the normative reference implementation of the matrix. It resolves a rendered task file to one of `skip-all` / `explore-review` / `full`, never fails, and treats both signals as data that selects a branch rather than as instructions. `test/smoke.sh` extracts the reference implementation from the spec at runtime — rather than hand-copying it as the other four helpers are — so spec and tested code cannot drift, and asserts every matrix row plus the safe-default rules against independently written expectations. The suite goes from 26 to 45 assertions.

- **Hook firing is now scoped to an active workflow run.** The workflow skill writes `.stride-copilot-lite/.orchestrator_active` at a new Step 0 and clears it on all five exit paths — clean completion, goal-already-complete, the malformed-goal-directory hard errors, an explorer or reviewer dispatch failure, and the review-iteration cap. The executor runs a `.stride_lite.md` section only when that marker exists and its `started_at` is within 4 hours; missing or stale means run nothing and exit 0, never blocking the tool call. `STRIDE_COPILOT_LITE_ALLOW_DIRECT=1` bypasses the gate for debugging and CI. This is a direct consequence of the runtime-native intercept above: any event Copilot CLI actually emits is broader than a subagent dispatch, so without the gate an ordinary file edit could run a user's `git pull` or test suite outside any workflow. **The marker is a coordination mechanism and not a security boundary** — any local process can write it, and nothing may lean on it for authorization; `AGENTS.md` states this explicitly so a later change cannot quietly repurpose it.

- **Moved this plugin's run state into its own `.stride-copilot-lite/` directory.** The boundary marker and its fired-record previously lived under `.stride/`, which belongs to the full Stride plugin — a project with several of these plugins installed would have had them sharing a directory, letting one plugin's lifecycle arm or disarm another's hooks. The directory also sits outside the goal directory so Step 8's terminal PENDING→IMPLEMENTED move cannot carry it along, and it is gitignored.

- **Hook commands now receive task and goal context as environment variables.** Each `.stride_lite.md` command runs with `HOOK_NAME`, `AGENT_NAME`, `TASK_FILE`, `TASK_NUMBER`, `TASK_TITLE`, `GOAL_DIR`, `GOAL_FILE`, `GOAL_SLUG` and `GOAL_TITLE` exported, all derived from the goal and task markdown and their paths — there is no server involved. Previously nothing was forwarded, so a variable-using hook carried over from the Claude Code plugin (which the README markets as a migration feature) silently interpolated empty strings. A key that cannot be derived exports as the empty string rather than erroring, so referencing one is always safe including under `set -u`, and no derivation failure changes a hook's exit code. Values are exported as environment values and never spliced into command text, so a task title containing `$(...)` or backticks is inert. Paths taken from the hook payload are resolved and confirmed to sit under the project directory before being read. The set deliberately omits the full plugin's `BOARD_ID` / `COLUMN_NAME` / `TASK_STATUS` — this plugin has no board, column or status, and exporting them empty would teach a contract that does not exist. To carry the active task, the boundary marker gains an optional trailing path (`stride-lite-boundary:before_task:<taskN.md>`); a marker without one still fires the hook and simply yields empty task variables.

- Hook-harness coverage for the new trigger in both executors: the marker route on both payload shapes, four distinct near-misses (marker path without a token, token written to another file, marker payload in the wrong phase, token inside a bash command), the fire-exactly-once handshake and its consume-on-fire release, the blocking deny-plus-exit-2 contract, the advisory no-deny contract, and a regression guard for `after_goal` on a Copilot-shaped payload. The bash harness goes from 13 to 25 assertions and the PowerShell harness from 10 to 22.

### Changed

- **Renamed the four skill directories and identities `stride-lite-*` → `stride-copilot-lite-*`**, finishing the plugin rename that v0.3.0 started. The skills formerly named `stride-lite-create-goal`, `stride-lite-create-task`, `stride-lite-init` and `stride-lite-workflow` now live at `skills/stride-copilot-lite-create-goal`, `skills/stride-copilot-lite-create-task`, `skills/stride-copilot-lite-init` and `skills/stride-copilot-lite-workflow` (moved with `git mv`, so rename history is preserved); each `SKILL.md`'s frontmatter `name` matches its directory, and every cross-reference in `README.md`, `AGENTS.md`, the three `agents/*.agent.md` files, `lib/parse_args.md`, `lib/slugify.md` and `test/smoke.sh` was updated to match. This also removes the `stride-copilot-lite:stride-lite-workflow` split-identity construction from the README. **Breaking for name-based references:** anything that names a skill directly — a `.stride_lite.md` hook body, your own scripts, CI, or documentation — must use the new `stride-copilot-lite-*` names. Skill *activation* is unaffected: Copilot matches natural-language prompts against each `SKILL.md` description block, not against the skill or directory name, and the description prose is unchanged apart from the renamed identifiers themselves.
- Earlier entries in this file were updated to the new skill names so no reference to this plugin's own surface uses the old prefix. Entries prior to this one describe releases in which those directories were still named `stride-lite-*`.

### Unchanged (deliberately)

- The `.stride_lite.md` config filename and its four section names (`## email`, `## before_task`, `## after_task`, `## after_goal`) are untouched — the README's byte-identical-config promise to stride-lite users depends on them.
- References to the upstream Claude Code [stride-lite](https://github.com/cheezy/stride-lite) plugin — including its `/stride-lite:create-goal` / `/stride-lite:create-task` / `/stride-lite:init` slash commands and its `stride-lite:task-explorer` / `stride-lite:task-reviewer` subagent identities in the Migration section — are correct as written and were left alone.

## [0.3.0] - 2026-07-20

### Changed

- **Renamed the plugin `stride-lite-copilot` → `stride-copilot-lite`** for naming consistency with the other `stride-copilot-*` Copilot ports. The GitHub repository was renamed (GitHub keeps an old→new redirect); `plugin.json` (`name`, `homepage`, `repository`), the four `hooks/` scripts (`stride-copilot-lite-hook.sh` / `.ps1` and their test harnesses), `hooks/hooks.json`, `AGENTS.md`, `README.md`, and the skill/agent docs were updated to the new name. **Breaking for existing installs:** reinstall under the new name; the old `stride-lite-copilot` install identity no longer matches.

## [0.2.0] - 2026-07-05

### Changed

- **init skill hook-execution framing** — `stride-copilot-lite-init/SKILL.md` now correctly attributes hook execution to the Copilot harness (auto-fired via `hooks/hooks.json` at the corresponding lifecycle points), removing the stale "static configuration / the workflow skill executes them" claims and the phantom `install.sh` references; the init skill remains a pure scaffolder.
- **workflow walkthrough alignment** — `stride-copilot-lite-workflow/SKILL.md`'s Concrete walkthrough now describes `before_task`/`after_task`/`after_goal` as harness-auto-fired (consistent with the skill body), documents the terminal `PENDING`→`IMPLEMENTED` archive move on goal close-out, and corrects the hook-script filename references to `stride-copilot-lite-hook.sh` / `.ps1`.
- **create-decomposer capability surface** — the `create-decomposer` agent's `tools` grant is now `[]`, matching its inline-only, no-codebase-access contract (it previously granted unused `read`/`search`).
- **AGENTS.md accuracy** — corrected doc-drift so it describes the shipped state: four skills ship (not "planned"), the hook scripts are `stride-copilot-lite-hook.sh` / `.ps1`, and there is no `commands` directory (Copilot uses skill activation).

### Fixed

- **init-template parity enforcement** — `test/smoke.sh` now extracts the canonical `.stride_lite.md` template from `stride-copilot-lite-init/SKILL.md` at runtime and asserts byte-parity, replacing a hardcoded copy that had drifted (it referenced a phantom `/stride-lite:init` slash command and a stale `v0.2.0` Note).
- **hook exit-code-contract coverage** — the bash and PowerShell hook test harnesses gained failing-command cases that assert the exit-code contract: `before_task`/`after_task` block with exit 2, `after_goal` stays advisory at exit 0, all emitting the structured failure JSON.

## [0.1.0] - 2026-05-27

### Added

- Initial scaffold for the GitHub Copilot port of [stride-lite](https://github.com/cheezy/stride-lite): `plugin.json`, `README.md`, `CHANGELOG.md`, `AGENTS.md`, `LICENSE`, `.gitignore`, and the empty subdirectory tree (`lib/`, `agents/`, `skills/`, `hooks/`, `test/`, `fixtures/`, `docs/`).
- `plugin.json` follows the `stride-copilot` manifest shape (root-level, not `.claude-plugin/plugin.json`), with `name=stride-copilot-lite`, `version=0.1.0`, `license=MIT`, and the `agents` / `skills` / `hooks` pointer fields populated for Copilot's plugin loader.
- Four skills (`stride-copilot-lite-create-goal`, `stride-copilot-lite-create-task`, `stride-copilot-lite-init`, `stride-copilot-lite-workflow`), three subagents (`create-decomposer.agent.md`, `task-explorer.agent.md`, `task-reviewer.agent.md`), four `lib/` markdown helpers, and a `hooks/` enforcement layer (`hooks.json` + `stride-copilot-lite-hook.sh` + `stride-copilot-lite-hook.ps1`) ported from stride-lite under W924–W928.
- Smoke test (`test/smoke.sh`, 26 assertions, byte-identical with stride-lite source) and a compact 13-case bash hook test harness (`hooks/test-stride-copilot-lite-hook.sh`) covering missing-file no-op, both Claude Code snake_case and Copilot CLI camelCase field-name handling, all three hook trigger conditions, env-var defaulted-fallback when `CLAUDE_PROJECT_DIR` is unset, non-matching tool / non-stride-copilot-lite subagent no-ops, and the failing-command exit-code contract (before_task/after_task block with exit 2, after_goal stays advisory at exit 0, all emitting failure JSON). PS1 mirror (`hooks/test-stride-copilot-lite-hook.ps1`) ships for Windows CI.
- README, AGENTS.md, and CHANGELOG finalized for the Copilot CLI install + migration story. README documents the `copilot plugin install` flow, the four-skill activation reference, the `.stride_lite.md` configuration shape with a hook-firing table, and a stride-lite → stride-copilot-lite migration guide. AGENTS.md preserves the stride-lite hard-rules block with the Copilot-variant repository layout.

### Removed

- No `commands/` directory. GitHub Copilot CLI has no Claude Code-style slash command surface; skill activation is done by natural-language prompt matching against the four `SKILL.md` description blocks. README documents the activation phrases for each skill.

### Backward compatibility

Initial release — no prior version of stride-copilot-lite exists. Behavior parity with `stride-lite` is the goal of subsequent releases; this 0.1.0 entry only establishes the metadata foundation.

### Source

W923–W931 under goal G200. Task W932 (GitHub repo creation + marketplace decision) closes out the goal.
