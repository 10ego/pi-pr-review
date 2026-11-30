# pi-pr-review

Review a GitHub pull request from [Pi](https://pi.dev) with the models you choose. Parallel reviewers check correctness, contracts, security, and performance. Pi brings their findings into one report with a verdict, severity, and file locations. You can publish the validated findings as inline GitHub comments.

## Quick start

You’ll need Node.js 20+, Pi 0.84.4+, and the [GitHub CLI](https://cli.github.com/). Sign in with `gh auth login`.

1. Install the plugin from your terminal. For a project-only installation, add `-l`.

   ```sh
   pi install npm:pi-pr-review
   ```

2. Start Pi in a checkout of the repository that owns the PR. Open the settings menu and choose your reviewer models.

   ```text
   /pr-review-config
   ```

3. Replace `123` with your PR number. This command keeps the review in Pi even if automatic posting is enabled.

   ```text
   /pr-review 123 --no-comment
   ```

4. To publish that review, run this in the same Pi session.

   ```text
   /pr-review-publish 123
   ```

## Review modes

| Fresh review | Reviewers | Best for |
| --- | ---: | --- |
| `--balanced` (default) | 5 | Major defects plus a brief overview and up to three minor findings |
| `--quick` | 3 | A focused pass on P0–P2 defects |
| `--full` | 6 | All severities, including conventions and maintainability |
| `--deep` | 1 | Following a change end to end with one heavy reviewer |

Run `/pr-review 123` again after a push to revisit findings from your previous GitHub review when available. Use `--fresh` to review the full diff from scratch. During a review, `Ctrl+Alt+R` opens the live reviewer view.

## Documentation

- [Review workflow](docs/reviewing.md) — review modes, incremental reviews, and live reviewer output
- [Configuration](docs/configuration.md) — model tiers, tool access, and optional verification
- [GitHub publishing](docs/publishing.md) — verdicts, inline comments, and approval settings
- [Development](docs/reviewing.md#development) · [Changelog](CHANGELOG.md) · [MIT license](LICENSE)
