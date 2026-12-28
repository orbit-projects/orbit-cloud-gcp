# Changelog

All notable changes to `orbit-cloud-gcp` are recorded here. This project is pre-alpha; APIs may change before a stable release.

## Unreleased

- Remove stale local test, lint, type-check, and build results from the development guide.
- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.
- Document local workspace installation because the Cloud capability and Google Cloud adapter are
  not available on public PyPI.
- Clarify that the Protobuf dependency is used by the Google client adapter and does not imply a
  Core process-host integration.
- Document the supported Python 3.11–3.14 range.
- Mark inventory pages partial when Cloud Asset Inventory reports unreachable scopes.

## 0.1.0a1

- Initial asynchronous, read-only adapter for the `orbit-cloud` inventory contract.
- Added bounded requests, explicit client lifecycle, sanitized provider errors, and fake-client tests.
