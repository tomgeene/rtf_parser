# Strategic review of `rtf_parser`

**Date:** 2026-08-17
**Scope:** library health, correctness, packaging, alternatives, and whether to keep maintaining it
**Decision (2026-08-17):** the project is **unmaintained**. The remaining consumer app is itself retiring soon and can keep using `1.1.1`. Hex retirement of published versions can wait until that app is gone, so its CI is not forced to ignore retirement warnings.

This review is based on the current `main` tree (v1.1.1), Hex/GitHub telemetry, and a comparison with [d0rianb/rtf-parser](https://github.com/d0rianb/rtf-parser) 0.4.3 (released 2026-06-11).

---

## 1. What this library is

`rtf_parser` is an Elixir package that exposes one NIF, `RtfParser.parse/1`. The Rust crate under `native/rtfparser` is not a thin wrapper around crates.io `rtf-parser`. It is a **vendored, edited copy** of that crate from around March 2024, with Rustler `NifStruct` / `NifTaggedEnum` derives painted onto the types.

The public story and the actual API disagree:

| Claim | Reality |
| --- | --- |
| README / Hex: "converting RTF to plain text" | `parse/1` returns a structured document, not a string. There is no `to_plain_text/1`. |
| README: "wrapper around the `rtf-parser` crate" | Cargo.toml depends only on `rustler` and `derivative`. Upstream is copied, not linked. |
| README install snippet: `{:rtf_parser, "~> 0.1.0"}` | Published version is `1.1.1`. |
| `@spec parse(binary()) :: RtfDocument.t()` | Rustler encodes `Result` as `{:ok, doc} \| {:error, reason}`. |
| Elixir structs `RtfParser.Header`, `font_table: []`, `font_ref: %{}` | NIF emits `RtfParser.RtfHeader`, a font **map**, and an integer font ref. |

The Elixir module is a Rustler stub plus unused / inaccurate struct definitions. The real schema lives in Rust.

---

## 2. Ecosystem position

| Signal | Value | Reading |
| --- | --- | --- |
| Hex all-time downloads | 1,076 | Very small audience |
| Hex last 7 days | 0 | No active pull |
| Hex last 90 days (`recent`) | ~205 | Occasional CI or stale lockfiles, not a community |
| GitHub stars / forks / issues / PRs | 0 / 0 / 0 / 0 | No public collaboration |
| Public dependents | none found | Nobody is building on this API |
| Last feature commit | 2024-03-20 | 29 months of no parser work |
| Last release | 2025-02-03 | Rustler 0.36 bump only |
| Community | you, as sole author and Hex owner | Single-maintainer, no backup |

There is no competing **structured** RTF parser on Hex. That sounds like a moat; it is not. Almost everyone who touches RTF in Elixir wants **text extraction**, and they already have better tools (Pandoc, Tika, `anydoc_ex`). A unique API that nobody uses is a liability, not an asset.

RTF itself is a declining interchange format. Word, Google Docs, and email clients still emit it, but new product work almost never needs a style-aware RTF AST.

---

## 3. Architecture assessment

### 3.1 The fork is the central problem

Commit `0db226b` ("implemented custom version of rtf_parser") copied the Rust parser in-tree so the types could derive Rustler encodings. That decision froze the hardest part of the library.

Upstream has since shipped unicode (`\uN` / `\ucN`), color tables, character sets, special characters (`\emdash`, quotes, `\tab`, `\line`), group-state inheritance, and several parser-performance changes. This repo still has the March 2024 behaviour, including bugs upstream later fixed.

Maintaining a NIF **and** a parser fork means every RTF-spec fix is yours. That is not a sustainable shape for a ~1k-download package.

### 3.2 The Elixir layer is not an API

`lib/rtf_parser.ex` does not own the contract:

- Nested modules (`Header`, `Painter`, …) are never what `parse/1` returns.
- `StyleSheet` is an empty module; Rust sends `%RtfParser.StyleSheet{}`.
- Docs describe `Header` and `RtfDocument.t()`; tests assert on `RtfParser.RtfHeader` and `{:ok, _}`.
- There are no `@type` definitions, no `to_plain_text/1`, no options, no streaming API.

A consumer who reads the module (or HexDocs) cannot correctly call the library.

### 3.3 NIF packaging is incomplete

A Hex NIF package that expects users to compile Rust is not really distributable.

Current gaps:

- No `rustler_precompiled`. Every consumer needs a Rust toolchain.
- `rustler` is a **required** Hex dependency (`~> 0.36.1`, not `optional: true`). Consumers inherit your compiler plugin.
- `parse/1` is a normal NIF, not `DirtyCpu`. A large RTF file blocks a scheduler thread.
- No GitHub Actions, no NIF build matrix, no checksum file.
- `package.files` omits `native/rtfparser/Cargo.lock` only if the glob misses it; `Cargo*` is included, but there is no `priv` artifact story for precompiled binaries.
- Rustler is at 0.38.0 (May 2026). This package is still on 0.36.1.

### 3.4 Tests do not protect the product

Elixir coverage is two cases: one happy-path document and empty input. The expected struct is a snapshot of current (buggy) behaviour, including `line_multiplier: 0` versus the Elixir default of `1`.

Rust unit tests reference `native/rtfparser/resources/tests/*.rtf`, which is not in the repo. `cargo test` cannot run as published.

There is no CI, no fixture corpus from Word / TextEdit / LibreOffice, and no property tests for lexer indexing.

---

## 4. Correctness bugs (in this tree)

These are real parser defects, not style nits. Several are already fixed upstream.

### 4.1 `\u` is mapped to underline

```158:159:native/rtfparser/src/tokens.rs
            r"\u"             => ControlWord::Underline,
            r"\ul"            => ControlWord::Underline,
```

In the RTF spec, `\uN` is a Unicode code unit and `\ul` is underline. Word-generated files use `\u` constantly. This library treats them as underline toggles and **drops the character**. Upstream maps `\u` → `Unicode` and `\ul` → `Underline`.

### 4.2 Groups do not inherit formatting

```110:112:native/rtfparser/src/parser.rs
                Token::OpeningBracket => {
                    painter_stack.push(Painter::default());
                }
```

RTF groups inherit the parent painter. `{{\b bold} still bold}` should stay bold after the inner group. This push of `Painter::default()` resets styles at every `{`. Upstream clones the current `ParserState` instead.

### 4.3 Lexer indexes UTF-8 as if it were bytes-per-char

`Lexer::scan` increments `current_index` by one per `char`, then slices with `src[slice_start_index..current_index]`. That is a byte range. Any multi-byte UTF-8 already in the input (or produced by a previous decode) can panic or split a character.

### 4.4 `\'hh` is not a code-page decode

`u8::from_str_radix` + `char::from(byte)` treats the hex escape as Latin-1. That is wrong for `\ansicpg1252` (and Mac / OEM pages). Bytes such as `0x80` / `0x92` are not the Unicode characters Word intended.

### 4.5 Structural RTF is ignored

Parsed in the token enum, never applied:

- `\par` (paragraph break; not emitted as `"\n"`)
- `\line`, `\tab`
- `\fi` / `\li` / `\ri` (indent fields stay 0)
- `\colortbl` / `\cf` (no color table, no color on `Painter`)
- `\emdash`, `\endash`, quotes, `\bullet`
- character sets other than `\ansi`
- font families other than `\fnil`, `\froman`, `\fswiss`
- stylesheet (explicit `TODO`)

`get_text()` exists on the Rust `RtfDocument` and is never exported.

### 4.6 Painter / paragraph state is process-global in the body loop

Paragraph state is a single `paragraph` binding, not stacked with the painter. Combined with the default-painter push, nested groups corrupt both character and paragraph formatting.

---

## 5. Documentation and release hygiene

- `CHANGELOG.md` still lists only `v0.1.0`.
- README is the Mix generator stub, plus an outdated crate claim.
- Hex description says "plain text"; the NIF returns an AST.
- HexDocs are generated from the inaccurate `@moduledoc` / `@spec`.
- LICENSE is MIT under "tomgeene" only. The vendored parser is MIT from [d0rianb/rtf-parser](https://github.com/d0rianb/rtf-parser) and needs attribution.
- `.devcontainer` is a generic Phoenix + Postgres template, not a library toolchain. The post-create script it references (`scripts/install.sh`) does not exist.
- No `source_url` / `homepage` in `mix.exs` extras, no `docs` config, no `dialyzer` / `credo`.

None of this is hard to fix. None of it matters if the package is retired.

---

## 6. Alternatives

Pick by **job to be done**, not by "is there an RTF parser".

### 6.1 You only need plain text (most cases)

| Option | Fit | Cost |
| --- | --- | --- |
| **Pandoc** via [`pandex`](https://hex.pm/packages/pandex) or `System.cmd` | Best fidelity for Word/LibreOffice RTF. Also HTML, DOCX, Markdown. | External binary. `pandex` itself is stale (2019) but Pandoc is not. |
| **[`anydoc_ex`](https://hex.pm/packages/anydoc_ex)** | RTF among many office formats → GFM. | New (2026), NIF/bindings complexity of its own. |
| **Apache Tika** | Industrial text extraction, many formats. | JVM service. Right answer for a pipeline, wrong for a Hex library. |
| **Python `striprtf`** as a Port | Tiny, well-worn, text-only. | Another runtime. Fine internally, poor as a Hex dep. |

If this package exists to strip RTF from email or CMS paste, **do not maintain a parser**. Shell out to Pandoc or Tika.

### 6.2 You need a structured RTF AST in Elixir

| Option | Fit | Cost |
| --- | --- | --- |
| **Thin NIF over crates.io `rtf-parser` 0.4.3** + `rustler_precompiled` | Same AST shape you already expose. Upstream has the unicode / color / special-char work. | You maintain bindings, CI artifacts, and an Elixir API. You do **not** maintain a lexer. |
| **`rtf-parser-tt` 0.5.0** | Fork that advertised special-char fixes; upstream 0.4.3 now has those words. | Extra moving part. Prefer upstream unless you hit a specific gap. |
| **`rtf-grimoire`** | Lexer only, nom-based, last release 2023. | You would still write the parser. |
| **Pure Elixir parser** | No Rust toolchain, easy Hex publish, easy debug. | Months of spec work to reach Word-real files. Not justified at this download volume. |
| **Keep the current fork** | You already understand the types. | You own every remaining spec bug. Worst option. |

### 6.3 You no longer have an RTF product need

Do not replace the library. Retire it.

---

## 7. Should you keep maintaining this?

### Maintenance cost if you stay on Hex

A responsible NIF package needs, on an ongoing basis:

1. Precompiled artifacts for Linux/macOS (and probably Windows) × `x86_64`/`aarch64` × a NIF version.
2. Checksum file in the Hex tarball.
3. Rustler upgrades (0.36 → 0.38 already pending; MSRV has moved).
4. OTP/Elixir compatibility checks.
5. A real fixture corpus and CI.
6. Either a crate dependency bump process, or continued parser maintenance.

That is a lot of moving parts for a library with no issues, no dependents, and no recent downloads.

### Decision rule

**Keep a public package only if both are true:**

1. You (or a product you ship) still parse RTF **in production** and need style blocks, not just text.
2. You are willing to own Hex releases and a precompiled NIF matrix for the next few years.

If (1) is false, retire. If (1) is true and (2) is false, keep the code as a **private app dependency** and retire the Hex package so you are not implying support.

If both are true, do not "update the fork". Re-bind upstream.

### Decision: unmaintained, Hex retire later

Done in this change:

1. Unmaintained banner on the README, plus matching notes in `mix.exs`, `@moduledoc`, and the changelog.
2. Source stays up; MIT allows anyone to fork if a need appears.

Deferred until the last consumer app is gone (Hex retirement warns on `mix deps.get` and fails `mix hex.audit` unless ignored):

```text
mix hex.retire rtf_parser 1.1.1 deprecated --message "Unmaintained. Use Pandoc/anydoc_ex for text extraction."
```

Repeat for earlier versions if you want the whole package marked retired on Hex. Archiving the GitHub repo is optional and does not break Hex or git dependencies.

---

## 8. If you do continue: the only sane rebuild

Do not incrementally patch the vendored lexer. The delta versus upstream is already large, and you will re-litigate bugs they have fixed.

### Target shape

```
Elixir API  →  rustler_precompiled NIF  →  rtf-parser = "0.4.3"
```

`native/rtfparser` should be a few hundred lines: map `rtf_parser::RtfDocument` into NIF structs (or a single JSON/ETF payload). Delete the copied lexer/parser/header/paragraph modules.

### Elixir API (small, documented, tested)

```elixir
@spec parse(binary()) :: {:ok, RtfParser.Document.t()} | {:error, RtfParser.error()}
@spec to_plain_text(binary() | RtfParser.Document.t()) :: {:ok, String.t()} | {:error, RtfParser.error()}
```

Define the structs and types **in Elixir** to match what the NIF actually returns. Drop the unused `Header` / empty `StyleSheet` modules or make them the real ones.

Mark `parse/1` as a dirty CPU NIF. Cap input size.

### Packaging

- `{:rustler, "~> 0.38", optional: true, runtime: false}`
- `{:rustler_precompiled, "~> 0.9"}`
- GitHub Actions using the official precompilation workflow
- Checksum file in `package.files`
- Elixir 1.16 / OTP 26 as the documented floor (already implied)

### Tests

- Golden files from Word, TextEdit, LibreOffice, and Outlook
- Unicode (`\u`, `\'hh` + `\ansicpg1252`), nested groups, color table, `\par` / `\line`
- Error cases: empty, truncated, non-RTF
- A `to_plain_text/1` assertion, since that is what Hex says you do

### Docs

Rewrite README with a real example, correct version constraint, platform notes (precompiled vs `RUSTLER_PRECOMPILED_*_BUILD=1`), and a changelog that matches tags.

Retain upstream copyright in `NOTICE` or `LICENSE`.

### What not to do

- Do not add HTML/Markdown renderers, writers, or a stylesheet interpreter until the read path is correct and precompiled.
- Do not rewrite the parser in Elixir "while you're here".
- Do not keep `derivative` or in-tree copies of upstream modules.

---

## 9. Priority list (only if continuing)

| Priority | Item | Why |
| --- | --- | --- |
| P0 | Decide retire vs rebuild | Everything else depends on this |
| P0 | If rebuild: depend on `rtf-parser` 0.4.3, delete the fork | Fixes `\u`, inheritance, special chars, colors in one step |
| P0 | `rustler_precompiled` + CI artifacts | Makes the Hex package usable |
| P1 | Real Elixir typespecs, `{:ok, _} \| {:error, _}`, `to_plain_text/1` | Matches docs and tests |
| P1 | Dirty NIF + input limit | Scheduler safety |
| P1 | Fixture tests + CI (`mix test` on precompiled and force-build) | Prevents another silent freeze |
| P2 | Rustler 0.38, ExDoc, changelog, README, attribution | Hygiene |
| P2 | Color / charset / indent surfaced in the Elixir structs | Feature parity with upstream |
| P3 | Optional HTML or Markdown renderer | Only if a real consumer asks |

---

## 10. Conclusion

This library solved a real problem in 2024: Elixir had no convenient RTF AST. The implementation path — copy a young Rust crate and bind it with Rustler — was reasonable for a spike. It is not a maintainable Hex package in 2026.

Upstream `rtf-parser` is still small (17 GitHub stars) but it is the living parser. This repo is a stale snapshot with a wrong `\u` mapping, broken group inheritance, no precompiled NIF, and no users asking for releases.

**Decision:** mark the repository unmaintained and leave `1.1.1` installable. Do not rebuild the NIF or evolve the vendored lexer. Optionally run `mix hex.retire` on published versions after the last consumer app is gone.
