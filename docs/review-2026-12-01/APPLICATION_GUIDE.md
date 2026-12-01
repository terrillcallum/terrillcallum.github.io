# terrillcallum.github.io: application guide

Review date: 1 December 2026 · repository: `terrillcallum/terrillcallum.github.io` · base branch: `main`.

Code snapshot: [`d9ef3e511b29f499113595fde70bbbbbfdf361d0`](https://github.com/terrillcallum/terrillcallum.github.io/commit/d9ef3e511b29f499113595fde70bbbbbfdf361d0). This is code-derived documentation; deployed behavior and production configuration have not been verified.

## Purpose and implementation status

Static project writeups for robotic eyes and an omnidirectional car, with externally hosted video embeds.

## Start with these source files

- [FollowingEyes.html](https://github.com/terrillcallum/terrillcallum.github.io/blob/d9ef3e511b29f499113595fde70bbbbbfdf361d0/FollowingEyes.html)
- [OmniCar.html](https://github.com/terrillcallum/terrillcallum.github.io/blob/d9ef3e511b29f499113595fde70bbbbbfdf361d0/OmniCar.html)

## Local development

This repository does not contain a Node application manifest. Use the native manifests below to establish the runtime and working directory; no unverified universal start command is assumed.


For a local static preview, run `python -m http.server 8000 --bind 127.0.0.1` from the repository root and open `/FollowingEyes.html` or `/OmniCar.html`. The videos are remote Drive embeds and require their own access/network availability. There is no tracked site index or build process.

## Architecture and repository map

| Area | Evidence in this snapshot |
| --- | --- |
| First-party source/config templates | 2 source-like files; 150 available lines |
| Database change history | 0 migration files |
| Supabase handlers | 0 named function directories |
| Test inventory | 0 test/support files (not a pass count) |
| CI workflows | 0 tracked workflow files |

| Source area | Files |
| --- | ---: |
| `(root)` | 2 |

### Routes found in source

These declarations identify navigation/API surfaces. A route declaration alone does not prove authorization, completion or a working user journey. TanStack underscore path segments may be pathless layouts rather than public URL segments.

No supported automatic route declarations were extracted. Inspect the entry points above for native commands, framework routing or embedded pages.

## Configuration and data boundaries

No supported environment-variable reads were extracted. Review the listed manifests and entry points for framework configuration or hardcoded deployment settings.

## Documentation review and maintenance

README has only the repository title. No index.html is tracked, and the relationship between the two HTML fragments and the hosted site's landing page is not explained. External videos were not opened.

Existing documentation index:

- [README.md](https://github.com/terrillcallum/terrillcallum.github.io/blob/d9ef3e511b29f499113595fde70bbbbbfdf361d0/README.md)

## Verification and operation

See [the code review](CODE_REVIEW.md) for verified defects, exact check results and limits. This snapshot contains 0 test/support paths and 0 CI workflow definitions. Their presence is not evidence of a successful run.


For a release, verify startup, sign-in and role/tenant isolation; exercise a representative create/read/update workflow plus empty/error/retry states; verify stored data and file access with a second identity; and record the exact build and environment. For hardware, financial, email or external integration workflows, use mocks or an isolated test environment first.

## Change and deployment workflow

Work locally in Git. This review is proposed on `codex/code-and-documentation-review-2026-12-01`; it does not change the default branch. After review and merge, the connected application can pick up the approved default-branch change. Per repository-owner instructions, use Lovable only for publishing and migration/edge-function updates. No publishing, migration, edge-function deployment or production data changes were performed for this review.

When implementation changes, update this guide together with route/contract changes. Keep design proposals, automated test results and deployed verification evidence distinguishable.
