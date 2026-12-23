# whales2human PR checklist (fork only)

Read the canonical repository's current [AGENTS.md](https://github.com/DenisSergeevitch/whales2human/blob/main/AGENTS.md) and its autoresearch skill before using this checklist. Those are the project rules; this file records our submission workflow. Do **not** base a research branch on this branch or include this file in an upstream PR.

Use the canonical [pull request template](https://github.com/DenisSergeevitch/whales2human/blob/main/.github/pull_request_template.md) for the actual PR body. State one claim or correction, the track ID and parent, accountable owner and collaborators, the agent or model and its independent check, the requested decision, and one sentence that the evidence supports. Link the plan and note exploratory changes after seeing outcomes; mark template items that do not apply rather than inventing evidence.

1. Fetch DenisSergeevitch/whales2human main, check relevant PRs for overlapping work, and branch from upstream main. For an existing PR, keep its existing branch and number, preserve the original plan commits, and update it by fast-forward.
2. Before evaluating outcomes, commit the question, measurable prediction, eligible inputs, independent unit, comparison and failure condition. If outcomes are already known, label the work exploratory. Separate the caller's signal from previous activity, the recipient's action and simple timing alternatives.
3. Include a small replay, precise input revisions and SHA-256 checksums, expected outputs, independent verification, null and failed results. Do not copy raw data, recordings, private contact details or credentials. Verify new commit author and committer use the GitHub noreply address; publicly attribute the work to @Grisha-Pochuev and credit the original researchers.
4. In the actual PR, update DISCOVERY_REVIEWS.md, LOG.md and SOURCES.md with the real PR number and a decision supported by evidence. Preserve previous entries. Edit the README discovery table only when substantive evidence adds, qualifies, corrects or withdraws a finding; put dated review notes and no-change verdicts in DISCOVERY_REVIEWS.md. Preserve old replay instructions when adding new ones.
5. Immediately before updating GitHub, fetch current upstream main again. Reconcile documentation conflicts by starting from upstream and preserving both sides' records, credits and commands. Never simply choose the PR side. Run the exact published commands from a clean checkout after the last edit; check the diff for unexpected files and ensure it contains only this PR's work.
   When main advances during review, fetch it again and verify the three-dot diff does not remove other contributors' entries. In `theories/failed/README.md`, add a retired test as a row in the existing table, not a note below the footer.
6. Push just the topic branch to the personal fork. Open or update the one agreed PR against DenisSergeevitch/whales2human:main, verify its actual head and conflict status, and request another review when correcting a maintainer review. Never merge upstream yourself.

## Conflict-resistant submissions

- Keep the plan, code, results and replay in the dedicated run directory while researching. Add only the required shared ledger entries at submission, after fetching current upstream main. Preserve each file's indexing and table conventions and use the actual PR number.
- On a documentation conflict, begin with the complete current upstream document and add the PR's entry exactly once in the appropriate section. Compare against upstream for lost records and compare analysis files against the already reviewed head for byte-for-byte equality.
- After updating the same topic branch, verify the exact PR head and GitHub's conflict status. Do not start a resync loop simply because main moved. Scientific verification, mergeability and an actual merge are different states.

Examples: [#223](https://github.com/DenisSergeevitch/whales2human/pull/223) preserves the failed Pacific transfer in the finding while moving only the dated review. [#323](https://github.com/DenisSergeevitch/whales2human/pull/323) preserves earlier reviews and the "One more mark" replay alongside new evidence. Meeting the checklist helps review; it does not guarantee acceptance.

### Three-base replay: insert records, don't replace ledgers

The [#544 preparation](https://github.com/DenisSergeevitch/whales2human/pull/544) tested the same contribution across three actual upstream base pairs. A plain textual merge conflicted in four shared files: `LOG.md`, `SOURCES.md`, `DISCOVERY_REVIEWS.md` and `experiments/README.md`. Taking the fresh upstream files first and inserting only the contribution's records once preserved every upstream line. A second application produced no changes.

If main advances after numbering, keep both histories and preserve any later scientific or reviewer edits; stop for a manual comparison if an existing entry differs. Before asking for review, compare the numbered PR's diff to fresh main, verify zero unintended deletions, and confirm the scientific files are byte-identical to the replayed package. This is a tested conflict recovery method, not maintainer acceptance or a guarantee against future changes.

### When main moves during the draft-to-ready handoff

- Separate the verified experiment from submission. Preserve its file hashes and plan history; only integrate the numbered ledger and index additions onto a newly fetched upstream main. Compare against that main for lost lines, and against the checked head for unchanged experiment and theory files. Keep the same fork branch and PR number; no force-push.
- Check upstream main again immediately before transport. After transport, verify the exact remote head, compare against the actual current main, and wait for GitHub to finish calculating mergeability. While a merge batch is still changing main, keep the PR in draft. If a verified repair is overtaken, stop repeated pushes and retry after the current batch rather than creating another PR or declaring it clean. Mark ready only after the final numbered head is both verified and conflict-free. A GitHub push notification is not a reviewer request.

### Group evidence, not different review tracks

Use one PR for all reproducible evidence that answers the **same question**, including negative or contradictory evidence. Already-open PRs about different questions retain their original number, branch, review history and exact analysis. Cross-link truly related tracks rather than replacing them with an umbrella PR or re-submitting merged work. Prioritize a technical reviewer request on verified science over unreviewed additions. When a source ID already exists for the same release, reuse its canonical heading and add only a use-log row instead of a second source entry.

## Pin version-checked replay inputs

- If a replay checks the checksum of a shared upstream script, extract that script from its full Git commit ID in the documented commands. Do not point to the moving working-tree path. Verify the bytes at the pinned revision before pushing.
- When the matching rule breaks ties by workbook order, compare exact integer distances where possible. Test tied references explicitly rather than relying on floating-point comparisons.

## Before submitting measurements

- Test that an independent reviewer can get each decisive input from the publisher or authorized archive. Record the stable link, version, checksum and usage terms. A byte-matching third-party copy is not a substitute for a legitimate review source. Do not repost recordings or figures to remove a blocker.
- Distinguish three checks: arithmetic from our exported numbers, independent reproduction from the original inputs, and replication on new observations. Mark each separately. If original access is unverified, submit a proposal with the exploratory result, test and evidence that would change it; do not present it as a verified finding or raise the progress bar.

## Report the complete control, not the most striking examples

- Before marking a research PR ready, include every prespecified control count alongside the observed value, even if most favor the original result. Report denominators, missing comparisons, the typical value, direction and any periodicity or other structure that could concentrate apparent exceptions. For [T-2109](https://github.com/DenisSergeevitch/whales2human/pull/2109), twelve of fourteen clock shifts reduced overlap and two near one/two repeat intervals increased it; the control is mixed, not a blanket failure of real timing. Assert all counts in replay, not just selected offsets. Put the next test and the result that would count against it in the current theory page.
- When the protected import workflow requires the existing branch's original upstream base, do not bypass that guard. Build a fast-forward incremental commit from the existing verified head: insert our ledger/index rows at stable unchanged anchors, then test a three-way merge against the fresh canonical main and prove that every upstream line is preserved. If the merge is not clean, retain the patch and resolve the conflict deliberately. Confirm exact remote blob SHAs, no private email, and actual mergeability before marking ready.
