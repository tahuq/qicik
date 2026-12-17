# qicik

A tiny Python checker: dir report for archives, readable in one sitting.

Dir report checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about dir report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/qicik/releases) and [wiki](https://github.com/tahuq/qicik/wiki)

## The problem

Edge cases drive this project. Example one: tar stores Unix permissions and owners that zip usually does not. Example two: the central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/tahuq/qicik
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m qicik sample.zip
```

From code:

```python
from main import run

code = run(["--json", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |

## Checks

- A small archive can expand to a huge size (decompression bombs).
- ZIP file names have no fixed encoding unless the UTF-8 flag is set.
- Entries with ../ in the name can write outside the target directory (zip slip).

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

No automatic repair of broken entrys; they are listed instead.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Tar stores Unix permissions and owners that zip usually does not. The central directory at the end of a zip is the authoritative index. A small archive can expand to a huge size (decompression bombs). ZIP file names have no fixed encoding unless the UTF-8 flag is set. Entries with ../ in the name can write outside the target directory (zip slip). Timestamps in zip have two-second resolution and no time zone.

## Example run

```
[FIXABLE] qicik entry=1 tar stores Unix permissions and owners that zip usually does
[FIXABLE] qicik entry=2 the central directory at the end of a zip is the authoritati
[WARN] qicik entry=3 a small archive can expand to a huge size (decompression bom
[OK] qicik entry=4 ZIP file names have no fixed encoding unless the UTF-8 flag 
[OK] qicik entry=5 entries with ../ in the name can write outside the target di
[OK] qicik entry=6 timestamps in zip have two-second resolution and no time zon
[WARN] qicik entry=7 tar stores Unix permissions and owners that zip usually does
[OK] qicik entry=8 the central directory at the end of a zip is the authoritati
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
