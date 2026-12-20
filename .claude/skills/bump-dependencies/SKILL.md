---
name: bump-dependencies
description: Bump npm and Cargo dependencies of this Tauri app to their latest compatible versions, in the manifests as well as the lockfiles, verify the build and open a PR. Use when asked to bump, update or upgrade dependencies, or to fix a vulnerable (transitive) package.
---

# Bump dependencies

Updates both ecosystems in one branch and one PR, the way earlier bumps were done (see "Bump dependencies (#143)").

## 0. Prepare

- Start from a clean, up-to-date `main`; create a branch `bump-dependencies` (add a date suffix if it already exists).
- Use Node 26 if installed. The shell's nvm default may be older; prepend it explicitly in every Bash call that runs node/npm:
  `export PATH="$HOME/.nvm/versions/node/$(ls ~/.nvm/versions/node | grep '^v26' | tail -1)/bin:$PATH"`
  CI runs Node 24, so do not introduce anything that requires a newer Node than that.
- If the user named a specific package or advisory, note the fixed version they need; verify it at the end.

## 1. npm

1. `npm outdated` to see what changed.
2. Bump the ranges **in `package.json`**, not just the lockfile: `npm pkg set dependencies.<name>=^<latest> devDependencies.<name>=^<latest> ...` for every outdated package whose latest stays within the same major.
3. Major bumps: don't apply them silently. List them for the user and ask, unless they asked for majors.
4. `npm update`, then `npm audit`.
5. For a vulnerable transitive package: `npm ls <pkg> --all` must show a fixed version. If the parent's range doesn't allow it, add an `overrides` entry in `package.json` and say so.

## 2. Cargo (`src-tauri/`)

1. `rustup update stable` first. The resolver skips crate versions that need a newer Rust than the one installed (`rust_version`), without an error; CI uses the latest stable anyway.
2. Look up the latest 2.x version of each direct dependency (`cargo search` only shows the newest, often a Tauri 3 alpha):
   `curl -s -A 'cargo-version-check' https://index.crates.io/ta/ur/tauri | grep -v '"yanked":true' | grep -o '"vers":"2\.[0-9.]*"' | tail -1`
   (index path: first two letters / next two letters / name, e.g. `ta/ur/tauri-build`.) Set those versions in `Cargo.toml`.
3. `cargo update`. Tauri crates must move together: e.g. tauri 2.13 needs tauri-build 2.8 (both pin `tauri-utils`). If cargo won't take a version, find out why with `cargo update -p <crate> --precise <version> --dry-run`.
4. Check `Cargo.lock` resolved to what `Cargo.toml` says:
   `awk -v n="<crate>" '$0=="name = \""n"\""{getline; print $3}' Cargo.lock`
5. Stay on **Tauri 2.x**. `cargo search` lists Tauri 3 alpha versions; never move tauri, tauri-build or tauri-plugin-* to a new major or a pre-release.
6. Keep `glib` where it is (dependabot ignores it too): Tauri 2 needs gtk 0.18 / glib 0.18.
7. Bump the app's own **patch** version in `[package]` of `Cargo.toml` (e.g. `1.1.1` → `1.1.2`). It is the app's only version: `tauri.conf.json` has none and takes it from here, and the updater uses it to detect a release. The next build updates the `elundus-core` entry in `Cargo.lock` to match.

## 3. Verify

Run what CI runs, plus lint:

- `npm run vite:build`
- `cargo check` (or `cargo build`) in `src-tauri/`
- `npm run lint`: must have 0 errors; warnings are acceptable, but mention them if their count changed.
- `npx tauri info`: every Rust crate and its npm package (`tauri` ↔ `@tauri-apps/api` and `@tauri-apps/cli`, `tauri-plugin-X` ↔ `@tauri-apps/plugin-X`) must be on the same major.minor. CI doesn't check this, but the release workflow's `tauri build` fails on a mismatch. "not installed!" for an npm plugin is fine; those plugins are only used from Rust.

Don't claim the full `tauri build` or the app itself was tested unless you did it.

Notes:
- npm 11 blocks install scripts by default and warns about `vue-demi`'s postinstall (pulled in by `radix-vue`). That's harmless: its default files target Vue 3.

## 4. Commit and PR

- Commit `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` (and `src-tauri/gen/schemas/*` if the build regenerated them) with message "Bump dependencies" (the version bump goes in the same commit); mention any security fix in the body.
- Push and open a PR against `main` with `gh`. The PR body has sections: Security (advisory, old → new version, `npm audit` result), npm, Cargo, Checks (what was run and what was not).
- If `gh` isn't installed or the push has no credentials, don't try workarounds: give the user the `git push -u origin <branch>` command, the compare URL `https://github.com/SietseT/ElundusCoreApp/compare/main...<branch>` and the PR text.
