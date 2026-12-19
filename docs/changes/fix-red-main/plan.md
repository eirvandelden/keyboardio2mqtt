# Plan: Make the CI workflow on main green again

Author: Claude (Opus 5.5), for Etienne van Delden de la Haije. Status: accepted (2026-12-19). Type: chore. Delivery: autonomous. Codex: no.

## Problem

The CI workflow on `main` is red. Its newest run on `main` (run 45595333540, commit `1af7c75`, "chore: bump Ruby to 4.0.10 (#10)", 2026-11-25) failed in the "Audit dependencies" job. The "Lint" and "Test" jobs passed.

`bundle exec bundler-audit check --update` flags two gems in `Gemfile.lock`:

- `activesupport 8.1.3.1`: GHSA-2w9f-fxwj-w2qf and GHSA-8474-xrp6-wh69. The fix is `>= 8.1.4.1`.
- `rack 3.2.7`: GHSA-2j8w-xcrc-x985, GHSA-5v64-555j-wjxm, GHSA-p8x9-v4hv-2w4g and GHSA-wvg4-6p58-3gh3 in the CI run. A local run on 2026-12-19, with the advisory database of that day, adds GHSA-frgv-948x-h96g, GHSA-f7cc-57h7-qrcg, GHSA-58mf-c3jj-277p, GHSA-mhj6-xc86-54m8 and GHSA-r243-pfwh-7rpx. Together they need `>= 3.2.9`.

Neither gem is a direct dependency. Both come in through `rubocop-rails-omakase` → `rubocop-rails 2.37.0`, which needs `activesupport (>= 4.2.0)` and `rack (>= 1.1)`. Neither gem runs in the daemon itself; they load only for RuboCop.

While main stays red, every pull request on top of it is red too, including the open Dependabot pull requests #9 (minitest) and #12 (rubocop).

## Proposed outcome

The CI workflow passes on `main` again: "Audit dependencies", "Lint" and "Test" all green, with no check weakened.

## Affected users and systems

- The GitHub Actions CI workflow (`.github/workflows/ci.yml`), which is read, never changed.
- `Gemfile.lock`, the only file that changes.
- Etienne, and every open pull request against `main`.
- The daemon at runtime is not affected: `activesupport` and `rack` are development-only, through RuboCop.

## Constraints

- Scope is the CI workflow only.
- Fix the cause in the dependencies. Never skip a test, disable a linter cop, ignore an advisory or weaken the workflow.
- Adding, removing or major-upgrading a dependency needs Etienne's approval first. Patch and minor updates within the locked major need none.
- Do not change `Gemfile`, `.ruby-version` or `.github/workflows/ci.yml`.
- Install gems with `bi`, never `bundle install`.
- Approved permissions: none needed. The change adds, removes and major-upgrades nothing, touches no system tooling, migrations or deploy files.

## In scope

- Update `activesupport` to 8.1.4.1 and `rack` to 3.2.9 in `Gemfile.lock`, conservatively: no other gem moves.
- The `bundler (4.0.19)` checksum line that Bundler 4.0.19 adds to `CHECKSUMS` on any lockfile write. `BUNDLED WITH` already says 4.0.19; the line records the checksum of that same Bundler.
- Any further advisory that `bundler-audit check --update` reports at implement time, when a patch or minor update within the locked major fixes it.

## Out of scope

- The "Dependabot Updates" and "Ruby EOL Check" workflows, and any other workflow except CI, even when red.
- Merging or rebasing the open Dependabot pull requests #9 and #12.
- The transitive updates a plain `bundle update activesupport rack` would bring, among them `json` 2.21.2 → 3.3.1 (a major upgrade), `minitest` 6.0.6 → 6.1.0 and `bigdecimal`, `connection_pool`, `drb`, `uri` patch updates.
- Repairing the local Ruby installation (see Flagged concerns).
- Dependabot security-update settings, and pinning `spinel-coop/setup-rv@main` to a release.

## Acceptance criteria

- Auditing the dependencies finds no known vulnerability: `bundle exec bundler-audit check --update` prints "No vulnerabilities found" and exits 0.
- Only the two flagged gems move: the `Gemfile.lock` diff shows `activesupport` 8.1.3.1 → 8.1.4.1 and `rack` 3.2.7 → 3.2.9 with their checksums, plus the added `bundler (4.0.19)` checksum line, and nothing else.
- The code still lints clean: `bundle exec rubocop` reports no offenses.
- The test suite still passes: `bundle exec rake test` is green.
- After `deliver` opens the draft pull request, the CI workflow run on it shows "Audit dependencies", "Lint" and "Test" green.

## Flagged concerns

- Local `bundle exec rake test` crashes today with `[BUG] Segmentation fault` in `JSON.generate`, called from `lib/keyboardio2mqtt/broker.rb:21`, in `BrokerTest`. The cause is the local Ruby installation, not this repository: on 2026-12-18 a Ruby 3.4.13 build of `json 2.21.2` overwrote `~/.local/share/rv/rubies/ruby-4.0.10/lib/ruby/gems/4.0.0/gems/json-2.21.2/lib/json/ext/generator.bundle`, and Ruby 4.0.10 loads that 3.4-ABI binary. `gem_make.out` under `extensions/arm64-darwin-24/3.4.0-static/json-2.21.2/` and a byte comparison prove it. CI on Linux passed the same tests on the same lockfile. Two rules meet here: playbook rule 8 reserves the repair of system tooling for Etienne, and §7a makes a missing required check a blocker, never a skip. Side chosen: the repair is a preflight blocker. Etienne repairs the local `json` build, or authorizes Claude to, before implementation starts; a candidate is `gem pristine json --version 2.21.2` under Ruby 4.0.10, which Etienne confirms. Why a Ruby 3.4.13 build wrote into the Ruby 4.0.10 gem directory is Etienne's to find, outside this change. The implementer runs `bundle exec rake test` before any change; when it still crashes, implementation stops and reports it.

## Decisions

- This is a chore: make the CI workflow on main green again; change type chore, slug and branch `fix-red-main` — agreed with the coordinator in the campaign brainstorm.
- Scope is the CI workflow only; Dependabot Updates, Ruby EOL Check and other non-CI workflows stay out, even when red — agreed in the campaign brainstorm.
- Delivery is autonomous, Codex no: a fresh Claude critic reads the plan — agreed in the campaign brainstorm.
- Find the cause from the newest failed CI run on main and a local run of the same checks; fix it in the code or the dependencies, never by skipping a test, disabling a cop or weakening the workflow — agreed in the campaign brainstorm.
- Adding, removing or major-upgrading a dependency needs Etienne's approval, listed as "Decision needed:" — agreed in the campaign brainstorm.

## Open questions

None.

## Design

### Domain terms

Not affected: the change touches no domain object; no glossary term applies. The repository has no glossary file.

### Diagrams

Not affected: no object changes. The dependency path is `rubocop-rails-omakase` → `rubocop-rails` → `activesupport`, `rack`.

### Signatures

Not affected: no Ruby code changes.

Not checked: keyboardio2mqtt has no Steep setup, and this change adds no signature.

### Complexity

Not affected: no runtime path changes.

### Invariants

- No gem except `activesupport` and `rack` changes version, enforced by `--conservative` and by reading the lockfile diff. The only other lockfile change is the added `bundler (4.0.19)` checksum line.
- `Gemfile` stays unchanged, enforced by reading the diff.

### Alternatives

1. Conservative targeted update, `bundle lock --update activesupport rack --conservative`. Chosen: it moves two gems by a patch level and nothing else. A scratch resolve on 2026-12-19 confirmed the diff (two spec lines, two checksum lines, the added `bundler` checksum line) and a clean audit.
2. Plain `bundle update activesupport rack`. Rejected: it also upgrades `json` 2 → 3, a major upgrade that needs Etienne's approval, plus five other gems the task does not need.
3. Ignore the advisories in a `.bundler-audit.yml`, on the grounds that the gems load only for RuboCop. Rejected: it weakens the check, which the Decisions forbid.
4. Drop `rubocop-rails-omakase` to lose both gems. Rejected: it removes a dependency, and `CLAUDE.md` calls that config a deliberate choice.

No architect agents ran. This plan session offered no `architect` agent type, and a one-file lockfile chore has a single viable design. The alternatives above come from the investigation; the critique gives the second look.

## Design decisions

- Use `bundle lock --update … --conservative` and then `bi`, not `bundle update`: the lock step resolves without installing, so the diff is reviewable before anything installs, and `bi` is the required installer.
- `bi` runs `rv ci` and, when that fails, falls back to `bundle install` with only a warning. CI's `setup-rv` runs `rv ci` with no fallback. So the message "bi: rv ci failed, installing with bundle install instead" stops the work: the lockfile would break CI.
- The advisory database moves daily. The implementer re-runs `bundler-audit check --update` at implement time. A new finding fixable by a patch or minor update within the locked major joins this change the same conservative way. A finding that needs a new, removed or major-upgraded gem stops the work and becomes a "Decision needed:".

## Integration points

- GitHub Actions CI workflow, all three jobs, through `Gemfile.lock`.
- The gem source `https://gem.coop`, which must serve `activesupport 8.1.4.1` and `rack 3.2.9`. It did on 2026-12-19.
- `ruby-advisory-db`, fetched by `bundler-audit --update`.

## Files that change

- `Gemfile.lock` — `activesupport` 8.1.3.1 → 8.1.4.1 and `rack` 3.2.7 → 3.2.9, spec lines and checksum lines, to clear the advisories.

## Order of work

No criterion needs a new test: the change is a lockfile update, and the audit job is the failing check.

1. Preflight: run `bundle exec rake test` on the unchanged branch. It must pass. When it still crashes with the `json` segfault from Flagged concerns, stop and report it.
2. Run `bundle exec bundler-audit check --update` on the unchanged branch. Watch it fail with the `activesupport` and `rack` advisories.
3. Run `bundle lock --update activesupport rack --conservative`.
4. Read `git diff Gemfile.lock`. Confirm only the two gems, their checksums and the `bundler (4.0.19)` checksum line changed. Never hand-edit the lockfile.
5. Run `bi`. When it prints "bi: rv ci failed, installing with bundle install instead", stop and report.
6. Run `bundle exec bundler-audit check --update`. Expect "No vulnerabilities found". A new finding follows the rule in Design decisions.
7. Run `bundle exec rubocop`. Expect no offenses.
8. Run `bundle exec rake test`. Expect green.
9. Commit `Gemfile.lock` alone: `chore(deps): update activesupport and rack to clear advisories`.
10. Record the evidence with the `delivery-evidence` script, run `review`, and let `deliver` open the draft pull request. Pushing the branch alone starts no CI run: CI runs on `pull_request` and on pushes to `main` only.
11. Mark the pull request ready and wait for the CI workflow to turn green.

## Risks

- A new advisory lands between implementation and merge, and CI turns red again. Mitigated by the re-run rule in Design decisions; it can still happen after merge, because CI fetches the database on every run.
- `activesupport 8.1.4.1` or `rack 3.2.9` changes behaviour RuboCop relies on. Low: both are patch releases, and the Lint job catches it.
- The local `json` segfault hides a real test failure. Mitigated: step 1 makes the repair a precondition, and the CI "Test" job runs the full suite on Linux.
- `rv ci` rejects the lockfile in CI, for example over the new `bundler` checksum line, and all three jobs fail. Mitigated: step 5 stops on the `bi` fallback, so a local `rv ci` failure surfaces first.
- Dependabot pull requests #9 and #12 also change `Gemfile.lock` and conflict once this merges. Dependabot rebases its own pull requests; nobody fixes them by hand, because merging or rebasing them is out of scope.

## Proof

- Auditing the dependencies finds no known vulnerability → check: `bundle exec bundler-audit check --update` exits 0 and prints "No vulnerabilities found", locally and in the CI "Audit dependencies" job.
- Only the two flagged gems move → check: `git diff origin/main...HEAD -- Gemfile.lock Gemfile` shows only the `activesupport` and `rack` spec and checksum lines and the added `bundler (4.0.19)` checksum line.
- The code still lints clean → check: `bundle exec rubocop` and the CI "Lint" job.
- The test suite still passes → check: local `bundle exec rake test` after the step 1 repair, and the CI "Test" job.
- The CI workflow is green → check, after `deliver`: `gh pr checks` on the draft pull request shows all three CI jobs passing.

Per changed file, the unit tests expected:
- `Gemfile.lock`: none. It is configuration; configuration has no tests.

Test setup: none.

---
Domain skills applied: dependencies.

## Critique

### Round 1 (Claude Opus, fresh session)

- The lockfile diff is not only the two gems: Bundler 4.0.19 adds a `bundler (4.0.19)` checksum line on any lockfile write → fixed (In scope, criterion 2, the invariant, Alternative 1, step 4 and the Proof now expect that line; step 4 forbids hand-editing the lockfile)
  - The critic also saw that line uncommitted in the worktree. The plan session's own `bundle exec` runs wrote it; the plan session restored `Gemfile.lock` to HEAD.
- CI runs only on `pull_request` and on pushes to `main`, so it cannot be test proof before `deliver` opens the pull request → fixed (steps 10 and 11 now record evidence, run `review`, let `deliver` open the draft pull request and then wait for CI; the CI criterion and its Proof line now say "after `deliver`")
- Leaving the local Ruby broken contradicts §7a, where a missing required check is a blocker → fixed (Flagged concerns now chooses the preflight blocker; step 1 stops when the local test run still crashes; the repair is a "Decision needed:" for Etienne under rule 8)
- `bi` falls back to `bundle install` when `rv ci` fails, which hides a lockfile CI would reject → fixed (Design decisions and step 5 make the fallback message a stop; a Risk names `rv ci` rejecting the lockfile)
  - The critic's proposal to record the `generator.bundle` checksum before and after `bi` is not adopted: step 1 already requires a working local test run before any change, and step 8 reruns it after `bi`.
- The two-dot `git diff origin/main` in the Proof breaks once `main` moves → fixed (the Proof uses `git diff origin/main...HEAD`)
- The note that no `architect` agent type exists is wrong for the critic's session → fixed (the note now says the plan session offered none, and gives the real reason: a one-file lockfile chore has a single viable design)
- Dependabot pull requests #9 and #12 will conflict on `Gemfile.lock` → fixed (a Risk names the conflict and says nobody fixes them by hand)
  - The critic verified the failing job, the advisories, the clean audit of the conservative resolve, `json` staying at 2.21.2, a clean RuboCop run, and found no step contradicting the Decisions.
