# javuq

Lint-style sub lint checks for JSON Web Tokens, implemented in Python with zero dependencies.

Sub lint checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about sub lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/javuq/releases) and [wiki](https://github.com/tahuq/javuq/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/javuq
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m javuq sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: base64url drops padding, so standard base64 decoders may fail; and separately, HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- The payload is only encoded, not encrypted, unless it is a JWE.
- Alg none must be rejected, or anyone can forge a token.

## Common questions

**Large inputs?**
It reads tokens incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] javuq token=1 base64url drops padding, so standard base64 decoders may fai
[WARN] javuq token=2 HS256 and RS256 confusion lets a public key be used as an HM
[OK] javuq token=3 clock skew between issuer and verifier needs a small leeway
[OK] javuq token=4 the payload is only encoded, not encrypted, unless it is a J
[OK] javuq token=5 alg none must be rejected, or anyone can forge a token
[FIXABLE] javuq token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] javuq token=7 base64url drops padding, so standard base64 decoders may fai
[WARN] javuq token=8 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
