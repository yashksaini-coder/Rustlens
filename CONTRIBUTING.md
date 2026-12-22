# Contributing to Rustlens

Thank you for your interest in contributing to Rustlens! 🎉

## Getting Started

1. **Fork the repository** and clone it locally
2. **Install Rust** (1.91.0 or later): <https://rustup.rs/>
3. **Set up development tools**:

   ```bash
   make dev-setup                 # clippy + rustfmt
   cargo install cargo-machete    # needed by `make check`
   rustup toolchain install beta --component clippy   # needed by `make check`
   ```

## Development Workflow

### Before Submitting

Run the full check suite:

```bash
make check
```

This runs:

- `cargo fmt --check` — Code formatting
- `cargo clippy` — Linting (warnings are errors)
- `cargo check` — Type checking
- `cargo test` — Tests
- `cargo machete` — Unused dependencies
- Strict (pedantic) clippy on the stable and beta toolchains

CI additionally runs `typos`, `cargo deny`, `cargo audit`, `cargo doc` and markdownlint.

### Running Tests

```bash
make test
```

To try the TUI itself, run it against this repository:

```bash
cargo run -- .
```

### Building

```bash
make build      # Debug build
make release    # Optimized release build
```

## Pull Request Guidelines

### Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/). Format:

```text
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**

- `feat` — New feature
- `fix` — Bug fix
- `docs` — Documentation only
- `style` — Formatting, missing semicolons, etc.
- `refactor` — Code change that neither fixes a bug nor adds a feature
- `perf` — Performance improvement
- `test` — Adding or fixing tests
- `build` — Build system or external dependencies
- `ci` — CI configuration
- `chore` — Other changes that don't modify src or test files

**Examples:**

```text
feat(search): add fuzzy matching support
fix(parser): handle empty function bodies
docs: update installation instructions
refactor!: rename App to RustlensApp  # Breaking change
```

### PR Title

Your PR title should also follow Conventional Commits format, as it will be used in the changelog.

### Dependency Updates

[Dependabot](.github/dependabot.yml) opens weekly pull requests for Cargo dependencies and GitHub Actions. Minor and patch bumps are grouped into one PR; major bumps get their own.

### Breaking Changes

For breaking changes:

1. Add `!` after the type/scope: `refactor!: change API`
2. Add `BREAKING CHANGE:` in the commit body explaining the change

## Code Style

- Run `cargo fmt` before committing
- Follow Rust naming conventions
- Add documentation for public APIs
- Keep functions focused and reasonably sized

## Architecture

```text
src/
├── main.rs           # Entry point: terminal setup, event loop, key handling
├── lib.rs            # Library root (rustlens_lib)
├── crates_io.rs      # crates.io / GitHub metadata fetch
├── app/              # Application state management
├── analyzer/         # Code parsing (syn-based), dependencies, crate registry
├── config/           # Settings (config.yaml)
├── error/            # Error types
├── ui/               # TUI components (ratatui)
└── utils/            # Helper utilities
```

### Key Modules

- **analyzer/parser.rs** — Parses Rust files using `syn`
- **analyzer/dependency.rs** — Dependency tree from `cargo metadata`
- **analyzer/registry.rs** — Locates and parses installed crate sources
- **app/state.rs** — App state, search, Copilot chat
- **ui/app/** — Main TUI widget (header, list, right panel, overlays, status)
- **ui/inspector.rs** — Detail panel for items
- **ui/theme/** — Color themes

## Questions?

Feel free to open an issue for discussion before starting work on large changes.
