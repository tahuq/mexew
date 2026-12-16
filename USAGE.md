# Using mexew

This usage guide shows how to run mexew on archives, from a one-off mtime guard check to a step in a CI job.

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
