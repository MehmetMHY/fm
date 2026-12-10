# AGENTS.md

`fm` is a Bash CLI wrapper that formats source files across multiple languages by delegating to external formatters (`shfmt`, `black`, `prettier`, `clang-format`, `gofmt`, `rustfmt`/`cargo fmt`, `swift-format`), paired with cross-platform install and uninstall scripts. Licensed under GNU GPL v3.0.

## Repository Layout

- `fm.sh` — Main CLI script (installed as `fm` in `/usr/local/bin` or `$PREFIX/bin` on Termux).
- `install.sh` — Installs/updates formatter dependencies across 9 package managers and installs `fm.sh` as `fm`. Supports automatic mode (default) and interactive `-w`/`--wizard` mode.
- `uninstall.sh` — Removes the installed `fm` binary (leaves external formatter dependencies installed).
- `README.md` — User documentation; keep in sync with CLI flags, supported languages/extensions, installer behavior, and known issues.
- `LICENSE` — GNU GPL v3.0 license text (do not modify).

## Verification & Testing

There is no automated test suite yet. After editing any shell script, run:

```bash
# Syntax check (required)
bash -n fm.sh install.sh uninstall.sh

# Static analysis (if shellcheck is installed)
shellcheck fm.sh install.sh uninstall.sh

# Formatting check (if shfmt is installed; scripts use shfmt defaults / tabs)
shfmt -d fm.sh install.sh uninstall.sh
```

For behavioral testing of `fm.sh`, always use `--check` or an isolated temporary directory with an explicit target path (omitting the path triggers an interactive prompt):

```bash
bash fm.sh --help
bash fm.sh --check -l bash fm.sh
```

If editing `README.md` or other Markdown files and `prettier` is installed, verify formatting with `prettier --check <file>`.

## Architecture & Key Patterns

- **Bash 3.2+ portability**: Scripts use `#!/usr/bin/env bash` and target macOS (which ships Bash 3.2 by default), Linux distros, and Android/Termux. Avoid Bash 4+-only syntax such as `declare -A`, `mapfile`/`readarray`, `local -n`, `|&`, or `${var,,}`.
- **GNU `getopt` requirement**: `fm.sh` parses CLI flags with GNU `getopt` (validated via `getopt --test` expecting exit code `4`), falling back to Homebrew's `gnu-getopt` on macOS. Keep this detection intact.
- **Parallel worker execution**: Directory formatting runs `find ... -print0 | xargs -0 -P "$WORKERS" -I{} bash -c '...' _ "{}"`.
  - Any function or variable called inside an `xargs` worker subshell must be explicitly exported (`export -f` / `export`).
  - Because Bash cannot export arrays, `ignore_patterns` is serialized into `IGNORE_PATTERNS_STR` using ASCII Unit Separator (`$'\x1F'`) and split back inside `is_user_ignored`. Preserve this mechanism when passing list data to workers.
- **Adding or changing a language/formatter**: Update all of these together:
  1. `usage()` in `fm.sh`
  2. `has_<lang>_files()` file detector and `format_<lang>()` formatter (tool check, `--check` dry-run branch, gitignore + user ignore checks, `build_prune_args` + `xargs` directory path, and single-file path)
  3. Directory and single-file dispatch branches in `main()`
  4. Dependency install/update handling in `install.sh` (both fresh install and update modes, plus wizard prompts) and the dependency list message in `uninstall.sh`
  5. `README.md` (Requirements, Supported File Formats, Available languages)
- **Installer behavior (`install.sh`)**:
  - Detects fresh install vs. update by checking `command -v fm`.
  - Resolves `fm.sh` relative to `SCRIPT_DIR` (not CWD) and installs to `$PREFIX/bin` on Termux or `/usr/local/bin` elsewhere.
  - Traps `INT` to terminate child processes on Ctrl+C.

## Known Gotchas

Be aware of these existing behaviors before modifying related code:

- `get_all_ignore_patterns` and `build_prune_args` pass patterns through space-separated stdout (`echo "${patterns[@]}"` / `read -r -a`), which breaks on paths or ignore patterns containing spaces.
- `in_git_repo` and `is_ignored_by_git` invoke `git` against the current working directory rather than the target path's directory.
- Formatting failures and `--check` diffs inside `xargs` workers do not propagate a non-zero exit status from `main`.
- `format_rust` detects a `Cargo.toml` ancestor and runs `cargo fmt` for the whole Cargo workspace/project, bypassing target-directory scoping and `-I` ignore patterns.
- `install.sh` has duplicated `black` update blocks (inside several package manager branches and again in the shared update section at the bottom); check the full control flow before changing update logic.

## Code Style & Conventions

- Shebang: `#!/usr/bin/env bash`.
- Include the GNU GPL v3.0 copyright/license header block on any new script (matching `fm.sh`, `install.sh`, `uninstall.sh`).
- Indentation: tabs in `.sh` files (`shfmt` default style).
- Naming: `snake_case` for functions and local variables; `UPPER_SNAKE_CASE` for global/exported configuration and ANSI color constants (`DRY_RUN`, `WORKERS`, `USE_GITIGNORE`, `GREEN`, `NC`, etc.).
- Quote variable expansions (`"$var"`), declare function-scoped variables with `local`, and prefer `[[ ... ]]` over `[ ... ]`.
- Keep changes minimal and consistent with existing output color conventions (`GREEN` success/section headers, `BLUE` info, `YELLOW` warnings/skips/dry-run, `RED` errors).

## Safety & Boundaries

- **Do not run `install.sh` or `uninstall.sh` on the host machine** during routine development or verification—they invoke system package managers (`sudo`, `brew`, `apt`, `npm -g`, `pip3`, `rustup`) and write to `/usr/local/bin`.
- **Never bypass or weaken the safety prompts** in `fm.sh` for running against `/` or `$HOME`, or the interactive confirmation when no target path is passed.
- **Do not run `fm.sh` without `--check`** against project or system directories unless intentionally formatting target files.
- **Do not modify `LICENSE`** or commit local/ignored files (`.DS_Store`, `.claude/`, `.gemini/`, etc.).
