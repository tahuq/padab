# padab

padab is a TypeScript utility that inspects HTML pages for base href issues and returns a precise exit code.

padab - base href for HTML pages, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

It is easy to assume this is solved. It is not: inline event handlers block a strict content security policy, while the lang attribute affects hyphenation and screen reader voice.

## Getting it

```sh
npm install github:tahuq/padab
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx padab sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.html"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## What it catches

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- Browsers repair broken markup differently than strict parsers.
- A canonical link only helps when it points to a reachable page.

## Questions

**Will it modify my HTML pages?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed pages are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on HTML pages

Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. Browsers repair broken markup differently than strict parsers. A canonical link only helps when it points to a reachable page.

## Sample output

```
padab [note] page #1: inline event handlers block a strict content security policy
padab [pass] page #2: the lang attribute affects hyphenation and screen reader voi
padab [pass] page #3: heading levels are often skipped, which hurts navigation for
padab [note] page #4: relative links resolve against the base element when one is 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- main: work in progress.
