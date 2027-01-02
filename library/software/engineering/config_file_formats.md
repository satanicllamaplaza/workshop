---
title: Human-Readable Config and Recipe Formats
area: software/engineering
status: sourced
related: [settings_persistence, state_invalidation]
sources: ["Martin Kleppmann, Designing Data-Intensive Applications", "The Twelve-Factor App — III. Config", "Python documentation — configparser"]
---

# Human-Readable Config and Recipe Formats

## Plain-language definition

A human-readable config or recipe format is a text file describing settings,
operations, or data in lines or key/value structures that people can read and
edit. Good formats include a version marker, clear syntax, validation, and
predictable serialization so files round-trip.

## What it is / why it exists

Not every setting needs a database or binary format. Small tools benefit from
plain text files that can be inspected, diffed, copied, edited by hand, and
committed. Examples include editor recipes/presets, dotfiles, INI/TOML/JSON
configs, and line-based command lists.

The main challenges are not writing text; they are:

- **Versioning:** old files must remain loadable or produce useful errors.
- **Validation:** bad input must fail clearly without corrupting state.
- **Multi-field records:** operations may need several parameters plus
  selectors/text, not just one key/value pair.
- **Round-tripping:** save → load should preserve meaningful data and order.
- **Escaping/quoting:** whitespace, comments, and special characters must have
  clear rules.
- **Migration:** older versions may have different field orders or lack new
  fields; map them to defaults when loading.
- **Atomicity:** a malformed file should reject as a whole, not install half.

## How it works

### Structure and version header

A common line-based format starts with a header containing the format name and
version, for example:

```text
my_recipe 1
operation_name 42
- optional_disabled_operation 7
# comment
```

- The header identifies the format and version. Accept known older headers when
  practical (legacy compatibility), but always write the current header.
- Blank lines and comment lines (`#` at first non-space) are ignored.
- Record lines are parsed into typed values; the parser reports line numbers in
  errors.

Key/value (INI/TOML/YAML/JSON) formats use similar versioning/validation rules,
with their own escaping and type systems. Choose line-based formats when order
and hand-editing matter; choose structured formats when nesting/types are
important.

### Multi-field records and quoted values

A record may have a name plus several fixed-order parameters, including numeric
selectors, user text, and color fields. Two details make this workable:

- **Tokenization:** whitespace splitting is insufficient when a field can
  contain spaces. Support double-quoted strings with backslash escapes
  (`\"`, `\\`), reject unterminated quotes, and keep filter/record names able to
  contain spaces (for example by trying 1–2 leading tokens as the name and the
  remaining tokens as values).
- **Per-record field schema:** know how many parameters each record/kind takes
  and what each means. Validate count, selector names, text rules, and numeric
  ranges individually; report parameter index in errors.

When the format changes, bump the version header and parse older versions with
explicit field-order mapping and defaults for newly added fields. Serialize only
the current version. Keep UI-only state (fold/selection/preview mode) out of the
file if it does not describe the saved result.

### Parse into a temporary object

All-or-nothing validation:

1. Read the whole file (or stream into temporary records).
2. Validate header, syntax, names, and value ranges.
3. Build a temporary data structure.
4. Only after full success, replace live state.

Return errors with line number, offending token, and allowed range so users can
fix files. Do not mutate the application state while parsing.

### Validation and defaults

Validate names case-insensitively if that is friendly, but define serialization
using canonical lowercase names. Validate integers with strict parsing (reject
trailing text), check min/max, and reject unknown keys/operations unless forward
compatibility explicitly requires ignoring them. Defaults live in code for
missing optional fields.

### Serialization and round-trip

Write in a deterministic order (the semantic order of operations, not hash-map
iteration), with canonical names and values. Avoid locale-dependent formatting.
Test that parse(serialize(x)) yields the same semantic data; include disabled
entries/order if they matter.

### Comments and preserving user data

If preserving comments/order on edit is required, use a format/library that
tracks formatting or treat the file as read-only/generated. Simple line parsers
typically strip comments on save. Document that behavior.

## Key details / values / failure signatures

- **Version check first:** unknown header should fail before interpreting lines.
- **Strict value parsing:** reject `12x`, empty tokens, overflow, out-of-range
  values; include expected range in the error.
- **Significant order:** ordered recipes/presets keep order in a sequence, not a
  set/map; parameter order within records is also significant.
- **Quoted fields:** escaping rules must round-trip exactly; reject unclosed
  quotes and handle backslash escapes explicitly.
- **Legacy mapping:** v1/v2 field reorders should be explicit and tested with
  fixtures; write only the current format.
- **No partial apply:** build into temporary state; swap only on success.
- **UI-only state omitted:** fold flags, selection, and preview-only modes are
  not part of saved records.
- **Canonical writing:** always write the current version/header even if legacy
  input is accepted.
- **Path/shell concerns:** config files are untrusted input; avoid executing
  content, resolving unsafe paths, or unbounded memory reads.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Half-loaded config after typo | Parser mutates live state while reading |
| Old files fail after update | Removed legacy header/field without compatibility |
| Save/load changes ordering | Stored ordered list as unordered map/set |
| Confusing error "invalid input" | Parser doesn't report line number/token/range |
| Locale-dependent decimal commas | Formatting not locale-independent |
| Comments disappear after save | Simple writer rebuilds from parsed data only |

## Related concepts

- [Settings Persistence and Validation](settings_persistence.md) — defaults,
  clamping, compatibility, and saving user preferences.
- [State Invalidation and Stale-Data Guards](state_invalidation.md) — validating
  loaded state before applying it.

## Sources

- Martin Kleppmann, *Designing Data-Intensive Applications*.
- The Twelve-Factor App — III. Config.
- Python documentation — `configparser`.

## Used in

### DeadPixel

- [DeadPixel 06 — Recipes and Validation](../../../laboratory/coding/lomo_labs/deadpixel/lessons/06_recipes_and_validation.md)
  — v2 multi-parameter/quoted-text records, legacy header/field mapping,
  case-insensitive names, strict integer/range checks, all-or-nothing parse, and
  round-trip serialization with UI fold state omitted.
