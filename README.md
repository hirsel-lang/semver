# SemVer

`hirsel.ai/semver@1` is a strict, zero-authority Semantic Versioning 2.0.0 and
version requirement library for Hirsel. It uses only `std@1` and needs no
grants. The minimum Hirsel version is 0.5.0.

## Quick start

Bind the package with `hirsel add hirsel.ai/semver@1 --as semver`.

```hirsel
fn pick_release(candidates: List[semver.Version]) -> Result[Option[semver.Version], semver.Error] {
    let req = semver.parse_req(">=1.2.0, <2.0.0 || ^3.0.0")?
    Ok(semver.max_satisfying(req, candidates))
}
```

## Versions

`semver.Version` represents `MAJOR.MINOR.PATCH[-PRE][+BUILD]` with `u64`
numeric components and validated text wrappers for pre-release
(`semver.Prerelease`) and build metadata (`semver.BuildMetadata`).

* `semver.parse(text)` enforces strict SemVer 2.0.0 syntax: exactly three
  numeric components, no leading zeros on numeric components or numeric
  pre-release identifiers, no empty segments, no leading `v`, no whitespace,
  and checked `u64` bounds on core components. Numeric pre-release identifiers
  of arbitrary digit length are accepted and compared numerically.
* `semver.parse_lenient(text)` trims outer ASCII spaces/tabs and strips a
  single optional leading `v`/`V`, then applies strict SemVer 2.0.0 parsing.
* `semver.format(v)` renders canonical SemVer 2.0.0 text.
* `semver.empty_prerelease()`, `semver.empty_build()`,
  `semver.prerelease_is_empty(p)`, `semver.build_is_empty(b)`,
  `semver.prerelease_str(p)`, `semver.build_str(b)`,
  `semver.push_prerelease(mut out, p)`, `semver.push_build(mut out, b)`, and
  `semver.next_pre_id(p, at)` (yielding `PreId = Numeric(String) |
  AlphaNumeric(String)`) construct, inspect, stream, and iterate suffixes.
* `semver.compare(a, b)` implements SemVer 2.0.0 §11 precedence: numeric core
  first, pre-release < normal release, numeric pre-release < alphanumeric
  pre-release, and build metadata ignored.
* `semver.compare_with_build(a, b)` extends precedence with a deterministic
  total order over build metadata; `semver.sort_versions(mut vs)` sorts in place
  using that total order.
* `semver.equals_precedence(a, b)` ignores build metadata;
  `semver.equals_exact(a, b)` compares all fields including build metadata.
* `semver.is_prerelease(v)`, `semver.has_build(v)`, `semver.without_build(v)`,
  `semver.next_major(v)`, `semver.next_minor(v)`, and `semver.next_patch(v)`
  inspect and increment versions (promoting pre-releases cleanly and checking
  `u64` overflow).

## Version requirements

`semver.parse_req(text)` parses Cargo/npm-compatible version requirements:

* Operators: `=`, `>`, `>=`, `<`, `<=`, `~`, `^`, and `*`/`x`/`X` wildcards.
  Bare versions default to `^` (Caret), or `Wildcard` when a wildcard segment
  is present.
* Conjunctions: comma-separated comparators (`>=1.2.3, <2.0.0`).
* Disjunctions: `||`-separated union sets (`^1.2.3 || ^2.0.0`).
* Pre-release matching: matching both `dtolnay/semver` and `npm/node-semver`, a
  pre-release version satisfies a comparator set only if every comparator in
  that set matches AND at least one comparator in the same set has the exact
  same `(major, minor, patch)` and a non-empty pre-release tag.
* Helpers: `semver.star()`, `semver.parse_comparator`, `semver.format_comparator`,
  `semver.format_req`, `semver.matches_comparator`, `semver.matches`,
  `semver.max_satisfying`, and `semver.min_satisfying`.

## Named profiles

* `semver.parse_hirsel_package(text)` validates Hirsel's package manifest
  version profile (`docs/spec/packages.md` §1): `u32` core components without
  leading zeros, no `+build` metadata (`BuildMetadataNotAllowed`), and optional
  `-PRE` of at most 255 bytes total with 1..=64-byte `[0-9A-Za-z-]` identifiers
  and no leading zeros on numeric identifiers.
* `semver.parse_app_semver_with_build(text)` validates App SemVer versions:
  total length 1..=255 bytes, `u64` core components without leading zeros, and
  optional `-PRE` / `+BUILD` with 1..=64-byte `[0-9A-Za-z-]` identifiers (no
  leading zeros on numeric pre-release identifiers).
* `semver.parse_canonical_release(text)` validates canonical release versions:
  `u32` core components without leading zeros and optional strict SemVer 2.0.0
  `-PRE` and `+BUILD` metadata with no length cap.

## Verification

```sh
hirsel fmt --check .
hirsel check .
hirsel test . --all --rerun
hirsel pack . -o /tmp/semver-1.0.0.hpkg
```

See [NOTICES.md](NOTICES.md) for reference revisions and licenses.
