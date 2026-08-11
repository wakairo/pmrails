Bug reports and pull requests are welcome on GitHub!
PmRails uses a single `Rakefile` to orchestrate tests, linters, and formatters for both the Ruby codebase and the shell scripts.

### Prerequisites for Development

To run the shell script test suite, install the following tools.
On Ubuntu/Debian, you can install them via `apt`:

```sh
sudo apt install bats bats-support bats-assert shellcheck shfmt
```

[`kcov`](https://github.com/SimonKagstrom/kcov) is also recommended if you want to generate shell script test coverage locally.

For text file checks, install `editorconfig-checker`:

```sh
sudo apt install -y golang && export PATH="$HOME/go/bin:$PATH" && go install github.com/editorconfig-checker/editorconfig-checker/v3/cmd/editorconfig-checker@latest
```

Add `$HOME/go/bin` to `PATH` in your shell startup file (for example, `.bashrc`) so `editorconfig-checker` remains available in future shells.

Install the Ruby gems required for development and Ruby test coverage:

```sh
sudo gem install rake minitest rubocop rubocop-rails-omakase thor activesupport simplecov
```

### Running Tests and Linters

All tests and linters in the fast `rake ci` suite must pass before a pull request can be merged. Run it before pushing:

```sh
rake ci
```

Useful focused tasks include:

- **`rake test`**: Run the Ruby and shell test suites without linters.
- **`rake shell:format:fix`**: Apply `shfmt` formatting to shell files.
- **`rake ruby:rubocop:autocorrect`**: Apply safe RuboCop corrections.
- **`rake ruby:coverage` / `rake shell:coverage`**: Generate coverage reports.
  > *Note on Coverage: You do not need to aim for 100% coverage. We use it primarily as a diagnostic tool to ensure tests are exercising the intended paths. For shell scripts in particular, due to technical limitations in `kcov` and `bash`, lines inside or around subshells (e.g., `(...)` or `$(...)`) are sometimes incorrectly reported as uncovered.*

RuboCop, ShellCheck, and Bats use incremental checks and are skipped when their relevant inputs have not changed. Add `-B` to any corresponding Rake command to force it to run, such as `rake -B shell:test` or `rake -B ci`.

See `rake --tasks` for more details.

### Optional Pre-Commit Hook

Regular contributors can optionally install a pre-commit hook that runs `rake ci` before each commit:

```sh
rake dev:hooks:install
```

The installer leaves an existing pre-commit hook or custom `core.hooksPath` untouched so you can integrate `rake ci` into it manually. To intentionally commit without running the installed hook, use `git commit --no-verify`.

### Updating Golden Master Fixtures

Tests for the `pmrails-init` command rely on the **Golden Master (Snapshot) pattern**. They compare the actual generated files (`compose.yaml`, `Dockerfile`, etc.) against a set of expected fixtures.

If you modify the generation logic or templates, these tests will intentionally fail. To update the expected fixtures to match your new logic, run:

```sh
rake ruby:test:update_golden_master
```

> **Tip:** Always use `git diff` after running this task to carefully verify the changes in `test/ruby/fixtures/expected/` before committing them. This ensures your modifications produced the exact output you intended.

### Release Testing

Before a release, run the slower database-services E2E test:

```sh
rake integration:database_services
```

It creates a small Rails scaffold for every database preset and exercises database CRUD and Selenium-backed system tests with real Podman services. It is intentionally separate from the fast `rake ci` task.

For a focused run, set `PMRAILS_E2E_DATABASES` to a space-separated list of names accepted by `pmrails-init --database`:

```sh
PMRAILS_E2E_DATABASES="sqlite3 postgresql" rake integration:database_services
```

An empty or unknown selection fails before creating an application.

#### Cleaning Up an Interrupted E2E Run

If the database-services integration test is interrupted, E2E resources may remain. Identify them by these name patterns before removing them:

```sh
podman ps -a --format '{{.Names}}' | grep '^pmrails_e2e_'
podman network ls --format '{{.Name}}' | grep '^pmrails_e2e_'
podman image ls --format '{{.Repository}}:{{.Tag}}' | grep -E '(^|/)pmrails-pmrails_e2e_'
podman volume ls --format '{{.Name}}' | grep -E '^(pmrails_e2e_|pmrails-gem_home-.*-e2e-)'
```

After confirming the results, remove them with the corresponding `podman rm`, `podman network rm`, `podman image rm`, and `podman volume rm` commands.
