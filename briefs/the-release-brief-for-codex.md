# the release brief for codex

Read this before committing code to a project that ships through Game.
A branch is ready to hand over when its evidence names the exact commit
and says which checks ran. A release candidate is ready when the release
owner's Game prepares that candidate successfully.

## Start with the right tree and Game

Read the checkout's `AGENTS.md` and Game project configuration. Follow the
project's rules for Keel attribution, signing, generated files, release
omissions and test lanes. Confirm the path, branch and commit before editing.

If the owner points you to a marked terminal pane, use the checkout and Game
environment in that pane. Check the pane is idle before sending a command.

Record the output of `command -v game` and `game --age`. Use the approved,
stamped binary. A scratch build at the same source revision can have different
baked never-words.

The builder configuration can also change sweep rules, author names, required
settings, paths and the test environment. Verify the effective project and
release destination without printing the builder configuration or credentials.

Use your own configured Game home for development unless the owner has asked
you to use theirs. Verify a release candidate with the release owner's actual
Game binary and configuration. Do not edit those settings to get a green
result.

## Write the change so it can ship

- Keep each commit scoped to one change. Read the staged diff and add
  explicit paths or hunks. Check generated outputs, schemas, manifests
  and dependency locks along with the sources that produce them.
- Write useful Go declaration comments as you add the declarations.
  Explain the contract, units, preconditions or side effects that a
  caller needs. Follow the active lint rules for comments, errors,
  prose and examples.
- Use supported dependency APIs and preserve behaviour when replacing
  a deprecated one.
- Write documentation for the person using the product. Put private
  notes, handoffs, working paths and agent discussion in the team's
  work area. Check what the release actually distributes. An omission
  changes the shipped tree and needs its own reason.
- Make fixtures self-contained. Use synthetic names and addresses.
  Build mock remote URLs from components with `net/url` where the test
  needs a username or password.
- Assemble an SSH fixture from its fake user, host and path. Keep assertions
  that verify redaction. Never transform a real address, secret or never-word to
  get it past sweep.
- Keep imported assets and test sidecars inside a declared input
  closure. Exercise the normal entry point with a clean checkout.
  When copying a scene, test the case where the checkout path contains
  a symlink and the loader returns resolved asset paths.

## Check before and after committing

Run the project formatter, targeted tests and `game lint --look`.
For a Go test selection, use the Game tests lane. Supply the normal
project inputs and confirm that the intended test actually ran.

```sh
git status --short --branch
git diff --check
game test -- -run '^TestFeature$' ./path/to/package
game lint --look
git diff --cached --check
git diff --cached
```

Replace the test name and package with the real selection. For a regression,
reproduce the failure before the fix and rerun the test after it. Check
configured examples and render witnesses when they are part of the changed
contract.

Follow the project's coverage bar. Record skipped inputs or GPU cases with the
reason. A required release input must be present for the release check.

Commit according to the repository's authorship rules, then run `game sweep`
on the new `HEAD`. Sweep normally reads the committed tree. A clean result on
the previous commit says nothing about the change in your working tree.

If lint or a build rewrites a tracked file, inspect the result, commit the
intended change and rerun the affected gates on that commit.

## Recheck the integrated candidate

The candidate can gain code, tests or docs from a merge after every
topic branch passed. Confirm the intended road revision and local
candidate before cutting a release. Rerun lint and sweep on the clean
integrated tip.

For release work that the owner has authorized, use the exact version
under the release owner's Game environment.

```sh
git status --short --branch
git rev-parse HEAD
game lint --look
game sweep
game release diff "$tag"
game release "$tag"
git rev-parse --verify "refs/game/release/$tag"
```

Set `tag` to the intended release tag first. Release diff previews the
distribution tree. Release preparation runs the configured gates and writes a
local release ref.

Verify the command exited successfully and the local ref is the one this run
prepared. A ref can be left over from an earlier candidate.

Record the source commit, prepared commit, Game version, log path and test
results. Include cache hits or skips if they affect what was verified. Keep
the real exit status when capturing output.

A buffered log can stay quiet during a long test. Check the running process
before retrying, and use the shared lanes and resource limits. A road push
requires authorization. The release owner controls publication.

## When Game refuses

- **Sweep**. Fix the referenced source or fixture and rerun sweep on
  the new commit. Keep never-words, personal data and credentials out
  of logs and handoffs. No allow rule or override is needed to correct
  a fixture.
- **Lint**. Group findings by rule and ownership. Delegate disjoint
  files when asked, then run the whole gate on the integrated result.
  Review each change and preserve the tests that exercise it.
- **Tests**. Reproduce the first relevant failure in the same checkout
  and environment. Check input availability and distinguish a loud,
  intended skip from a regression. Repair the code, the fixture or the
  invocation according to what failed, and rerun the release gate.
- **Environment or provenance**. Confirm the binary, builder
  configuration, current checkout and required resources. Report a
  missing prerequisite with the gate that depends on it.

In Slayer v0.1.11, mock Git URLs in a test triggered the email sweep.
Constructing the same synthetic URLs through `net/url` preserved the
credential-redaction checks.

The release also exposed fixture comments flagged by the release
owner's author setting, a symlinked checkout that broke an asset copy,
and lint introduced by a later merge. Check each of those boundaries
before you hand the candidate over.

Read [building](../engineering/general/building.md),
[git](../engineering/general/git.md),
[testing](../engineering/general/testing.md) and
[the Go toolchain](../engineering/golang/toolchain.md).
