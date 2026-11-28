# Release Notes

## v1.2.3
GH#1337 — run the dedup-and-merge step instead of silently not running it, and close the v1.2.1 hold.

The step named `skill: dedup-and-merge` with `step_type: local.transform`, which is not a step type the engine can execute, so it reached no handler and was spent as an LLM step with nothing written to send. It is now a real content step: `prompt: dedup-and-merge`, with the collection wired explicitly as `bindings: source_items` from `Insight Extraction` — the step the workflow body names as compiling the findings — rather than taken from an arbitrary parallel sibling. Dependency pin 1.0.3 -> 1.0.5, checksum resolved against the live Hub rather than transcribed.

THE HOLD THIS CLOSES, and what satisfied it. v1.2.1 recorded a deliberate source-ahead hold whose condition was precise: "1 bucket-2 error that positional data flow cannot express (`dedup-and-merge` is a `local.transform` as parallel member 2, so its input is an arbitrary sibling)". The condition was never "a local.transform exists" — it was that the input could not be NAMED. Two published dependency versions satisfied it: `_shared/dedup-and-merge@1.0.4` added the prompt the skill never had (GH#1011), so the step had something to run; and @1.0.5 made `source_items` required and revoked `default_from_previous` (GH#1100), so the collection must be and can be bound explicitly. This package pinned 1.0.3 — from before the prompt existed — which is why the step stayed unexpressible.

AND THE DETERMINISTIC READING WAS CHECKED BEFORE COMMITTING TO THIS ONE. `local.merge` exists as an engine step type and the name invites the assumption; it takes `from_steps`, an array of prior step TITLES, and concatenates their outputs — no deduplication, and the wrong input shape for a single collection. The `dedup-merge` builtin deduplicates records by a KEY, which cannot see the semantic duplicates this skill exists to merge. The prompt records that reasoning above its own body. So the content step is the right fix, not the convenient one.

## v1.2.2
GH#1143 — remove 1 `default_from_previous` declaration. K-073 revoked the key, and the consumer wave has since bound every slot that carried it, so the fallback can no longer fire: the declaration was inert.

Measured before deleting rather than after: each of the 41 slots across the catalogue was resolved against **every** invocation, not just its carrier's own workflow, and all 41 were bound by every consumer. Nothing here changes behaviour — the fallback had no path to execution.

Removed: `interview-guide-builder.research_plan`.

## v1.2.1
GH#1100 wave B — run the PII masking step instead of silently not running it.

The step named `skill: pii-masking` with `step_type: local.transform`, which is not a step type the engine can execute, and the shared bundle shipped no prompt to run — so the masking stage reached no handler. `_shared/pii-masking@1.0.4` now ships the prompt (GH#1100 bucket 1), so the step becomes a real content step: `prompt: pii-masking`, and the content to mask is wired explicitly with `bindings: source` from `Data Analysis` rather than read positionally. Dependency pin 1.0.1 → 1.0.4, checksum resolved against live Hub rather than transcribed.

**Not published at this version.** The package still carries 1 bucket-2 error that positional data flow cannot express (`dedup-and-merge` is a `local.transform` as parallel member 2, so its input is an arbitrary sibling), so it ships with the GH#1100 migration wave. This version is a deliberate source-ahead hold — the same shape GH#1104 recorded for `revision-strategy-flow` — not undetected drift.

## v1.2.0
GH#863 (K-045 intent/output-mismatch) — wire the two previously-uninvoked instrument prompts into the pipeline so it now delivers the interview guide and survey questions it promises. Added execution steps `interview-guide-design` (interview-guide-builder) and `survey-question-design` (survey-question-writer), each derived from the research plan and sequenced after Survey Design, before the insight report. Added two backing skills (Interview Guide Design, Survey Question Design) so the `from_step` bindings resolve. Converted positional/title prompt refs to explicit `context_params` bindings (interview-guide-builder, survey-question-writer, insight-report-prompt). Re-pinned polish-language to 1.0.6 and bound language-polish `source` ← Insight Extraction. Skills 3→5, total 14→16.

## v1.1.29
GH#845 — republish with American English (en-US) content, completing the source-only GH#805 flip that never reached the Hub. Copy only — no functional or behaviour change.

## v1.1.28
GH#745 — declare per-step `output: {name, type}` on every execution step (interview_synthesis/text, research_plan/text, insights/text, analysis/text, masked_data/text, polished_report/text, evidence_report/text, merged_findings/text). Lights up the #744 rich flow-map. Content-only; no bindings or logic changes.

## v1.1.27
GH#645 Row 3b — migrate to K-037 dep-referenced schema. Strip 9 inline shared-content files and declare 9 hub-shared deps (UUID id + slug name + version + checksum from `gen-dep-checksums.mjs`). Closes pre-Step-3 inline-vendoring for this bundle.

## v1.1.26
Wave 2: re-signed with canonical engine signing pipeline.

## v1.1.25
Tags migrated inline into manifest (GH#586). tags.yaml retired.

## v1.1.24
Bundle re-signed with canonical engine signing pipeline (Wave 2 migration).

## v1.1.23
Signature fix — RELEASE_NOTES.md now included in integrity checksum.

## v1.1.22
Initial catalog release with full structural and content-quality validation. All scanner checks pass.
