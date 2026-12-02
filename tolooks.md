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

- [ ] **3. One Sample Shared Between Dart CLI and Flutter (Native + Web)**
  - **Idea**: Have a single, realistic "open database" walkthrough (open, create table, insert, update, delete, select, close) that runs unchanged from the Dart sample and the Flutter app on every platform, including web, instead of the current version-print stubs.
  - **Context**: Originated from PR [#85](https://github.com/TarasMazepa/sqliteraw.dart/pull/85) (branch `feature/unified-sample`), opened 2026-07-11 and stacked on #84's `feature/wasm-web`; it never targeted `main` and is blocked on the web support captured in ToLook 2 (from #84, converted via #129). [#88](https://github.com/TarasMazepa/sqliteraw.dart/pull/88) (forked `ffigen`/`ffi`) may change the binding surface the sample is written against.
  - **Investigation**:
    - *Prior Art*: The prototype moved the walkthrough into `sample/dart/lib/open_database_example.dart`, which picks `_native.dart` or `_web.dart` via a conditional import (`if (dart.library.ffi)`) and returns the output as `Future<List<String>>`. The Flutter app path-depends on `sample/dart` and renders the lines in a `FutureBuilder`, replacing its duplicated `sample_flutter.dart`; the Dart CLI entry point was deleted.
    - *Friction*: "Shared" was only the entry point — the native and web bodies are two ~150-line near-copies because the web API (`SqliterawWeb`, camelCase methods, fixed handle `0` for db/statement, `sqlite3OpenMemdb`) differs from the FFI one (pointers, `calloc`, `toNativeUtf8`). Every sample change must be made twice, and the samples end up documenting the API divergence rather than hiding it. Depending on a sample package from the Flutter app also pulls `ffi` into its main dependencies and couples two samples meant to be independent; dropping `bin/dart.dart` leaves the Dart sample without a runnable entry point.
    - *Candidate Options*: (a) Wait for web to expose the same raw `sqlite3_*` surface as native (ToLook 2, option a), then write the walkthrough once against `package:sqliteraw/sqliteraw.dart` with no conditional import. (b) Keep per-platform files but put a tiny shared helper layer (open/exec/query returning Dart values) in the sample so only the helpers diverge, not the walkthrough. (c) Leave the samples separate and add the walkthrough as an `example/` per package, accepting duplication.
    - [ ] Is the walkthrough worth landing for native only now (keeping `bin/` runnable), with web added once ToLook 2 settles?
    - [ ] Should the Flutter sample depend on the Dart sample package, or should shared sample code live in `sqliteraw/example/`?
    - [ ] Should the sample use `prepare`/`bind` instead of string-interpolated SQL, so it doubles as a safe-usage example?

- [ ] **4. Generate Bindings with a Forked `ffigen` ("ffigen-plus")**
  - **Idea**: Generate the SQLite bindings with a fork of `ffigen` that only adds an option for more user-friendly FFI functions, while staying fully compatible with the official `package:ffi` so consumers see nothing non-standard.
  - **Context**: Originated from PR [#88](https://github.com/TarasMazepa/sqliteraw.dart/pull/88) (branch `build-with-forked-ffigen`), opened 2026-07-22 and idle since 2026-07-25; it only switched the dependency to the fork, which carries no custom changes yet, so there was nothing to land and it no longer merges cleanly. Related open PRs: [#84](https://github.com/TarasMazepa/sqliteraw.dart/pull/84) (WASM web bindings, ToLook 2) and [#85](https://github.com/TarasMazepa/sqliteraw.dart/pull/85) (shared sample, ToLook 3), whose binding surface a friendlier generator would change.
  - **Investigation**:
    - *Approach Tried*: `ffigen` became a git dev dependency on `TarasMazepa/dart-lang-native` (`pkgs/ffigen`, unpinned `HEAD`, resolving to `21.0.1-wip`), with `publish_to: none` added and `ffi` bumped to 2.2.0. A first iteration also took `ffi` from the fork; per review that was reverted.
    - *Know-How*: The fork is a generator-only change — `ffi` must stay the official pub.dev package so the generated code runs against what every consumer already has. A git dev dependency still makes `dart pub publish` refuse the package, hence the `publish_to: none` workaround that would block releasing `sqliteraw`. An unpinned git ref also makes binding regeneration non-reproducible, and the fork currently mirrors upstream, so the switch alone brings no benefit.
    - *Direction*: Build the friendlier-function option in the fork first, then adopt it pinned to a commit or tag (or publish it as `ffigen_plus` on pub.dev, or upstream it as an `ffigen` option) so `sqliteraw` stays publishable. Generated bindings are committed, so the generator dependency never reaches consumers.
    - [ ] What exactly should "user-friendly" functions look like (e.g. `String` in/out instead of `Pointer<Utf8>`, auto-freed allocations), and do they replace or sit beside the raw `sqlite3_*` symbols the package promises?
    - [ ] Publish `ffigen_plus` to pub.dev, propose the option upstream to `ffigen`, or keep it as a pinned git dependency and drop publishing?
    - [ ] Can the same generator produce the web (WASM) bindings from ToLook 2, so both targets share one generated surface?

## Resolved Architectural Decisions

*(No resolved architectural decisions recorded yet.)*

---

## Related Documentation

- [agents.md](agents.md) — Agent guidelines and ToLooks rules.
- [docs/seeded/tolooks/readme.md](docs/seeded/tolooks/readme.md) — ToLooks concept and lifecycle guide.
