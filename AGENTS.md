# AGENTS.md

lmdart: small Dart-to-JavaScript browser runtime and demo book (direct DOM, SVG, Canvas 2D, WebGL; no Flutter or UI frameworks).

## Start here

- Read `durable-memory/index.md` first (architecture and publishing notes).
- Runtime in `lib/src/`, page dispatch in `web/main.dart`, JS boot in `web/static/boot.js`.

## Build and test

- `bash scripts/build.sh` builds the site under `target/site/` (installs the pinned Dart SDK 3.14.1 via `scripts/install-dart.sh`).
- Browser tests: `tests/browser.mjs` (Node 24.15 or newer); Dart tests in `test/`.
- Linux x64 and arm64 only.

## Rules for agents

- Keep runtime dependency-free; no third-party JavaScript at runtime.
- Do not change `scripts/dart-sdk.lock` or `pubspec.lock` casually; pins are checksummed.
- Do not touch `.github/workflows` unless asked. Never commit secrets.
- Documentation: Markdown, no emoji, no transcripts.
