# koxil

Small TypeScript command for ptr match across DNS records, written so the output can be committed and diffed.

koxil - ptr match for DNS records, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Motivation

It is easy to assume this is solved. It is not: SPF allows at most 10 DNS lookups during evaluation, while TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Getting it

```sh
npm install github:gomyx/koxil
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx koxil sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name.

## Sample output

```
koxil [note] record #1: SPF allows at most 10 DNS lookups during evaluation
koxil [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
koxil [repair] record #3: trailing dots make a name absolute; without one it may be co
koxil [pass] record #4: TXT records longer than 255 bytes are split into several str
koxil [pass] record #5: wildcard records do not match names that exist with other ty
koxil [repair] record #6: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
