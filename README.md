# ludav

I wrote ludav after the third time block scan in YAML documents broke a release; it is one TypeScript file.

ludav - block scan for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/ludav/releases) and [wiki](https://github.com/gomyx/ludav/wiki)

## Running it

```sh
npx ludav sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. A document can hold several streams separated by ---. On top of that, tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/ludav
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces. Anchors and aliases can expand exponentially (the billion laughs pattern). YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.

## Sample output

```
ludav [pass] document #1: a document can hold several streams separated by ---
ludav [note] document #2: tabs are not allowed for indentation, only spaces
ludav [note] document #3: anchors and aliases can expand exponentially (the billion la
ludav [repair] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
ludav [pass] document #5: the Norway problem: unquoted NO, off and y become booleans u
ludav [repair] document #6: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
ludav [repair] document #7: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

ludav only handles block scan for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
