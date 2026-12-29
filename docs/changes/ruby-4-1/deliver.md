# Delivery account: ruby-4-1

- Behaviour delivered: Ruby 4.0.10 to 4.1.0 (`.ruby-version`, `Gemfile.lock` RUBY VERSION, RuboCop `TargetRubyVersion: 4.1`). No gem changed.
- Evidence: tests (71 runs, 0 failures, `RUBYOPT=-W:deprecated`), RuboCop (no offenses), Bundler Audit (no vulnerabilities), `ruby -v` prints 4.1.0.
- Review: Claude reviewer round 1 found nothing.
- Limits: no Dockerfile or workflow pins Ruby, so step 3 did not apply. The CI log check follows the PR.
