# Repository Guidelines

## Project Structure & Module Organization

Device Center is a local Android/iOS device workbench using Dart SDK libraries and vanilla JavaScript.

- `bin/server.dart`: HTTP entry point, executable lookup/caching, and lifecycle management; HTTP routing, devices, apps, logs, files, and media are split into `bin/server_*.dart` parts.
- Other `bin/*.dart` files: permissions, wireless ADB, scrcpy, APK/AAB handling, incident reports, process runner, uploads, local presets, and reproduction workflows.
- `public/`: `index.html`, shared `styles.css`, core `core.js`/`app.js`, and feature scripts. Scripts share globals; preserve their loading order.
- `test/`: standalone Dart tests and CommonJS JavaScript tests.
- `.device-center/tools/`: local bundletool tooling. `README.md` documents setup and feature limitations; `start.command` launches the service on macOS.

## Build, Test, and Development Commands

Run commands from the repository root. No package manifest or frontend build step is present.

- `dart run bin/server.dart`: serve the UI at `http://127.0.0.1:17321` (override loopback port with `DEVICE_CENTER_PORT`).
- `./start.command`: start or reuse the service and open the browser on macOS.
- `python3 scripts/check.py`: run all portable checks (Dart analysis, Dart tests, JS syntax checks, and Node tests). Pass `--browser` for Playwright UI tests and `--fixtures <dir>` for Android SDK artifact integration tests.
- `dart analyze bin test`: statically analyze Dart sources and tests.
- `dart format <changed.dart>`: format edited Dart files.
- `dart run test/app_permissions_test.dart`: run a single standalone Dart test (e.g., `test/server_security_test.dart`).
- `node --check public/app.js`: check JavaScript syntax; repeat for edited scripts.
- `node --test test/*.cjs`: run JavaScript tests. Browser tests require Playwright and Chromium; `DEVICE_CENTER_PLAYWRIGHT` can specify the module path.

## Coding Style & Naming Conventions

Use two-space indentation, Dart `snake_case.dart` filenames, `UpperCamelCase` types, and `lowerCamelCase` members. Follow existing JavaScript single quotes, semicolons, and camelCase names; use kebab-case CSS classes. Preserve Chinese UI copy and reuse CSS variables. No JavaScript formatter or linter configuration is included. Avoid unrelated reformatting.

## Testing Guidelines

Dart tests use executable `main()` functions and custom `check` assertions; JavaScript uses `node:test`, with Playwright for browser interactions. Name tests `*_test.dart` or `*_test.cjs`. No coverage threshold is configured. Use fake tools and mocked APIs; cover failures, device switching, and target isolation without modifying real devices. Artifact integration tests require generated fixtures; follow the README commands.

## Commit & Pull Request Guidelines

Prefer concise, imperative commits such as `fix: preserve selected device during uploads`. PRs should describe behavior changes, link applicable issues, list validation commands/results and platform limitations, and include screenshots for UI changes. Update README instructions when workflows change.

## Security & Configuration

Keep the service bound to loopback. Enforce loopback `Host`/`Origin`/`Sec-Fetch-Site` checks and `Content-Type: application/json` on mutating `/api/*` JSON routes, and normalize/resolve static asset paths strictly inside `public/`. Generate device commands through server allowlists and argument arrays, POSIX-quoting dynamic arguments passed through `adb shell`, and preserving path restrictions, platform capability checks, and destructive-action confirmations. Keep pairing codes, signing keys, local presets, device logs, and screenshots out of commits.
