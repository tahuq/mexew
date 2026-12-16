# mexew

mexew validates archives for mtime guard and reports problems in a stable, sortable format.

Mtime guard checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about mtime guard
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/mexew/releases) and [wiki](https://github.com/tahuq/mexew/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/mexew
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m mexew sample.zip
```

From code:

```python
from main import run

code = run(["--apply", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N entrys |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: the central directory at the end of a zip is the authoritative index; and separately, timestamps in zip have two-second resolution and no time zone.

## Checks

- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- A small archive can expand to a huge size (decompression bombs).
- Tar stores Unix permissions and owners that zip usually does not.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads entrys incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. ZIP file names have no fixed encoding unless the UTF-8 flag is set. A small archive can expand to a huge size (decompression bombs). Tar stores Unix permissions and owners that zip usually does not. Entries with ../ in the name can write outside the target directory (zip slip).

## Example run

```
[FIXABLE] mexew entry=1 the central directory at the end of a zip is the authoritati
[FIXABLE] mexew entry=2 timestamps in zip have two-second resolution and no time zon
[OK] mexew entry=3 ZIP file names have no fixed encoding unless the UTF-8 flag 
[FIXABLE] mexew entry=4 a small archive can expand to a huge size (decompression bom
[WARN] mexew entry=5 tar stores Unix permissions and owners that zip usually does
[WARN] mexew entry=6 entries with ../ in the name can write outside the target di
[OK] mexew entry=7 the central directory at the end of a zip is the authoritati
[WARN] mexew entry=8 timestamps in zip have two-second resolution and no time zon
[FIXABLE] mexew entry=9 ZIP file names have no fixed encoding unless the UTF-8 flag 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
