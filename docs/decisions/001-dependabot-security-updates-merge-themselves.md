---
status: accepted
date: 2026-12-27
scope: [homey-mspa]
rule: "A Dependabot npm patch or minor update merges itself once the required checks are green if it adds no package and no install script, moves nothing in automerge_hold (typescript, @vitest/coverage-v8), and moves only entries without an install script that the tests would still install without those packages, or another platform's package listed by what they would install; every push to a Dependabot pull request disarms auto-merge first; majors and action pins wait for a person, and a release stays a person's."
source: "the operator's signature of agent-config/docs/planning/2026-11-12-dependency-updates-decided-by-tests.md (unit agent-config:DEPENDENCY-UPDATES-U13) and agent-config:ADR-028; the job's detail and the hold list are the building session's, from the measurement below"
---
# ADR 001: Dependabot security updates merge themselves

## Status

**Accepted** 2026-12-27. agent-config:ADR-028 sets what every such job must keep; this records
how this repository's job does it and where its hold list comes from.

## Decision

Two jobs in `.github/workflows/test.yml`, run by `test/automerge-job.test.ts`.

- **`disarm`** runs on every push to a pull request Dependabot authored, whoever pushed, waits
  for nothing and runs `gh pr merge --disable-auto`. An arming outlives the push it was made
  for, and the required checks fire it as soon as they are green, so a disarm that waited for
  them (`needs:`) would come too late.
- **`automerge`** needs `disarm`, `test` and `validate`, and runs only when Dependabot also
  triggered the run. It arms `gh pr merge --auto`, pinned to the head it judged, so the required
  checks (`review` among them) still decide. It starts only for a branch under
  `dependabot/npm_and_yarn/`: a `pull_request` run uses the pull request's own copy of
  `test.yml`, so on an action pin pull request `dependabot/fetch-metadata` and
  `actions/checkout` would run at their new, unapproved commit with a write token before the
  script could judge the ecosystem. **Any job given a write token here must stay off pin pull
  requests in its `if:`, or run no action** (`disarm` runs none). It holds anything that is not an npm patch or minor
  in the root directory, a new lockfile entry, a new install script, and a package in
  `automerge_hold`, matched against every lockfile entry that moved and against Dependabot's
  names. It also holds a moved entry unless the tests would still install it with every held
  package taken away, a moved link entry, and a moved entry with an install script.
- "Would still install it" is read from the merged lockfile: a walk from the direct dependencies
  that never goes through a held package, never counts an optional peer dependency, and does not
  go below a package built for another platform than the runner's (linux, x64, glibc). The
  platform package itself follows the one that lists it. This is the outcome of
  agent-config:DEPENDENCY-UPDATES-D11, and its second reading; its first, undeclared imports, has no case
  here (every package the sources import is declared or comes from Homey or Node, read
  2026-12-27). Until 2026-12-27 the job counted an optional peer and walked below other
  platforms' packages.
- A major is read from the lockfile as well as from Dependabot's update type: any existing entry
  whose major changes waits. `dependabot/fetch-metadata` at the pinned commit reports the highest
  type it could work out and skips a package it could not (`src/dependabot/output.ts`,
  `update_metadata.ts`, read 2026-12-27). A `0.x` minor is not counted as a major.
- `automerge_hold` is read from the default branch through the API when the step runs, so no pull
  request widens its own and a re-run does not read an old one. The lockfiles compared are the
  event's merge commit and its first parent. A change to the list does not disarm a pull request
  that is already armed.

## The hold list

This app ships no npm package: `package.json` has no `dependencies`, and no lockfile entry is
non-dev. What a bump can change is the build and the checks. Measured 2026-12-27 in a copy of the
tree: each direct dependency's code replaced by a `throw` and its `.d.ts` files by a syntax
error, then `npm run typecheck`, `npm test` and `homey app validate --level publish`.

| Package | Went red | Held |
| --- | --- | --- |
| `typescript` | typecheck, validate | **yes**, see below |
| `vitest` | test | no |
| `@vitest/coverage-v8` | nothing | **yes** |
| `jsdom` | test | no |
| `@types/homey` | typecheck, validate | no |
| `@types/node` | typecheck, validate | no |

| Entry | Source |
| --- | --- |
| `typescript` | It writes the JavaScript that ships, and no check runs that JavaScript: with `tsc` patched to append a `throw` to every `.js` it emits, all three checks stayed green (measured 2026-12-27). vitest compiles the sources itself. |
| `@vitest/coverage-v8` | No required check loads it: with it broken all three stayed green (measured 2026-12-27). Only `npm run coverage` does. |

It has an exact peer dependency on `vitest`, so **a `vitest` update that moves it waits too**.

What only a held package needs waits with it: on 2026-12-27 `magicast`, `ast-v8-to-istanbul`,
`@babel/parser` and others under `@vitest/coverage-v8`. The job works that out from the lockfile
on each run, so no list of them is kept.

So does what only another platform's package needs: on 2026-12-27 `tslib`, `@napi-rs/wasm-runtime`,
`@emnapi/core` and others under `rolldown`'s wasm build (the job's walk over the lockfile with every
entry counted as moved listed 14 entries before this rule and 20 with it).

"Went red" shows that a check loads the package, not that it would catch every fault in it.
Transitive packages were not broken one by one: one that is reachable is not proven loaded. The
platform binaries of other systems (`vite`'s and `rolldown`'s, `fsevents` apart) follow the
package that lists them, are never installed by the Linux checks, and merge with no check having
run them.

## Accepted risk and what is not known

- A compromised upstream patch or minor that passes the checks and adds nothing reaches `main`
  with no person behind it. It then runs on contributors' machines and, at the next release, in
  `publish.yml`'s job, **which later hands `HOMEY_PAT` to the publish step**. The release itself
  stays a person's: the Version workflow and the merge of its pull request.
- The `pr-gate` checks are not strict, so two such merges can break `main` together.
  `publish.yml` runs typecheck and tests again before it publishes. A merge made with
  `GITHUB_TOKEN` starts no run on `main`.
- `disarm` is not a required check. If it fails, or starts later than the checks finish, an
  earlier arming stands.
- A hold in `automerge` disarms as well as `disarm` does, and fails the job if auto-merge may
  still be on, so re-running that job alone leaves no earlier arming behind. A run that fails
  before it reaches its judgement (the metadata step, the checkout) holds nothing and leaves an
  earlier arming as it was.
- A person who turns auto-merge on for a held pull request loses it at its next push or a re-run
  of its jobs. Merge it with the button instead.
- **Not measured** (2026-12-27): no live Dependabot pull request has run these jobs. That the
  token may arm and disarm, what `dependabot/fetch-metadata` puts out, and whether `pr-gate`'s
  `require_extra_approval_for_unattributed_changes` stops the merge all show on the first one.
