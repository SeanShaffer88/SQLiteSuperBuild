# SQLiteSuperBuild — agent notes

- This repo is a BUILD system, not a fork: upstream sources are never committed. They are pinned in pins.txt and fetched + SHA-256-verified by fetch.sh / fetch.ps1 into vendor/ (gitignored).
- flags.txt is the single source of truth for compile flags; both build scripts read it. Never add a flag to one script directly.
- The feature harness (test/test_superbuild.c) defines what may be claimed: README/docs feature lists must not exceed what it checks. Add a check before adding a claim.
- Drop-in rule: no behavior-changing defaults vs stock SQLite (no DQS=0, no page/cache overrides, no compile-time-on extension loading). Feature-enabling flags only; the shell and harness enable extension loading explicitly at runtime.
- Export lists: sqlite3.def / vec0.def are generated from the built artifacts by tools/gen_def.ps1 (Windows) / tools/gen_def.sh (Linux). CI compares them to the checked-in files; never edit them by hand.
- The canonical WinDevKit ci.yml is cargo-based and does NOT apply here; this repo's ci.yml is a custom fetch/build/test workflow. CI must run the harness against the built artifacts on Windows x64, Windows ARM64, macOS, and Linux.
- Windows ARM64 uses the `windows-11-arm` runner label with `ilammy/msvc-dev-cmd` `arch: arm64`; the same build scripts and harness run natively.
- Gate equivalent for this repo: fetch (hash verify) -> build -> export lists match -> harness 0 failures -> shell smoke (`sqlite3 --version` matches pins.txt) on x64, ARM64, and Linux; macOS runs build + harness + shell smoke.
