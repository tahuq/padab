# padab

padab validates UUIDs and IDs for version detect and reports problems in a stable, sortable format.

Version detect checks for UUIDs and IDs (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
npm install github:tahuq/padab
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx padab sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## The problem

The nil UUID (all zeros) often slips through validation. That alone justifies a check. Add the fact that ULIDs use Crockford base32 and sort lexically by time.

## Checks

- Some systems store UUIDs with braces or without hyphens.
- Byte order of UUIDs differs in some Microsoft formats.
- UUID version 7 is time-ordered, version 4 is random.
- Uppercase and lowercase hex forms denote the same UUID.

## Common questions

**Large inputs?**
It reads identifiers incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

The nil UUID (all zeros) often slips through validation. ULIDs use Crockford base32 and sort lexically by time. Some systems store UUIDs with braces or without hyphens. Byte order of UUIDs differs in some Microsoft formats. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID.

## Example run

```
[FIXABLE] padab identifier=1 the nil UUID (all zeros) often slips through validation
[FIXABLE] padab identifier=2 ULIDs use Crockford base32 and sort lexically by time
[WARN] padab identifier=3 some systems store UUIDs with braces or without hyphens
[OK] padab identifier=4 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] padab identifier=5 UUID version 7 is time-ordered, version 4 is random
[OK] padab identifier=6 uppercase and lowercase hex forms denote the same UUID
[OK] padab identifier=7 the nil UUID (all zeros) often slips through validation
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Stable ordering of results. Fails closed; options open it up.

## Releases

- No release yet.
