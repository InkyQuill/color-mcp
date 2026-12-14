# Contributing to Color MCP

Read the [quick start](QUICKSTART.md) to run the server and the
[tool reference](README.md#mcp-tools) for its MCP contract.

## Development Setup

Use Go 1.27.5 or newer.

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/color-mcp.git
   cd color-mcp
   ```

2. Install dependencies:
   ```bash
   go mod download
   ```

3. Run tests:
   ```bash
   go test ./...
   ```

## Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/) for our commit messages:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation only changes
- **style**: Changes that don't affect code meaning (formatting, etc.)
- **refactor**: Code change that neither fixes a bug nor adds a feature
- **perf**: Performance improvement
- **test**: Adding or updating tests
- **build**: Changes to build system or dependencies
- **ci**: CI/CD changes
- **chore**: Other changes that don't modify src or test files
- **revert**: Revert a previous commit

### Scopes

- **convert**: Color conversion functionality
- **compare**: Color comparison functionality
- **detect**: Format detection functionality
- **ci**: CI/CD changes
- **docs**: Documentation changes

### Examples

```
feat(compare): add WCAG contrast ratio calculation

fix: correct OKLCH to RGB conversion for edge cases

docs: update README with new comparison feature

test: add coverage for hue difference calculation
```

## Pull Request Process

1. Create a branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```

2. Make your changes and write tests

3. Ensure all tests pass:
   ```bash
   go test -v -race -cover ./...
   ```

4. Format your code:
   ```bash
   gofmt -w .
   ```

5. Commit using conventional commits:
   ```bash
   git commit -m "feat(scope): description"
   ```

6. Push and create a pull request

## Testing

Run the full test suite:
```bash
go test -v -race -cover ./...
```

Run specific test:
```bash
go test -v ./internal -run TestCompareColors
```

## Code Style

- Follow standard Go conventions
- Use `gofmt` for formatting
- Write table-driven tests where appropriate
- Add comments for exported functions
- Aim for >80% test coverage

## Working on MCP tools

The request handlers and advertised schemas live in [main.go](main.go).
Color detection, parsing, conversion, and comparison live in
[internal/](internal/). The conversion path parses the input into RGB and alpha
before formatting the target color.

When a tool or its documentation changes, follow the
[Verify Color MCP documentation](.agents/skills/verify-mcp-docs/SKILL.md)
project skill to check the schemas and example results through stdio.

Use `make build-all` to cross-compile binaries for Linux, macOS, and Windows.
Run `go test -bench=. ./...` to run any available benchmarks.

## Release history

Use Conventional Commits so the [release workflow](.github/workflows/release.yml)
can use release-please to open a release pull request, update
[`CHANGELOG.md`](CHANGELOG.md), and track the released version in the
[manifest](.release-please-manifest.json). GitHub Actions must have permission
to create pull requests in the repository.

When release-please creates or updates the release PR with the built-in
`GITHUB_TOKEN`, GitHub holds the `pull_request` CI runs for approval.
See [GitHub's workflow trigger documentation](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow#triggering-a-workflow-from-a-workflow).

1. A maintainer with write access reviews the release PR and clicks
   **Approve workflows to run** in the banner in the merge box at the bottom
   of the PR's **Conversation** tab. This authorizes the workflow runs only.
2. Open the PR's **Checks** tab and verify that the **CI** run for the latest
   commit is queued, in progress, or already completed.

Once the checks pass, merging the release PR into `main` creates the `vX.Y.Z`
release and triggers the build and upload of its binaries and checksums in the
same workflow run.

A manually pushed `vX.Y.Z` tag also triggers the release build. The workflow
uses the tag without the leading `v` as the version reported by MCP
`initialize`. Regular CI builds and local builds report `0.0.0-dev`.

To recover missing or failed uploads, open **Actions → Release → Run workflow**
and enter the published release's stable tag (for example, `v1.2.3`) in
`release_tag`. The workflow builds from that tag and replaces files with
matching names in the existing release. The release description, settings, and
other attachments are preserved.

## Security reports

CI runs `govulncheck` and `gosec` independently. See each job's summary
for findings or scanner errors and download its report artifact for details.
These jobs do not gate the test or build jobs.
