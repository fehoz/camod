# camod

camod grew out of a script I kept copying between projects to handle branch report in Git repositories.

camod: compact git utility for branch report (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about branch report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/camod/releases) and [wiki](https://github.com/fehoz/camod/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: shallow clones hide history that age checks depend on, and merged branches are not always deleted on the remote.

## Install

```sh
pip install git+https://github.com/fehoz/camod
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m camod input.git
```

Or from code:

```python
from main import run

status = run(["--report", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N refs |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Tags can be lightweight or annotated, with different metadata.
- Branch names can contain slashes, which look like paths.
- Commit dates and author dates differ after a rebase.
- Default branch names vary between main, master and others.

## FAQ

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed ref; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Shallow clones hide history that age checks depend on. Merged branches are not always deleted on the remote. Tags can be lightweight or annotated, with different metadata. Branch names can contain slashes, which look like paths. Commit dates and author dates differ after a rebase. Default branch names vary between main, master and others.

## Example report

```
camod: ref 1: ok - shallow clones hide history that age checks depend on
camod: ref 2: warn - merged branches are not always deleted on the remote
camod: ref 3: ok - tags can be lightweight or annotated, with different metadat
camod: ref 4: warn - branch names can contain slashes, which look like paths
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
