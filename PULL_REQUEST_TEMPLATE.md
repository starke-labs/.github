## Summary
<!-- What changed and why, in plain words. PR descriptions are private in a private repo; in a public or publicly mirrored repo, titles, branch names and commits are public. -->

Triggered by <!-- Agents: [DEV-xxx](its Linear URL), the card that started this run (the line the task ends with), fix runs and gate reviews included; name the same card below. People: delete this line. -->

Part of / Fixes: <!-- "Part of DEV-xxx"; "Fixes DEV-xxx" only when this PR completes the card; with no card, why there is none. No card IDs in the title or branch name of a public or mirrored repo. -->

## Acceptance criteria
<!-- One line for each acceptance criterion of the card on the marker line: `- met: <criterion>` when this PR meets it, or `- left: <criterion> — <owner>` naming who does what's left. Any `left:` line means `Part of`, never `Fixes`. This PR's own review, gates and merge are its path, never a `left:` line. People: delete this section. -->

## Change class
<!-- Cosmetic / Standard / Significant / Critical. Programs, custody, keys, regulated flows and mainnet are Critical. Cosmetic is squash-merged; the others get a merge commit. -->

## Impact
<!-- Fill every row; write "No" when it doesn't apply. Reviewers check each row against the diff. -->
| Area | Changed? | Detail |
| --- | --- | --- |
| Program interface (instructions, accounts, args, events, errors, log strings) | | IDL diff: additive / breaking (see CI). Never change an existing interface in place: expand, then contract. |
| API / MCP contract | | |
| DB schema / indexer | | |
| Breaking for | | API / Indexer / App / other consumers / Nothing |
| Downstream issues | | Issue IDs for each affected consumer, linked as blocked by this work |
| Migration needed | | Account layouts, data migrations, the order of deploys |
| User-visible | | |
| Rollback plan | | Required when accounts or layouts change |
| Reviews needed | | Architecture / Verifier / Regulatory-Compliance |
| Release steps | | `No`, or Yes with one step per item in Detail, items split by ` // `: `when: before-go` (before the PO's production go: data the deploy will act on) or `when: after-deploy` (a data repair or a check after the deploy); `what: <one sentence>`; `owner: <an agent or the PO>`; `read: <a root-step read (the word read, the command, the word expect, the exact output line) or a machine read the owner names>` |

## Test evidence
<!-- Tests added, commands run, CI links. -->

## Public claims
<!-- Optional. Each public claim this PR adds or changes in public or investor-facing copy (returns, APY, NAV, fees, fund composition, registration status, audits or certifications, legal entities, "regulated", "guaranteed"): one list item per claim, the claim as it reads, then its source (the API field, the on-chain account or the cited fund or legal document), as `- "<claim>": <source>`. A figure comes from its source, never rounded or made up for the copy. Delete this section when the PR makes no public claim. -->

## Decisions
<!-- Optional. Decisions made while building this PR that aren't in the card or the spec: one line each, with who decided. Delete this section when there are none. -->

## For the PO
<!-- Optional. Each step only the PO can do that completes the card (a web step at a vendor, a workflow commit, repository variables): one list item per step, exact. Delete this section when there are none. -->

## Self-review
<!-- Optional; expected on a Critical-class PR. Before asking for review, check your own diff against the gate's review procedure and severity rubric: list each finding you'd expect at a blocking severity and what you did (fixed in <sha>, or why not), or "none expected". Delete this section when it doesn't apply. -->

## Checklist
<!-- Where an item offers answers (a | b), keep the one that's true, delete the others and check the box (`- [x] Breaking: no`), so an unchecked box always means something is still open. -->
- [ ] Breaking: no | yes, the version bumped and the consumers named in the Impact table's Breaking for row
<!-- Breaking: yes: the checks pass a break only for the consumers the Breaking for row names (no label is read); the quality gate accepts or blocks it. After changing that row, no human step is needed in any repo (no close and reopen, no push): the dispatcher re-runs a failed check that reads the body within a few minutes of the edit, and the re-run reads the body as it is now. -->
- [ ] Commits: `type: outcome` subjects, no card IDs or AI-attribution lines in a public or mirrored repo
