# phionyx-openai-agents — development and verification

Active source: `/mnt/data/PHIONYX/repos/phionyx-openai-agents`. Edit this independent checkout;
original sources and historical records remain preserved.

## Environment

Python >=3.10; phionyx-core, pydantic, cryptography, pytest. OpenAI Agents SDK is optional for registration and not required by the fake callback tests. PYTHONPATH=src plus selected Core source.

The current upstream tests verify installed distribution metadata as well as
module behavior. Install this exact source into an isolated environment before
running tests; `PYTHONPATH` alone is insufficient. For an offline environment,
build a wheel with the declared backend from a reviewed source snapshot and
install it with `pip --no-index --no-deps`; provision declared dependencies
separately. Use the same environment interpreter for the shared runner.

## Existing verification entrypoints

```sh
python3 -m pytest tests -q
```

The first command is the bounded starting profile, not a claim of whole-project
qualification. Exact commands, environment, results and unrun gates are registered
in `/mnt/data/PHIONYX/evidence/consolidation/secondary-project-checks.json`.
Each run must retain stdout/stderr, exit code, named cases or machine-readable
results, source revision and dependencies. Distinguish failures, skips and missing
measurements. No external model, paid resource or deployment belongs in a default
offline test. Use fresh temporary state and explicit audit/output directories.

## Maintenance and release boundary

Set PHIONYX_OPENAI_AGENTS_AUDIT_ROOT for host integration. No API key, model call or tracing registration is necessary for offline tests. Export only reviewed trace contents; callbacks may carry private data.

Make issues reproducible with minimal sanitized input, exact version/environment
and expected versus observed behavior. Keep a reviewable change linked to its
issue, contract/compatibility impact and scoped validation. Shared workspace
engineering metadata adds common workflow; it does not override normative tests.

Release only an explicit reviewed source/package allowlist with dependency and
license inventory, changelog, evidence and applicable migration/rollback procedure.
Exclude credentials, customer data, model weights and entire research archives.
The established public GitHub repository remains canonical. Review source changes for its existing audience; source versioning does not imply deployment or commercial acceptance.
On this mounted filesystem use the workspace's exact-path Git trust configuration;
never configure wildcard safe.directory or borrow mutable Git object stores.

## Shared runner contract

`engineering/project.json` registers the bounded portable command arrays. From the
workspace root run `python3 tools/workspace.py check phionyx-openai-agents --output /tmp/phionyx-openai-agents-check-<unique>`; select an isolated interpreter with `--python` when needed.
The output directory must not already exist. Dependencies must be provisioned first;
the runner never installs packages, invokes a model or treats omitted profiles as acceptance.
