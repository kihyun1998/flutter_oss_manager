# publishing

## What it is
Shipping the package to pub.dev: the version, what the archive contains, the changelog and README, and the committed sample output.

## Governing decisions
**None.**

## Design model
From the source:
- `lib/src/version.dart — packageVersion` is the in-code version, used by the User-Agent and every generated header; `test/version_test.dart` fails when it differs from `pubspec.yaml`.
- `.pubignore` replaces `.gitignore` for pub, so build outputs are re-listed there; `docs/`, `GLOSSARY.md`, `*_plan.md`, `test_license.txt`, `.github/` are kept out of the archive (comments in `.pubignore`).
- `lib/oss_licenses.g.dart` and its sidecars are committed and shipped on purpose as a dogfood / sample output (maintainer, 2026-10-24).
- `lib/flutter_oss_manager.dart` exports nothing; the product is the CLI and the generated file.
- **A tag push publishes.** `.github/workflows/publish.yml` calls `dart-lang/setup-dart`'s reusable `publish.yml@v1` on a `v<major>.<minor>.<patch>` tag: a dry-run, the archive, then the publish in the `pub.dev` GitHub environment, which waits for the maintainer's approval. pub.dev accepts it only because its admin page names this repository, the tag pattern `v{{version}}` and that environment, so the tag must equal `pubspec.yaml`'s `version` (dart.dev *Automated publishing*, 2026-11-18). It installs the latest stable Flutter, not CI's pinned `FLUTTER_VERSION`. A manual run (`workflow_dispatch`) builds and checks the archive without publishing (`test-run`).

## Code
- `pubspec.yaml`, `lib/src/version.dart`, `.pubignore`, `CHANGELOG.md`, `README.md`
- `lib/oss_licenses.g.dart`, `lib/oss_licenses_decoder_{stub,io,web}.g.dart`
- `.github/workflows/publish.yml`

## Reference behaviour
**None.**

## Cross-cutting invariants
**None.**

## Blast radius
- [generated-files](generated-files.md) — a template change must regenerate the shipped `lib/*.g.dart` too.
- [ci](ci.md) — CI's Flutter pin and the pubspec's SDK floor (`>=3.4.0`) decide the format style ADR-0001 describes.

## Known holes / open
- README's install snippet says `^2.2.0` while the package is at the version in `pubspec.yaml`.
