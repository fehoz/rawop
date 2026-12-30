# ninuv

ninuv checks HTTP exchanges for csp watch problems and prints a short, stable report you can diff in CI.

ninuv: compact http utility for csp watch (python)


## Links

- [Releases](https://github.com/fehoz/rawop/releases) and [wiki](https://github.com/fehoz/rawop/wiki)

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/rawop
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m ninuv input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.
- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter.

## Example report

```
ninuv: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
ninuv: request 2: fix - Vary: Origin is needed when the allowed origin depends on th
ninuv: request 3: warn - header names are case-insensitive but some proxies still man
ninuv: request 4: warn - redirects drop or keep the method depending on the status co
ninuv: request 5: ok - a CORS preflight is only sent for non-simple methods or head
ninuv: request 6: ok - a 304 response carries no body, so validators matter
ninuv: request 7: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
ninuv: request 8: warn - Vary: Origin is needed when the allowed origin depends on th
ninuv: request 9: ok - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
