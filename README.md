# RtfParser

> [!WARNING]
> **This project is unmaintained.** There will be no further releases, bug fixes, or security updates.
> Existing applications may keep depending on `1.1.1` from Hex or this git repository until they move off RTF.
> See [the strategic review](docs/STRATEGIC_REVIEW.md) for alternatives and the rationale.

This is an Elixir RTF parser. It uses a Rust NIF whose sources live under `native/rtfparser` (a vendored, edited copy of [`rtf-parser`](https://crates.io/crates/rtf-parser) from 2024). `RtfParser.parse/1` returns a structured document, not a plain-text string.

## Status

| | |
| --- | --- |
| Latest release | `1.1.1` (2025-02-03) |
| Maintenance | Unmaintained as of 2026-08-17 |
| Hex | Package remains installable. A Hex retirement may follow once remaining consumers are gone. |

If you still need RTF in Elixir:

- **Plain text:** [Pandoc](https://pandoc.org) (`System.cmd` or [`pandex`](https://hex.pm/packages/pandex)), [`anydoc_ex`](https://hex.pm/packages/anydoc_ex), or [Apache Tika](https://tika.apache.org)
- **Structured AST:** a thin NIF over crates.io [`rtf-parser`](https://crates.io/crates/rtf-parser) 0.4.3 or later, with `rustler_precompiled`

## Installation

```elixir
def deps do
  [
    {:rtf_parser, "~> 1.1.1"}
  ]
end
```

A git dependency also works if you want to avoid Hex retirement warnings later:

```elixir
def deps do
  [
    {:rtf_parser, github: "tomgeene/rtf_parser", tag: "v1.1.1"}
  ]
end
```

Documentation, when published, is at <https://rtf-parser.hexdocs.pm>.
