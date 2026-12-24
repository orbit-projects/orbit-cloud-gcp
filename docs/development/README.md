# orbit-cloud-gcp: development

The supported Python range is declared in `pyproject.toml`. Local checks do not establish hosted CI or cloud-service compatibility.

```bash
python -m pip install -e '.[dev]'
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
pip-audit --skip-editable --progress-spinner off
python -m build
```

Provider tests use fake SDK clients and do not require cloud credentials. Live inventory checks must be separately opted in and run against a dedicated non-production account/project/subscription.

Strict mypy checks the adapter code. The Google API Core and Cloud SDK distributions currently do
not provide complete PEP 561 typing metadata, so the configuration narrowly ignores missing import
metadata for those SDK namespaces; it does not disable checking for Orbit modules or this package.

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14: all 5 tests, Ruff
lint and format checks, strict mypy, and wheel/sdist builds pass on each interpreter. These checks
use a fake Cloud Asset Inventory client; they do not verify IAM permissions, API availability, or
hosted CI.

## Release readiness

Before publishing a release, verify the candidate source, API dependency set, and package artifacts:

- Require hosted Python 3.11–3.14 CI, dependency audit, and wheel/source builds on the release
  commit. CI installs each archive into a separate temporary target without resolving dependencies
  and verifies imports from both. Inspect metadata and contents, including the Google generated
  message dependencies; local fake-client results do not establish hosted or service evidence.
- Check supported `google-cloud-asset`, `google-api-core`, and Protobuf ranges against the
  asynchronous `SearchAllResources` request/response and pagination APIs used by the adapter.
  Keep declared dependencies and the generated-client compatibility evidence aligned.
- Preserve fake-backed coverage for project/folder/organization scope, supported type and location
  filters, stable page-token use, resource field mapping, timeouts, cancellation, bounded
  concurrency, sanitized errors, and client cleanup.
- Verify the required API enablement and narrowly scoped
  `cloudasset.assets.searchAllResources` permission. Document provider indexing delay, searchable
  resource-type limits, and caller-visible data scope; the adapter does not return raw attributes,
  labels, tags, or IAM policies.
- Treat resource identifiers, scopes, and page tokens as potentially sensitive. Confirm logs and
  errors omit them unless an approved data policy permits disclosure.
- Confirm changelog, supported Python range, and alpha status match the candidate. Optional live
  inventory checks must be separately opted in and use a dedicated non-production scope.
