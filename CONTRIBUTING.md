# Contributing to authichain-verify

Thanks for your interest. This repository holds the AuthiChain Verification Specification (`SPEC.md`), the zero-dependency JavaScript reference verifier (`verifier.mjs`, CLI in `bin/`), its Python port (`python/`), and the conformance suite (`conformance/`). Everything here is Apache-2.0.

## What we're looking for

- Bug reports where the reference verifier disagrees with `SPEC.md`, or where the spec is ambiguous. Two careful readers should not reach different verdicts.
- New conformance fixtures that pin down an edge case.
- Independent implementations in other languages that pass the conformance suite. Tell us and we'll link them.
- Docs fixes.

## Setup

Node.js 18 or newer for the JS verifier (no runtime dependencies). Python 3.9+ with `cryptography` for the Python port.

```bash
git clone https://github.com/undone0603/authichain-verify.git
cd authichain-verify
node conformance/run.mjs --strict -- node verifier.mjs     # 28/28 passed means you are set up
```

Conformance fixtures wrap a record (`{ id, record, anchor, expect }`). The runner unwraps them for you. To verify a raw record, pass a file that contains only the record object.

## Running the tests

```bash
# JS: conformance suite, then unit tests (vitest is a dev dependency only)
node conformance/run.mjs --strict -- node verifier.mjs
npm ci && npm test

# Python
cd python && PYTHONPATH=src python3 -m unittest discover -s tests && cd ..
PYTHONPATH=python/src node conformance/run.mjs --strict -- python3 -m authichain_verify
```

CI runs all of these on every push and pull request. If you change fixture generation, run `node conformance/generate.mjs` and commit the regenerated fixtures. Generation is deterministic (fixed test seeds), so re-running it on an unchanged generator must produce no diff.

## Changing the spec

- Behaviour changes to `SPEC.md` need a matching change to `verifier.mjs` (and `python/`) **and** at least one conformance fixture that fails before the change and passes after it.
- Keep the verifier dependency-free and offline. A verifier that has to call an AuthiChain server is not proof of anything (see `SPEC.md` §0).
- Say in the PR description whether the change is breaking for existing records. The spec is `0.1.0 (draft)`, and breaking changes will bump the minor version.

## Pull request process

1. Fork, branch from `main`, and keep the PR focused on one change.
2. Run the test commands above.
3. Sign off every commit (see below).
4. A maintainer (@undone0603) reviews. Expect questions: we would rather understand a change than merge it quickly.

## Licensing and sign-off (DCO)

Contributions are accepted under the **Apache License 2.0** (`LICENSE`). Under Apache-2.0 §5, anything you intentionally submit is licensed under the same terms. There is no separate CLA.

We ask for a [Developer Certificate of Origin 1.1](https://developercertificate.org/) sign-off on each commit:

```bash
git commit -s -m "verifier: reject empty proofValue"
```

Please add `SPDX-License-Identifier: Apache-2.0` to the header of new source files.

## Code of conduct

Be respectful, assume good faith, and keep discussion about the work. We follow the [Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). Report conduct concerns privately to the maintainer (@undone0603 on GitHub) rather than in the thread.

## Reporting security issues

**Do not open a public issue for a vulnerability.** Use GitHub private vulnerability reporting: Security → Report a vulnerability on this repository.

Protocol-level weaknesses count, for example a way to make the reference verifier return `verified` for a record that `SPEC.md` says is `invalid`. Known, documented limitations (no revocation in v0.1, "garbage in", anchor ≠ existence; see `SPEC.md` §8) are not vulnerabilities, but proposals to address them are welcome as normal issues.
