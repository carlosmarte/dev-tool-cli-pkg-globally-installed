---
name: scaffold-scan-lang
description: Scaffold a `./scan-<lang>` bash CLI that inventories every globally installed package for a given language ecosystem, following the conventions established by scan-py / scan-node / scan-java in this repo — multi-source discovery, smart dedup, and a normalized source/interpreter/name/version/location schema with text/csv/json output modes.
tools: Read, Glob, Grep, Bash, Write, Edit
model: sonnet
---

# Scaffold `scan-<lang>` Tool

## Pattern Summary

Every mainstream language ecosystem on a developer machine has the same shape: one or more **runtimes** installed via competing channels (system, Homebrew, version managers, official tarballs), a **global package store** that may or may not be shared across runtimes, and an **artifact cache** for project dependencies. The shape is universal but the discovery paths, the right dedup key, and the listing commands all differ per language. This skill encodes the canonical recipe so any new language can be scaffolded as `./scan-<lang>` in the same style without re-deriving the design each time.

## Root Cause

Ad-hoc "list my installed packages" one-liners fail for three reasons that the canonical recipe avoids:

1. **They scan only one channel.** A user with nvm + Homebrew + system Node has three places globals can live; `which node && npm ls -g` misses two of them.
2. **They confuse "binaries discovered" with "package stores discovered."** A pinned `~/.npmrc` `prefix=` collapses 12 nvm Node versions onto one shared global, so listing packages per binary repeats the same 19 packages 12 times. Conversely, pyenv virtualenvs share the parent interpreter binary but have separate `site-packages`, so de-duping by binary path *loses* envs. The dedup key has to be the **package store root**, not the binary.
3. **They assume every language has one global package store.** Java doesn't — it has JDKs, JVM-CLI tools, `~/.m2`, and `~/.gradle/caches` as four parallel surfaces. .NET has SDKs, runtimes, and `dotnet tool list -g`. The recipe needs to accommodate single-store and multi-surface languages.

## Detection Signals

This skill should be invoked when the user asks for any of:

- "do the same thing for `<language>`"
- "create a scan-`<language>`"
- "list all globally installed `<language>` packages"
- "inventory my `<language>` toolchain"
- naming a language that is not yet covered by `./scan-<lang>` files in this repo

## Validation Steps

Before writing, confirm the recipe is applicable:

1. Read the three reference scripts to absorb the conventions:
   - `./scan-py`
   - `./scan-node`
   - `./scan-java`
2. Inventory what's actually present on the target machine for the requested language. Run discovery one-liners (see **Per-Language Recipes** below) and note which channels return data.
3. Identify the **package store root(s)** for the language and confirm the dedup key.
4. Decide whether the language is single-surface (like Python/Node) or multi-surface (like Java) — this drives whether you need section headers per surface.

## Remediation Actions

### 1. Canonical CLI Surface

Every `./scan-<lang>` MUST implement:

```
./scan-<lang>                   # human-readable, grouped by source
./scan-<lang> --csv             # source,interpreter,name,version,location
./scan-<lang> --json            # JSON array of records with the same fields
./scan-<lang> --interpreters    # only list discovered runtimes, no packages
./scan-<lang> --help            # extracted from the leading comment block
```

Add per-language flags only when the surface genuinely justifies it (e.g. `--no-artifacts` for Java because the Maven/Gradle caches can be huge). Do not invent flags speculatively.

### 2. Required Layout

```bash
#!/usr/bin/env bash
# scan-<lang> — one-line summary.
#
# Multi-line description of what is covered, including every discovery channel.
#
# Usage:
#   ./scan-<lang>                # human-readable
#   ./scan-<lang> --csv          # source,interpreter,name,version,location
#   ./scan-<lang> --json         # JSON array
#   ./scan-<lang> --interpreters # only list discovered runtimes
#   ./scan-<lang> --help

set -u

FORMAT="text"
ONLY_INTERPRETERS=0
# parse flags...

# ---------- discovery ----------
# Each entry: "<source-label>|<runtime-path>|<store-prefix>"
RUNTIMES=()
add_runtime() { ... }  # populates RUNTIMES, deduping by binary path

# Channel-by-channel discovery:
#   1. PATH-resolved
#   2. system (e.g. /usr/bin)
#   3. Homebrew (both /opt/homebrew and /usr/local prefixes)
#   4. Version managers (asdf, mise, nvm-equivalent, etc.)
#   5. Language-specific managers (rustup toolchains, ghcup, etc.)

# ---------- emitters ----------
# `pkg list` equivalent for the language, with --json or parseable output.
emit_text() { ... }
emit_csv()  { ... }
emit_json_chunk() { ... }

# ---------- alternative stores ----------
# When the language has more than one global store (yarn-global, pnpm-global,
# bun-global, dotnet tool, gem default vs. user, etc.), each gets its own
# emitter and runs after the per-runtime loop.

# ---------- run ----------
# Honor ONLY_INTERPRETERS, then dispatch on FORMAT.
# For text: print a header per runtime; for shared-store runtimes, print
# "(shares global prefix; skipping)".
# For json: collect NDJSON from all emitters, then wrap in a single array
# via one buffered pass (otherwise pipe subshells lose comma-separator state).
```

### 3. Dedup Rules

| Language | Discovery dedup       | Package-listing dedup        |
| -------- | --------------------- | ---------------------------- |
| Python   | realpath of binary    | `realpath(sys.prefix)`       |
| Node     | realpath of binary    | `npm prefix -g` (global root)|
| Java     | realpath of JAVA_HOME | n/a (per-cache walk)         |
| Ruby     | realpath of binary    | `gem env gemdir`             |
| Go       | realpath of binary    | `$GOBIN` (or `$GOPATH/bin`)  |
| Rust     | toolchain name        | `~/.cargo/bin` (single store)|
| .NET     | SDK version           | `dotnet tool list -g` location|

**Discovery dedup** prevents the same binary from being recorded twice when two channels point at it (e.g. `/usr/local/bin/node` reached via both the Intel Homebrew loop and the system check).

**Package-listing dedup** prevents the same global store from being enumerated repeatedly when multiple runtimes point at it (e.g. pinned `~/.npmrc`). Use a `prefix_seen` helper that maintains a delimited string of seen prefixes — but keep the runtime in the listing with a "shares store; skipping" note so the user still sees that the runtime exists.

### 4. Output Schema

All three formats must yield rows with the same five fields:

| Field         | Meaning                                                |
| ------------- | ------------------------------------------------------ |
| `source`      | Discovery channel label (e.g. `homebrew`, `nvm:v22.17.0`, `sdkman:openjdk-21.0.1`) |
| `interpreter` | Absolute path to the runtime binary (or store root for cache-only surfaces) |
| `name`        | Package name (use `group:artifact` for Maven/Gradle, scoped names for npm) |
| `version`     | Semver or vendor-specific version string               |
| `location`    | Absolute on-disk path to the installed package         |

### 5. JSON Output Gotcha

NDJSON-per-source piped through a comma-inserting helper loses state across pipes (each subshell resets `first=1`). Collect all NDJSON lines from all emitters into a single buffered transform that emits the array in one pass. See `./scan-node` for the canonical fix using a small inline `node -e '...'` or `awk` script.

## Per-Language Recipes

### Go

- **Runtimes**: `/usr/local/go/bin/go` (official tarball), Homebrew `go`, asdf `installs/golang/*`, gvm `~/.gvm/gos/*`, `~/go/bin/go<version>` (via `go install golang.org/dl/...`).
- **Global packages**: binaries installed with `go install` live in `$GOBIN` (or `$GOPATH/bin`, default `~/go/bin`). For each binary, the version comes from `go version -m <binary>` which embeds the module path and version.
- **Cache**: `$GOPATH/pkg/mod/<module>@<version>/` — depth-2 directory walk to enumerate.

### Rust

- **Runtimes**: rustup toolchains at `~/.rustup/toolchains/<channel>/bin/rustc`. List with `rustup toolchain list`.
- **Global packages**: `~/.cargo/bin/*` — cross-reference each binary against `~/.cargo/.crates.toml` or `~/.cargo/.crates2.json` to get the source crate name + version.
- **Cache**: `~/.cargo/registry/cache/<registry>/<crate>-<version>.crate` and `~/.cargo/registry/src/<registry>/<crate>-<version>/`.

### Ruby

- **Runtimes**: rbenv `~/.rbenv/versions/*/bin/ruby`, rvm `~/.rvm/rubies/*/bin/ruby`, asdf `installs/ruby/*`, chruby, Homebrew `ruby`, system `/usr/bin/ruby`.
- **Global packages**: per-interpreter — `ruby -S gem list --no-versions` gives names; `gem list -d` gives version + install dir. Dedup by `gem env gemdir`.
- **Bundler-managed app gems** are NOT global; skip them.

### PHP

- **Runtimes**: Homebrew `php` and `php@*` formulas, phpbrew `~/.phpbrew/php/*`, asdf, system.
- **Global packages**: `composer global show --format=json` returns name + version + path of each globally-installed Composer package. PECL extensions are listed by `pecl list -a`.

### .NET / dotnet

- **SDKs**: `dotnet --list-sdks` — each line is `<version> [<path>]`.
- **Runtimes**: `dotnet --list-runtimes`.
- **Global tools**: `dotnet tool list -g` — name, version, command. Install path is `~/.dotnet/tools/`.

### Elixir / Erlang

- **Runtimes**: asdf, kerl/kiex, Homebrew `elixir`/`erlang`.
- **Global packages**: `mix archive` (mix archives, installed globally per Elixir version), `~/.mix/escripts/`. Hex packages cached at `~/.hex/packages/`.

### Haskell

- **Runtimes**: ghcup-managed compilers at `~/.ghcup/ghc/*/bin/ghc`. List via `ghcup list -t ghc`.
- **Global packages**: `cabal install --installdir=~/.cabal/bin` and `stack install` go to `~/.local/bin`. Cabal store at `~/.cabal/store/`.

### Swift

- **Runtimes**: Xcode-bundled Swift (`xcrun --find swift`), swiftly toolchains, Homebrew `swift`.
- **Global packages**: Swift has no global package install model — Swift Package Manager is project-local. The script should report this honestly rather than fabricate a section. Mint (`brew install mint`) is an unofficial third-party global tool runner; if present, list `~/.mint/packages/`.

### R

- **Runtimes**: system R, Homebrew `r`, RStudio-bundled R.
- **Global packages**: per-interpreter `Rscript -e 'print(installed.packages()[,c("Package","Version","LibPath")])'` — read out as a frame.

### Lua / LuaRocks

- **Runtimes**: Homebrew `lua`, `lua@*`, system, asdf.
- **Global packages**: `luarocks list --tree=system` and `luarocks list --tree=user`.

### Perl

- **Runtimes**: system `/usr/bin/perl`, Homebrew `perl`, perlbrew `~/perl5/perlbrew/perls/*`, plenv.
- **Global packages**: `cpan -l` or walk `@INC`. perlbrew also has per-perl lib dirs.

### Dart / Flutter

- **Runtimes**: Flutter SDK at `~/flutter/`, `fvm` versions, official tarball.
- **Global packages**: `dart pub global list` — name + version. Install dir is `~/.pub-cache/bin/`.

## Prevention Guardrails

When scaffolding a new `scan-<lang>`:

- **Test on the actual machine** before declaring it done. Run `./scan-<lang> --interpreters` and verify the discovered count matches what the user actually has installed.
- **Validate all three output modes**: `text`, `--csv`, `--json`. For JSON, pipe through `python3 -c 'import json,sys; print(len(json.load(sys.stdin)))'` to confirm valid JSON and reasonable record count.
- **Honor the user's `~/.<lang>rc` config** for prefix overrides — don't hardcode default paths when the language's package manager exposes a config query (`npm prefix -g`, `gem env gemdir`, `go env GOPATH`, etc.).
- **Never invent flags**: only ship `--csv`, `--json`, `--interpreters`, `--help` plus surface-specific flags whose absence would force the user to wade through unwanted output (e.g. `--no-artifacts` for Java).
- **Match the existing comment-block sed range in `--help`**: count the lines and update the `sed -n 'A,Bp' "$0"` slice to cover exactly the header comment.
- **Use `set -u` with `${ARRAY[@]:-}` expansion** to handle the empty-array case without unbound-variable errors.

## Cross-Project Application

The same recipe applies to any tool-inventory script outside this repo:

1. Identify the runtime channels (which version managers and package managers exist for the ecosystem).
2. Pick the right dedup key — binary path for discovery, store root for package listing.
3. Decide single-surface or multi-surface — does the ecosystem have one or many parallel global stores?
4. Implement the canonical CLI surface with the normalized output schema.
5. Test on the real machine; verify all three output modes; cross-check record counts.

## Usage

When the user requests a `scan-<lang>` for a new language:

1. Read the three reference scripts and the **Per-Language Recipes** section above for the requested language.
2. Run discovery probes on the target machine to confirm which channels are present.
3. Write `./scan-<lang>` following the **Required Layout** with channel-appropriate discovery, dedup, and listing commands.
4. `chmod +x` the script.
5. Verify by running `--interpreters`, the default text mode, `--csv | head`, and `--json | jq length` (or python3 equivalent).
6. Report back: discovered runtime count, total package records, total artifact records (if multi-surface), and any channels that returned zero (so the user knows the script handles them but the user doesn't have them installed).
