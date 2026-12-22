# Rustlens

Your Rust codebase, revealed. Rustlens is a terminal inspector that parses a Rust project and lets you browse its types, functions, modules and dependencies without leaving the terminal.

<div align="center">

[![CI](https://github.com/yashksaini-coder/rustlens/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yashksaini-coder/rustlens/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/rustlens?label=crates.io)](https://crates.io/crates/rustlens)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/yashksaini-coder/rustlens/blob/main/LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.91+-blue?logo=rust)](https://www.rust-lang.org/)
[![Built With Ratatui](https://img.shields.io/badge/Built_With_Ratatui-000?logo=ratatui&logoColor=fff)](https://ratatui.rs/)

</div>

![Rustlens demo](./images/demo.gif)

## Contents

- [What it does](#what-it-does)
- [Install](#install)
- [Usage](#usage)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Optional integrations](#optional-integrations)
- [Development](#development)
- [Releasing](#releasing)
- [Contributing](#contributing)
- [License](#license)

## What it does

Rustlens reads your source with [`syn`](https://crates.io/crates/syn) and your dependency graph with `cargo metadata`, then shows the result in four tabs:

| Tab | What you see |
| --- | --- |
| Types | Structs, enums, traits, impl blocks, type aliases, constants and statics |
| Functions | Signatures, parameters, return types, and `async` / `const` / `unsafe` modifiers |
| Modules | The module tree of the project |
| Crates | Every crate in the dependency tree, with its items, crates.io metadata and GitHub stats |

Selecting an item opens the inspector: the definition, its source location, visibility, fields or variants, derives and doc comments.

Other features:

- Fuzzy search that filters the current tab as you type.
- Four themes: Default Dark, Nord, Catppuccin Mocha and Dracula. The choice is saved between runs.
- Vim-style navigation (`j` / `k` / `h` / `l`) next to the arrow keys.
- Mouse support for switching tabs.
- An optional GitHub Copilot chat panel for asking about the selected item.

![Types tab with the inspector open](./images/image03.png)

## Install

From crates.io (needs Rust 1.91 or later):

```bash
cargo install rustlens
```

From source:

```bash
git clone https://github.com/yashksaini-coder/rustlens.git
cd rustlens
cargo install --path .
```

Pre-built binaries for Linux (x86_64), macOS (x86_64 and Apple Silicon) and Windows (x86_64) are on the [Releases](https://github.com/yashksaini-coder/rustlens/releases) page.

## Usage

```bash
# Analyze the current directory (a Cargo project root or any folder with .rs files)
cd path/to/rust-project
rustlens

# Or pass the path
rustlens path/to/rust-project
```

Rustlens starts with the search box focused, so you can type a filter straight away. Press `Tab` to move to the list. Single-key shortcuts such as `1` to `4`, `t`, `?` and `q` work once focus is outside the search box.

In the Crates tab, press `Enter` on a crate to browse its items the same way you browse your own code, and `Esc` to go back.

![Crates tab, browsing the items of a dependency](./images/image04.png)

## Keyboard shortcuts

Press `?` inside the app for the same list.

| Key | Action |
| --- | --- |
| **Focus and panels** | |
| `Tab` / `Shift+Tab` | Next / previous panel (search, list, inspector) |
| `/` | Focus search |
| `Esc` | Clear search, go back, or close a popup |
| **List and inspector** | |
| `↑` / `↓` or `j` / `k` | Move selection, or scroll the inspector |
| `Enter` / `→` / `l` | Open item, or focus the inspector |
| `←` / `h` | Back to the list (for example, exit crate view) |
| `Home` | First item |
| `G` / `End` | Last item |
| `PgUp` / `PgDn` | Page up / down |
| **Tabs** | |
| `1` `2` `3` `4` | Types, Functions, Modules, Crates |
| **Crates tab only** | |
| `o` | Open docs.rs in the browser |
| `c` | Open crates.io in the browser |
| **Other** | |
| `C` | Open Copilot chat about the selected item |
| `t` | Cycle theme |
| `S` | Settings overlay |
| `?` | Toggle help |
| `q` / `Esc` | Quit |
| **Links** | |
| `g` | Open the GitHub repository in the browser |
| `s` | Open the Sponsor page in the browser |

![Help overlay](./images/help.png)

## Optional integrations

Rustlens works without any of these.

- **Copilot chat (`C`)**: runs the [GitHub Copilot CLI](https://github.com/github/copilot-cli). Install it and sign in so that `copilot` is on your `PATH`. The selected item is sent as context with your question.
- **`GITHUB_TOKEN`**: raises the GitHub API limit used for repository stats in the Crates tab from 60 to 5000 requests per hour. Export it, or put it in a `.env` file in the directory you run from or in the analyzed project.
- **Settings file**: the theme is stored in `config.yaml` in the `rustlens` folder of your config directory (`~/.config/rustlens/config.yaml` on Linux). The file is created the first time you change the theme.

![Copilot chat panel next to the inspector](./images/Image06.png)

## Development

```bash
make            # list all commands
make dev-setup  # install clippy and rustfmt
make test       # run tests
make lint       # clippy, warnings are errors
make check      # format, lint, typecheck, tests, unused deps, strict clippy on stable and beta
make release    # optimized build
```

`make check` also needs `cargo-machete` and the beta toolchain. [CONTRIBUTING.md](CONTRIBUTING.md) has the setup commands and the source layout.

## Releasing

For maintainers:

- **crates.io**: after `cargo login`, run `make publish-dry-run` and then `make publish`. The crate is published as `rustlens`.
- **GitHub Release**: push a version tag (for example `v0.2.1`). The [release workflow](.github/workflows/release.yml) builds binaries for Linux, macOS (Intel and Apple Silicon) and Windows, and creates the release. If `CARGO_REGISTRY_TOKEN` is set in the repository secrets, the same workflow publishes to crates.io.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch (`git checkout -b feat/my-change`).
3. Commit using [Conventional Commits](https://www.conventionalcommits.org/), for example `feat: add new search feature` or `fix: correct parsing error`.
4. Run `make check`.
5. Open a pull request. The PR title must also follow Conventional Commits.

Dependency updates arrive as weekly [Dependabot](.github/dependabot.yml) pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md) for the full workflow.

## Star history

![Star History Chart](https://api.star-history.com/svg?repos=yashksaini-coder/rustlens&type=date&legend=top-left)

## License

Rustlens is licensed under the [MIT License](LICENSE).
