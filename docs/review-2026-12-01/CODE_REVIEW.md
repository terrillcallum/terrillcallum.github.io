# terrillcallum.github.io: code review

Date: 1 December 2026 · repository: `terrillcallum/terrillcallum.github.io` · base: `main` · snapshot: [`d9ef3e511b29f499113595fde70bbbbbfdf361d0`](https://github.com/terrillcallum/terrillcallum.github.io/commit/d9ef3e511b29f499113595fde70bbbbbfdf361d0).

## Code review scope

Repository-wide source/configuration/documentation inventory, syntax checks described below, and manual static examination of the entry points and risk areas cited in this report. The snapshot has 7 tracked files and 2 first-party source-like files. This is a broad static review, not a claim that every execution path has been exhaustively audited.

Manually examined anchors:

- [FollowingEyes.html](https://github.com/terrillcallum/terrillcallum.github.io/blob/d9ef3e511b29f499113595fde70bbbbbfdf361d0/FollowingEyes.html)
- [OmniCar.html](https://github.com/terrillcallum/terrillcallum.github.io/blob/d9ef3e511b29f499113595fde70bbbbbfdf361d0/OmniCar.html)

## Findings

Priorities: **P1** high impact or release-blocking under the stated trigger; **P2** actionable correctness/reliability/security gap; **P3** lower-impact improvement. Findings below are confirmed from source unless stated otherwise. Production exploitability and deployment state are not asserted.

### 1. [P2] Video embeds force a desktop width

**Evidence:** [FollowingEyes.html:10](https://github.com/terrillcallum/terrillcallum.github.io/blob/d9ef3e511b29f499113595fde70bbbbbfdf361d0/FollowingEyes.html#L10).

Both Drive iframes are fixed at 640px wide, with no responsive wrapper or stylesheet in this fragment. Narrow screens overflow or require horizontal scrolling.

**Recommended change:** Use a responsive aspect-ratio wrapper and width:100%, add iframe titles and a document viewport.

**Regression check:** Check both project pages at 320px and 375px widths for no horizontal overflow and accessible iframe names.

## Documentation review

README has only the repository title. No index.html is tracked, and the relationship between the two HTML fragments and the hosted site's landing page is not explained. External videos were not opened.

The accompanying [application guide](APPLICATION_GUIDE.md) adds snapshot identity, entry points, source/route inventory, declared commands, configuration names, database/function inventory where present, existing-document links and the owner-approved development workflow. Existing documents are retained so the review does not erase requirements or historical evidence.

## Checks performed

- Tracked-file and manifest inventory: completed against `d9ef3e511b29f499113595fde70bbbbbfdf361d0`.
- Python AST parsing: 0 available first-party Python files checked without importing or executing them.
- Strict JSON parsing: 0 available JSON files checked (files over 3 MB, binaries and absent sparse assets excluded).
- Source inspection: findings traced to the cited implementation; no live exploit requests or real credentials were used.

The Python/JSON parsing checks above found no syntax error in the checked files. This says nothing about JavaScript/TypeScript compilation, SQL validity, dependency compatibility or runtime behavior.

Application dependencies were not installed and a full build/lint/test suite was not run for this repository. Declared test commands are inventoried in the guide; they are not reported as passing.

## Coverage limits and follow-up

- Review inputs are the Git snapshot and tracked documentation, not deployed databases, secret stores or current infrastructure.
- Large media/model binaries, generated build outputs and vendored dependency implementations were not reviewed. Dependency vulnerability advisories and license compliance were not audited.
- Database migrations were inspected as source inventory, not applied or replayed; effective policies, grants, triggers and cross-tenant behavior need isolated database tests.
- Browser/native-device UX, accessibility, performance and complete end-to-end workflows were not exercised unless an explicit check above says otherwise.
- Prioritize the findings above, add their regression checks and then run the project build/lint/test suite on the documented supported runtime. Retest external workflows using fixtures or approved test services.

## Branch contents

Documentation only: `docs/review-2026-12-01/APPLICATION_GUIDE.md` and `docs/review-2026-12-01/CODE_REVIEW.md`. No runtime fixes are included. This lets the review findings and proposed documentation be assessed independently before implementation changes.
