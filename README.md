# govaw

Use govaw when you want discount watch on monetary amounts to fail loudly in CI instead of quietly in production.

Discount watch checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about discount watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/govaw/releases) and [wiki](https://github.com/tahuq/govaw/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/govaw
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m govaw sample.money
```

From code:

```python
from main import run

code = run(["--apply", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: floating-point arithmetic cannot represent most decimal cents exactly.

## Checks

- Currencies have different minor units: JPY has none, KWD has three.
- ISO 4217 codes change when currencies are redenominated.
- A symbol like $ is shared by many currencies.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Rounding rules (half-even vs half-up) change totals. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. A symbol like $ is shared by many currencies. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[WARN] govaw amount=1 rounding rules (half-even vs half-up) change totals
[FIXABLE] govaw amount=2 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] govaw amount=3 currencies have different minor units: JPY has none, KWD has
[OK] govaw amount=4 ISO 4217 codes change when currencies are redenominated
[WARN] govaw amount=5 a symbol like $ is shared by many currencies
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
