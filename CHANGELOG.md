# Changelog

## 0.1.5

- Format `lib/src/isolate_json.dart` with the Dart formatter so the package passes pub.dev formatting checks.
- Clarify the `encodeJsonIsolate` dartdoc: strings use an isolate from 8 KiB, lists and maps from 20 elements, and other values always use `compute()`.
- Update the README install constraint to `^0.1.5`.

## 0.1.4

- Raise minimum SDK to Dart `>=3.13.0`.
- Raise minimum Flutter SDK to `>=3.47.0`.
- Pin CI to Dart 3.13.2 / Flutter 3.47.2 stable.

## 0.1.3

- Exclude `build/**` from analyzer scope in `analysis_options.yaml`.

## 0.1.2

- Explain how threshold-based `compute` usage balances UI responsiveness and
  isolate overhead.
- Rewrite package metadata around that use case.

## 0.1.1

- Prove GitHub Actions OIDC publish path after Pub.dev Admin enablement.

## 0.1.0

- Initial release: `decodeJsonMap`, `decodeJsonList`,
  `decodeJsonMapFromBytes`, `decodeJsonListFromBytes`, and
  `encodeJsonIsolate`.
