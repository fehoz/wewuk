# wewuk

This repository holds wewuk, a dependency-free TypeScript helper that makes comment strip on JSON documents predictable.

wewuk: compact json utility for comment strip (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about comment strip
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/wewuk/releases) and [wiki](https://github.com/fehoz/wewuk/wiki)

## Why

Two details cause most bugs here. First, NaN and Infinity are not valid JSON even though JavaScript can print them. Second, a UTF-8 byte order mark before the first brace breaks many strict parsers.

## Install

```sh
npm install github:fehoz/wewuk
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wewuk input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Deeply nested arrays can exhaust a recursive parser's stack.
- Key order is not significant, so canonical output needs an explicit sort.
- Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed document; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

NaN and Infinity are not valid JSON even though JavaScript can print them. A UTF-8 byte order mark before the first brace breaks many strict parsers. Deeply nested arrays can exhaust a recursive parser's stack. Key order is not significant, so canonical output needs an explicit sort. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles.

## Example report

```
wewuk: document 1: warn - NaN and Infinity are not valid JSON even though JavaScript c
wewuk: document 2: warn - a UTF-8 byte order mark before the first brace breaks many s
wewuk: document 3: ok - deeply nested arrays can exhaust a recursive parser's stack
wewuk: document 4: ok - key order is not significant, so canonical output needs an e
wewuk: document 5: warn - duplicate object keys are legal per RFC 8259 but most parser
wewuk: document 6: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
wewuk: document 7: warn - NaN and Infinity are not valid JSON even though JavaScript c
wewuk: document 8: warn - a UTF-8 byte order mark before the first brace breaks many s
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
