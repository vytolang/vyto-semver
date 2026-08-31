# vyto-semver

Semantic Versioning 2.0.0 for [Vyto](https://github.com/vytolang/vyto) — parse,
compare, sort and range-match versions.

Pure Vyto. **No imports at all**, so depending on it costs nothing in the
binary and it builds on every target, including freestanding.

## Install

```sh
vytopack install --url=https://github.com/vytolang/vyto-semver --rev=v0.1.0
```

Or without the tool: download a tarball and unzip it into
`vyto_modules/vyto-semver/`. A package root is a plain directory; `vytoc` finds
`vyto_modules/` by walking up from the entry file, so neither route needs a
build flag.

## Use

```vyto
import { parse, must, compare, sortVersions } from "vyto-semver/semver";
import { matches, parseRange, maxSatisfying } from "vyto-semver/range";

let v = parse("1.2.3-alpha.1+build.5");
v.ok            // true — parse never panics, it reports
v.major         // 1
v.prerelease    // "alpha.1"
v.str()         // "1.2.3-alpha.1+build.5"

compare(must("1.0.0"), must("1.0.1"))   // -1
matches("1.9.0", "^1.2.0")              // true
matches("2.0.0", "^1.2.0")              // false
```

`parse` is **total** — it returns a `Version` whose `ok` is false rather than
panicking, because a version string is almost always data: a git tag, a manifest
field, something a user typed. `must` is the panicking form, for a literal you
wrote yourself.

## Ranges

| Syntax | Means |
|---|---|
| `1.2.3` · `=1.2.3` | exactly that version |
| `>1.2.3` `>=1.2.3` `<1.2.3` `<=1.2.3` | comparison |
| `^1.2.3` | `>=1.2.3 <2.0.0` — compatible within the major |
| `^0.2.3` | `>=0.2.3 <0.3.0` — below 1.0.0 the *minor* is the breaking digit |
| `^0.0.3` | `>=0.0.3 <0.0.4` — and below 0.1.0 the patch is |
| `~1.2.3` | `>=1.2.3 <1.3.0` — patch-level within the minor |
| `1.x` · `1.2.x` | wildcard in the numeric core |
| `*` · `x` | any version |
| `>=1.0.0 <2.0.0` | space-separated terms are ANDed |

Not supported: `||` alternation and hyphen ranges. Both are straightforward to
add; neither is needed to pin a dependency.

## Three rules that are easy to get wrong

**A prerelease sorts before its release.** `1.0.0-alpha < 1.0.0`. Spec §11.3,
and the rule that stops "latest" picking a release candidate.

**A prerelease satisfies a range only when a comparator names the same
major.minor.patch.** So `2.0.0-beta` does *not* satisfy `>=1.0.0`, but it does
satisfy `>=2.0.0-alpha`. Without this, every upward-open range silently accepts
the next version's release candidates — the most surprising thing a resolver
can do. npm and cargo both work this way.

**Build metadata is ignored in comparison.** Spec §10: `1.0.0+a` and `1.0.0+b`
are equal. It round-trips through `str()` but never affects ordering.

Two parsing details the hand-rolled version always misses: leading zeros are
illegal in the numeric core (`01.2.3` is not a version) and in a *numeric*
prerelease identifier (`1.2.3-01`), but legal in an alphanumeric one
(`1.2.3-0alpha`) and in build metadata. A leading `v` is accepted on input,
because git tags overwhelmingly carry one, and never emitted.

## Layout

| Module | What |
|---|---|
| `vyto-semver/semver` | `Version`, `parse`, `must`, `compare`, `sortVersions`, `maxVersion` |
| `vyto-semver/range` | `Range`, `parseRange`, `satisfies`, `matches`, `maxSatisfying` |

Two top-level modules rather than one, so a caller that only compares two
versions does not pay to parse range syntax.

## Tests

```sh
vytoc run tests/semver_test.vt --modpath ..
```

111 checks. Every ordering case is lifted from the spec's own §11 chain rather
than invented, so agreement is evidence rather than a tautology — code that
round-trips its own output can still disagree with every other implementation.

## Licence

MIT.
