# xilev

xilev exists because unc path on file paths kept going wrong in our scripts.

Unc path checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about unc path
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/xilev/releases) and [wiki](https://github.com/tahuq/xilev/wiki)

## The problem

Edge cases drive this project. Example one: case-insensitive file systems make Readme.md and README.md collide. Example two: symlinks can make two different paths point to one file.

## Setup

```sh
pip install git+https://github.com/tahuq/xilev
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m xilev sample.path
```

From code:

```python
from main import run

code = run(["--json", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Checks

- Path length limits differ between systems and APIs.
- Windows accepts both slashes but some APIs only one.
- Unicode file names may be stored in NFC or NFD depending on the OS.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one. Unicode file names may be stored in NFC or NFD depending on the OS. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[WARN] xilev path=1 case-insensitive file systems make Readme.md and README.md c
[OK] xilev path=2 symlinks can make two different paths point to one file
[WARN] xilev path=3 path length limits differ between systems and APIs
[WARN] xilev path=4 Windows accepts both slashes but some APIs only one
[OK] xilev path=5 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] xilev path=6 reserved names like CON and NUL cannot be files on Windows
[FIXABLE] xilev path=7 case-insensitive file systems make Readme.md and README.md c
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
