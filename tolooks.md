# ToLooks

Exploratory scratchpad for backlog ideas, investigative spikes, architectural inquiries, and future refactors.

---

## Active ToLooks

- [ ] **1. Convert Stale PRs (>3 Months) Using `pr-to-tolook` Skill**
  - **Idea**: Review and convert open pull requests older than 3 months into structured ToLooks in `tolooks.md` using the `pr-to-tolook` skill, then cleanly close the stale PRs after confirmation.
  - **Context**: As of 2026-11-14, 4 open PRs in `sqliteraw.dart` have been hanging for more than 3 months (created before 2026-08-14), adding noise to health audits and accumulating merge drift.
  - **Investigation**:
    - [ ] [#92](https://github.com/TarasMazepa/sqliteraw.dart/pull/92) [2026-08-07] *Update dependencies and adapt to native_toolchain_c changes* — inspect diff/comments, distill into a ToLook entry in `tolooks.md`, and close PR once captured.
    - [ ] [#88](https://github.com/TarasMazepa/sqliteraw.dart/pull/88) [2026-07-22] *Use forked ffigen and ffi from dart-lang-native* — inspect diff/comments, distill into a ToLook entry in `tolooks.md`, and close PR once captured.
    - [ ] [#85](https://github.com/TarasMazepa/sqliteraw.dart/pull/85) [2026-07-11] *Share open database example between Dart and Flutter web* — inspect diff/comments, distill into a ToLook entry in `tolooks.md`, and close PR once captured.
    - [ ] [#84](https://github.com/TarasMazepa/sqliteraw.dart/pull/84) [2026-07-11] *Add WASM build and web bindings for Flutter web* — inspect diff/comments, distill into a ToLook entry in `tolooks.md`, and close PR once captured.

- [ ] **2. Web (WASM) Support for Flutter Web**
  - **Idea**: Make `sqliteraw` usable on Flutter web by compiling SQLite to WebAssembly and exposing it to Dart, without hiding SQLite's C API on web any more than FFI does on native.
  - **Context**: Originated from PR [#84](https://github.com/TarasMazepa/sqliteraw.dart/pull/84) (branch `feature/wasm-web`), opened 2026-07-11 and idle since 2026-07-20; review stalled on unanswered questions about the hand-written C runtime and on unrelated CI edits, and it no longer tracks `main`. Related open PRs: [#85](https://github.com/TarasMazepa/sqliteraw.dart/pull/85) (share the open-database example between Dart and Flutter web, built on top of this one) and [#88](https://github.com/TarasMazepa/sqliteraw.dart/pull/88) (forked `ffigen`/`ffi` from `dart-lang-native`, which could change how bindings are generated for both targets).
  - **Investigation**:
    - *Prior Art*: The prototype compiled the unmodified `sqlite/sqlite3.c` with `clang --target=wasm32-unknown-unknown -nostdlib` plus a custom C shim (`SQLITE_OS_OTHER`, `memdb` VFS, no threads/WAL) and a hand-written `malloc`/string/`printf` libc. Dart loaded the module via `package:web` + `dart:js_interop` through a separate `sqliteraw_web.dart` entry point, and moved the FFI bindings to `sqliteraw_native.dart`. Established WASM builds (SQLite's official `sqlite3.wasm`, wasi-sdk-based builds like `package:sqlite3`'s) are the obvious reference points.
    - *Friction*: The shim is a second, narrower API (`sqliteraw_exec_buffered`, a single global db/statement, SQL pushed one byte per JS call, strings read byte-by-byte), so the web surface diverges from the raw C API the package promises. The bump allocator never frees, so long-running pages leak. Splitting into `_native`/`_web` libraries breaks the existing `package:sqliteraw/sqliteraw.dart` import. The `.wasm` is a gitignored build output declared as a Flutter asset, so consumers must build it themselves and a pure-Dart package gains a `flutter:` section. Reviewers also could not confirm where the C runtime code came from, and the PR bundled unrelated clang-install changes into the existing native workflows.
    - *Candidate Options*: (a) Build with wasi-sdk/wasi-libc instead of a hand-rolled libc, export the real `sqlite3_*` symbols, and generate Dart bindings over `WebAssembly.Memory` so web mirrors the FFI surface (pointers as ints into linear memory). (b) Build via the native-assets/build hook once it supports a web/WASM target, avoiding a separate shell script and committed or pre-built binaries. (c) Use SQLite's official WASM distribution and bind to its exports, accepting less control over compile flags.
    - [ ] Should web expose the same raw `sqlite3_*` API as native (one import, conditional exports), or is a separate web entry point acceptable?
    - [ ] How is the `.wasm` built and shipped to consumers: build hook, pre-built release asset, or committed binary?
    - [ ] Which persistence does web need beyond in-memory (OPFS / IndexedDB VFS), and is it in scope for a first cut?
    - [ ] Does adopting the forked `ffigen` from #88 make generating web bindings from the same headers practical?

## Resolved Architectural Decisions

*(No resolved architectural decisions recorded yet.)*

---

## Related Documentation

- [agents.md](agents.md) — Agent guidelines and ToLooks rules.
- [docs/seeded/tolooks/readme.md](docs/seeded/tolooks/readme.md) — ToLooks concept and lifecycle guide.
