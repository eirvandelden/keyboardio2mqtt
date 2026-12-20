# Delivery account: fix-red-main

## Behaviour delivered

`Gemfile.lock` updates `activesupport` 8.1.3.1 → 8.1.4.1 and `rack` 3.2.7 → 3.2.9 with `bundle lock --update activesupport rack --conservative`. `bundler-audit` then finds no known vulnerability, so the CI "Audit dependencies" job, the only red job on `main`, can pass again.

The lockfile diff holds only the two spec lines, their two checksum lines and the added `bundler (4.0.19)` checksum line. No other gem moves; `json` stays at 2.21.2. `Gemfile`, `.ruby-version`, the workflows and the Ruby code are unchanged.

## Evidence

- `lockfile-scope` (check, pass): `git diff origin/main...HEAD -- Gemfile.lock Gemfile` shows only the expected lines.
- `bi` ran `rv ci` without the `bundle install` fallback, so CI's `rv ci` accepts the lockfile.
- The local `bundle exec rake test` ran before the change with no `json` segfault, after the repair of the local `json 2.21.2` build.

## Check results

All recorded with `delivery-evidence` against commit `31ebcb8`:

- Audit: `bundle exec bundler-audit check --update` (advisory database of 2026-12-20, commit `f4554ca`) prints "No vulnerabilities found" and exits 0. It failed on the unchanged branch.
- Lint: `bundle exec rubocop`: 36 files inspected, no offenses.
- Tests: `bundle exec rake test`: 71 runs, 106 assertions, 0 failures, 0 errors, 0 skips.
- Brakeman: not applicable; the repository is a headless daemon with no Brakeman setup.

## Review outcome

One Claude reviewer round (Codex: no) on `31ebcb8`: no findings. Every acceptance criterion that can be checked before the pull request is met; CI green is checked after `deliver`.

## Limitations

- `activesupport` and `rack` are development-only, through `rubocop-rails-omakase`; the daemon at runtime is unaffected.
- The advisory database moves daily, so a new advisory can turn CI red again after merge.
- Dependabot pull requests #9 and #12 also change `Gemfile.lock` and conflict once this merges; Dependabot rebases them itself.
