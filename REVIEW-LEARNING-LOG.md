# Maintainer review journal (fork only)

This records verified review outcomes from Denis Shiryaev. Do not copy this branch into upstream changes or treat a request for changes as an acceptance.

| Upstream PR | What the maintainer asked for | What we learned |
| --- | --- | --- |
| [#223](https://github.com/DenisSergeevitch/whales2human/pull/223) | Keep the distinction between an advance warning and a trigger at the last click, retain the failed Pacific transfer, and move only the dated review to DISCOVERY_REVIEWS.md. Preserve earlier records and credits when reconciling shared files. | Separate a substantive qualification from the dated review. A failed transfer belongs in the finding itself. |
| [#323](https://github.com/DenisSergeevitch/whales2human/pull/323) | Reconcile shared records with upstream, keeping earlier reviews (#19 and #26) and the existing One more mark replay. Keep the decision and evidence for this PR. | Never resolve a documentation conflict by replacing the canonical ledger. After replaying, verify the recorded invocation still runs. |

Both were returned for changes. Record a later acceptance or merge only when GitHub confirms it. For each new entry, link the exact PR, distinguish the requested adjustment from scientific disagreement, and note the verified resolution.

## 2026-12-21: follow-up review on #223

Denis confirmed that the dated review was correctly moved, the README still contained the substantive finding, and his reproduced science had not changed. The new blocker was documentation conflicts after upstream main advanced. He asked for both sets of records and replay sections to survive, and for the retired-test link to sit in the existing table instead of after its footer. We refreshed the branch against upstream and checked that none of the four shared files removed an upstream line. This second update does not imply acceptance.

## 2026-12-21: follow-up review on #323

[Denis reproduced the science](https://github.com/DenisSergeevitch/whales2human/pull/323#pullrequestreview-6433663309); only conflicts in the three shared documents remained. We took current upstream verbatim in all three, appended our entry once, and verified the analysis and report were byte-identical to the reviewed revision. [The follow-up](https://github.com/DenisSergeevitch/whales2human/pull/323#issuecomment-7898384003) records that check. GitHub reported mergeable after the fix; no merge was claimed.

## 2026-12-22: #323 merged

[GitHub records #323 as merged](https://github.com/DenisSergeevitch/whales2human/pull/323) at 01:38:21 UTC, from head `fbfdc0171104033c53e7f603b3cb153d60e4a6a8`. The maintainer had independently reproduced the results; the later review steps concerned preserving upstream records. Log acceptance only after the actual merged state, not on review approval or a conflict-free snapshot. No further updates to this PR are needed.

In [his final approval](https://github.com/DenisSergeevitch/whales2human/pull/323#pullrequestreview-6451578928), the maintainer independently replayed the pinned analysis again. He reconciled four newly conflicting shared documents himself by preserving both sets of records. The approval explicitly reports separate scanner checks on the reviewed and merged trees. One example of maintainer-side resolution is not standing permission to leave conflicts unresolved or to presume review acceptance.

## 2026-12-22 · PR #444 · accepted

[Maintainer review](https://github.com/DenisSergeevitch/whales2human/pull/444#pullrequestreview-6453086980) independently reproduced the primary sonar-prefix result and preserved the entries from both sides. The optional held-date click-three counts differed by one in each group under exact tie handling (750 and 32 instead of 751 and 33). The maintainer marked this nonblocking; do not change already merged results in response to that note alone. The full five-click result applies only to the stricter tested rule.

## 2026-12-22 · PR #223 · stable replay documentation

[Maintainer note](https://github.com/DenisSergeevitch/whales2human/pull/223#issuecomment-7936996327): main's `closing.py` had changed and the replay deliberately rejected that version. Updated the existing PR to read the original revision with `git show`. Verified its checksum; unchanged scripts and results.

## 2026-12-23: Watkins input access and independent verification

In [#1311](https://github.com/DenisSergeevitch/whales2human/pull/1311#pullrequestreview-6471742927), the maintainer reproduced 27 comparison values from our 57 summary rows. This does not independently verify timing measured from audio. The archive mirror was not acceptable as a review input, and a working official copy of 7200900F was not verified. Recast the result as a proposal for an independent recording-and-chart remeasurement, with numeric outputs retained and no raw media uploaded. A proposal or an arithmetic check is not an acceptance or merge.

## 2026-12-23: #1311 merged as an open proposal

[The final owner review](https://github.com/DenisSergeevitch/whales2human/pull/1311#pullrequestreview-6472078516) accepted the narrowed wording and reviewed the same plan, code, and numbers. [GitHub records the merge](https://github.com/DenisSergeevitch/whales2human/pull/1311) at 02:16:42 UTC. The arithmetic replay included 27 comparisons and six abstentions; the audio measurements remain exploratory. If a source cannot be independently checked, state that limitation both in the run report and on the result page, put blinded remeasurement using an authorized original first, and do not register a discovery. The maintainer preserved both sides of the shared-file conflicts at merge; still check conflicts before submitting future work.
