# gudex

Need word count for Markdown files without pulling in a framework? gudex does that one job in plain TypeScript.

gudex: compact md utility for word count (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/gudex/releases)
- [Wiki](https://github.com/fehoz/gudex/wiki)

## Why

Two details cause most bugs here. First, trailing double spaces create hard line breaks that editors often strip. Second, heading anchors differ between renderers when titles contain punctuation or emoji.

## Install

```sh
npm install github:fehoz/gudex
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gudex input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- HTML blocks inside Markdown switch the parser into a different mode.
- Fenced code blocks can use backticks or tildes, and the fence length matters.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Trailing double spaces create hard line breaks that editors often strip. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
gudex: file 1: fix - trailing double spaces create hard line breaks that editors 
gudex: file 2: fix - heading anchors differ between renderers when titles contain
gudex: file 3: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
gudex: file 4: ok - HTML blocks inside Markdown switch the parser into a differe
gudex: file 5: fix - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- unreleased: initial version.
