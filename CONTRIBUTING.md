# Contributing

## PID contributions

Every new PID needs three things:

1. A CAN recording or a factory repair document that shows the scaling.
2. The scaling written into the DBC file, not into a Python special case.
3. A test fixture in `tests/fixtures/` with a few frames.

A PID without a documented source gets merged as `TODO` in `pids/INDEX.md`, not
as code. That's intentional — unverified values are how the old repos rotted.

## Module and platform scope

MQB only. If you're on PQ35 or MQBevo, open an issue with the VIN prefix
trimmed to the first 7 characters so we can track it, but expect a "not now".

## Code

- No new runtime dependencies unless there is no way around it.
- `pytest` must stay green. Run `pytest -q` before opening a PR.
- Formatting: `ruff format`.

## Issue first, code second

For anything bigger than a scaling fix, open an issue first. It saves you
rewriting a PR.

## Licensing

By contributing you agree your contribution is MIT licensed. No copied vendor
data — if you paste from a commercial tool, say so in the PR.
