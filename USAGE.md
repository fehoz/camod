# Using camod

This usage guide shows how to run camod on Git repositories, from a one-off branch report check to a step in a CI job.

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
