# AGENTS.md

## Purpose
- This file is the operating guide for agentic coding tools working in `/home/tagawa/PKGBUILDs`.
- The repository is a collection of Arch Linux package directories, each centered around a `PKGBUILD`.
- There is no monolithic app, no shared test runner, and no single lint/build entrypoint.
- This repository is primarily for personal `paru` PKGBUILDs, so a pragmatic approach is acceptable and minor rough edges are okay when they reduce maintenance overhead.

## Repository Snapshot
- Top-level packages currently include:
  `atcoder-cli`, `dummy`, `svt-av1-hdr-git`, `svt-av1-hdr-optimized-git`,
  `svt-av1-psyex-git`, `svt-av1-psyex-optimized-git`,
  `vapoursynth-plugin-vship-amd-git`, `vship-amd-git`, `vship-cuda-git`,
  `xav-static-notq-git`, and `xremap-x11-bin`.
- Most work is shell-based packaging logic in `PKGBUILD` files.
- Generated metadata is stored in per-package `.SRCINFO` files.

## Policy Files Discovery
- Checked for Cursor and Copilot instruction files.
- No `.cursorrules` found.
- No `.cursor/rules/` entries found.
- No `.github/copilot-instructions.md` found.
- If any of those files appear later, treat them as higher-priority instructions and update this document.

## Mandatory Reference: Arch Wiki
- Always consult the Arch Wiki before creating or significantly changing a package.
- Treat Arch Wiki packaging guidance as the default authority for `PKGBUILD` behavior, metadata, and conventions.
- At minimum, review the pages relevant to the task (for example `PKGBUILD`, `makepkg`, and VCS package guidelines for `-git` packages).
- If repository-local practice and Arch Wiki differ, prefer Arch Wiki unless the package has an explicit, documented reason to diverge.

## Standard Workflow (Per Package)
1. Enter the package directory (for example, `vship-cuda-git/`).
2. Edit `PKGBUILD`.
3. Regenerate `.SRCINFO`.
4. Run lint/static checks.
5. Run build/check commands relevant to that package.
6. Verify artifacts and dependency metadata.

## Build Commands
- Install missing dependencies and build package:
  `makepkg -s`
- Build and install package locally:
  `makepkg -si`
- Force rebuild even if package file exists:
  `makepkg -f`
- Download/extract sources only (no build):
  `makepkg -o`
- Build without reinstalling dependencies:
  `makepkg --noextract`
- Keep sources and reuse existing `src/` when iterating:
  `makepkg -e`

## Lint and Static Validation
- Syntax check `PKGBUILD`:
  `bash -n PKGBUILD`
- Shell lint (if installed):
  `shellcheck PKGBUILD`
- Arch packaging lint (if installed):
  `namcap PKGBUILD .SRCINFO`
- Validate generated package artifact (after build):
  `namcap *.pkg.tar.*`

## .SRCINFO Commands
- Regenerate after any metadata change in `PKGBUILD`:
  `makepkg --printsrcinfo > .SRCINFO`
- Regenerate checksums when source files/URLs change:
  `updpkgsums`
- Always keep `PKGBUILD` and `.SRCINFO` in sync in the same commit.

## Test Commands
- There is no repository-wide test suite.
- At time of writing, no `PKGBUILD` defines a `check()` function.
- Baseline package test command:
  `makepkg --check`
- If no `check()` exists, `makepkg --check` is effectively a no-op.

## Single-Test Guidance (Important)
- Because there is no common test runner, "single test" means one of these:
  1) run checks for one package directory only, or
  2) run one upstream test target inside `src/` during `check()`.
- Recommended pattern for package-scoped validation:
  `makepkg --check` (inside one package directory).
- For CMake-based upstream projects (for example SVT variants), if tests are available:
  `ctest --test-dir build -R '<test_regex>' --output-on-failure`
- For Rust upstream projects (for example `xav` internals), if tests are available:
  `cargo test <test_name> -- --exact --nocapture`
- For Node upstream projects (for example `atcoder-cli` source trees), if tests are available:
  `npm test -- <pattern>`
- Do not invent test commands in commits; wire them through `check()` when possible.

## Style Guidelines for PKGBUILD Edits

### File and Function Structure
- Keep canonical field order near Arch conventions:
  `pkgname`, `_pkgname` (if used), `pkgver`, `pkgrel`, `pkgdesc`, `arch`, `url`,
  `license`, `depends`, `makedepends`, `optdepends`, `provides`, `conflicts`,
  `source`, checksums, then functions.
- Preferred function order:
  `pkgver()`, `prepare()`, `build()`, `check()`, `package()`.
- Only define functions actually needed by the package.

### Imports / Dependencies
- In this repo, "imports" are dependency arrays and build-time tool declarations.
- Keep `depends`, `makedepends`, and `optdepends` accurate and minimal.
- Add runtime libraries to `depends`; compilers/build systems to `makedepends`.
- Keep `provides`/`conflicts` symmetric and intentional.
- When introducing a new toolchain flag, ensure the corresponding tool is in `makedepends`.

### Formatting
- Match existing style in touched file; prefer 2-space indentation for new blocks.
- Use single quotes for static strings in arrays and metadata where practical.
- Use double quotes for strings requiring interpolation.
- Quote variable expansions in paths:
  `"${srcdir}"`, `"${pkgdir}"`, `"${_pkgname}"`.
- Prefer `${var}` over `$var` in concatenated strings.
- Use `$()` command substitution; do not use backticks.
- Keep long command invocations split with trailing `\` and aligned arguments.

### Types and Naming Conventions
- Shell has no static types; emulate clarity through naming and scoping.
- Use lowercase snake_case for locals and helper vars (for example `_common_flags`).
- Prefix internal package helper variables with `_` (for example `_pkgname`, `_llvm_ver`).
- Keep exported environment variables uppercase (`CFLAGS`, `LDFLAGS`, `PATH`).
- Prefer `local` for function-scoped temporary variables.
- Keep package identity variables (`pkgname`, `pkgver`, `pkgrel`) simple and explicit.

### Error Handling and Robustness
- Let commands fail loudly; do not hide failures with `|| true` unless justified.
- Avoid swallowing stderr from build tools.
- Do not use `sudo` inside `PKGBUILD`.
- Do not perform network downloads in `build()`/`package()`; use `source=()` only.
- Validate install paths and use `install -Dm755` / `install -Dm644` for explicit modes.
- Keep build steps deterministic; avoid time/date-based versioning in package output.

### Security and Reproducibility
- Prefer pinned archives/checksums unless package is intentionally `-git`.
- For `-git` packages, keep `pkgver()` deterministic and based on VCS state.
- If changing `source=()`, refresh checksums and verify upstream URL correctness.
- Avoid introducing host-specific assumptions unless package intent is explicitly local optimization.

## Package-Specific Notes from Current Tree
- `svt-av1-*` packages are CMake-based; some variants use aggressive Clang/LTO flags.
- `vship-*` packages are Make-based and build both library and CLI targets.
- `xav-static-notq-git` orchestrates a complex multi-project static build with Cargo.
- `atcoder-cli` uses npm tarball installation in `package()`.
- `xremap-x11-bin` is a prebuilt binary package with a systemd service file.

## When Changing Versions
- Update `pkgver`/`pkgrel` consistently.
- Re-run `makepkg --printsrcinfo > .SRCINFO`.
- Re-run `updpkgsums` when non-`SKIP` checksums apply.
- Ensure `source` filename fragments match the new version.

## Agent Checklist Before Finishing
- Modified only intended package directories.
- Relevant Arch Wiki page(s) reviewed for the change.
- `PKGBUILD` passes `bash -n`.
- `.SRCINFO` regenerated and staged with matching metadata.
- Relevant lint/check/build command executed (or explicitly documented if unavailable).
- No unrelated formatting churn.
- Commit message explains packaging intent (version bump, deps, fix, optimization, etc.).

## Preferred Change Scope
- Keep changes minimal and package-local.
- Do not refactor unrelated PKGBUILDs in the same change.
- Preserve existing maintainer/contributor headers.

## If New Rules Are Added Later
- Re-scan for `.cursorrules`, `.cursor/rules/**`, and `.github/copilot-instructions.md`.
- Copy key constraints into this file under "Policy Files Discovery" and "Style Guidelines".
- Keep this document updated so future agents can operate without re-discovery overhead.
