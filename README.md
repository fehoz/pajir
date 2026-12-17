# pajir

This repository holds pajir, a dependency-free Python helper that makes subnet summary on network identifiers predictable.

pajir: compact net utility for subnet summary (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about subnet summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/pajir/releases) and [wiki](https://github.com/fehoz/pajir/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/pajir
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m pajir input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: private and reserved ranges change slowly but do change (RFC 6890 and successors), and IPv6 addresses have several valid textual forms for the same value.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
pajir: record 1: warn - private and reserved ranges change slowly but do change (RFC
pajir: record 2: ok - IPv6 addresses have several valid textual forms for the same
pajir: record 3: ok - leading zeros in dotted IPv4 are octal to some libraries
pajir: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
