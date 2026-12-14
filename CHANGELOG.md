# Changelog

All notable changes to this project are documented in this file.

## Unreleased

---

## [0.20.1] — Dependency updates and JSON parsing fixes

### 🐛 Fixes

- **JSON parsing security** — Upgrade `serde_json` to 1.0.157 to address
  vulnerabilities in stack-depth handling and map deserialization.

### 🛠️ Other

- **Dependency updates** — Refresh direct Rust dependencies and remove the
  unused `lazy_static` dependency.

---

## [0.20.0] — Automated crates.io publishing

### 🛠️ Other

- **Crates.io publishing** — Publish releases automatically after the GitHub
  release is published and all CI checks pass.
- **Release version check** — Confirm the release tag matches the package
  version before publishing. (#84)

---

## [0.19.0] — Song outline API

### ✨ Features

- **Song outline** — Expose `Song::outline()` and `SongOutlineItem` with
  ordered section titles, occurrence indexes, repeat counts, and total duration
  in notated meter beats. (#83)

---

## [0.18.3] — HTML chord spacing

### 🐛 Fixes

- **HTML chord spacing** — Measure rendered chord labels and add spacing only
  when they collide; preserve lyric flow and hyphenate collisions inside words.

---

## [0.18.2] — Empty translated lyric fragments

### 🐛 Fixes

- **Empty translated lyric fragments** — Ignore empty chordless fragments
  when joining HTML lyric parts so they cannot add a leading hyphen; preserve
  empty chorded parts for chord alignment.

---

## [0.18.1] — Translated lyric fallback fix

### 🐛 Fixes

- **Translated lyric fallback** — Preserve explicitly empty translated
  fragments so primary-language text does not leak into translated chord sheets. (#275)

---

## [0.18.0] — Nashville sharp degrees and translation alignment

### ✨ Features

- **Nashville sharp scale degrees** — Accept sharp degree spellings on input
  (for example, `#5`) and format them using the equivalent flat degree (`b6`).

### 🐛 Fixes

- **Worship Pro translated lyrics** — Keep translated lyrics aligned with
  their corresponding chords, including lyrics before the first chord.

---

## [0.17.0] — PDF import and capo-aware rendering

### ✨ Features

- **PDF song import** — Import searchable SongSelect-style chord sheets,
  including song metadata, sections, lyrics, and chords, then convert them to
  supported output formats.
- **Capo-aware rendering** — Add the CLI `--capo` option and HTML APIs that
  preserve chord shapes while updating the sounding key metadata.

### 🐛 Fixes

- **Markdown chord-only rows** — Keep adjacent chord tokens separated so
  chord-only lines round-trip without being parsed as lyric text.

---

## [0.16.0] — Aligned Markdown song format

### ✨ Features

- **Aligned Markdown input/output** — Read and write YAML-front-matter song
  files with monospace-aligned chord and lyric text, multilingual lines,
  comments, section repeats, chord durations, and song metadata.
- **Markdown CLI conversion** — Accept `.md` and `.markdown` files as input
  and output formats, including case-insensitive extension matching.

---

## [0.15.0] — SongBeamer and ProPresenter I/O

### ✨ Features

- **Experimental ProPresenter input/output** — Read and deterministically write
  modern protobuf `.pro` presentations with CCLI metadata, arrangements, lyrics,
  music keys, and native stage-display chord attributes.
- **ProPresenter CLI conversion** — Route `.pro` input and output
  case-insensitively while retaining `.chopro`, `.cp`, and `.wp` for ChordPro.

- **SongBeamer input/output** — Read `.sng` files in SongBeamer's supported
  encodings and write deterministic UTF-8/BOM `#Version=3` files with metadata,
  multilingual lyrics, verse order, and native base64 chord positions.
- **SongBeamer CLI conversion** — Accept `.sng` as both an input and output
  extension, including case-insensitive extension matching.

---

## [0.14.0] — Apply song flow before render

### ✨ Features

- **`Song::apply_flow`** — Reorders and repeats sections on the song itself before rendering. Empty flow is a no-op.
- **`Song::fill_section_references`** — Copies lyric bodies from earlier sections into empty reference sections.
- **`Song::custom_flow` / `Song::flow_items`** — Return the default flow and distinct section items as `SongFlowItem` values. Content variants that share a title are distinguished by `occurrence_index` instead of title suffixes like ` [2]`.

### 🔄 Breaking changes

- **Custom song flow** — Renderers no longer accept an optional flow argument. Call `Song::apply_flow` first, then render as usual. Invalid flows surface as `Error::InvalidSongFlow`.
- **`SongFlowItem`** — Adds `occurrence_index`; moved to its own module.
- **`Song::transpose`** — Renamed to `Song::apply_key`.
- **Removed helpers** — `Song::distinct_section_names`, `Song::section_flow_names`, `Song::language_list`, `Song::artist_list`, and `Song::artist_slice`. Use `flow_items`, `custom_flow`, and the public metadata vectors instead.

---

## [0.13.0] — Custom song flow rendering

### ✨ Features

- **Custom song flow rendering** — HTML, terminal, and char-page renderers accept an optional `SongFlowItem` flow to reorder and repeat sections. Absent or empty flow preserves the song's stored section order. (#71)
- **`Song::section_flow_names`** — Returns ordered section labels with repeat counts for the song's default flow.
- **`Song::distinct_section_names`** — Returns unique section names in first-seen order, with structural suffixes like ` [2]` for content variants.

### 🛠️ Other

- **Renderer API** — `format_render`, `format_html`, `format_html_page`, `format_html_sections`, and `format_char_pages` now return `Result` and take an optional flow argument. Invalid flows surface as `Error::InvalidSongFlow`.

---

## [0.12.4] — Worship Pro text-only translation import

### 🐛 Fixes

- **Worship Pro text-only `&` lines** — Chord-free translation lines after a single text-only lyric now merge into the same part's `languages` vector (e.g. `Zeile 1` + `&Line 1`), fixing mixed-language HTML output. (#70)
- **Worship Pro multi-part `&` lines** — Reject chord-free `&` translations when the previous line has multiple chord parts; translations must repeat the exact chord sequence. (#70)

---

## [0.12.3] — Simplified line translation fallback

### 🐛 Fixes

- **Line translation fallback** — HTML and terminal output now fall back to the primary language per part via `Part::text_for_language` when a requested translation slot is missing or empty, instead of rendering blank lines or mixing primary and secondary text on the same line.

### 🛠️ Other

- **Removed per-line fallback heuristics** — Drops `text_for_language_exact` and line-level fallback selection from 0.12.1–0.12.2. Worship Pro multi-language export is unchanged: each `&` line remains a separate language slot.

---

## [0.12.2] — Worship Pro multilingual export fix

### 🐛 Fixes

- **Worship Pro multilingual export** — Export no longer applies primary-language fallback to `&` translation lines, so multi-language Worship Pro round-trips stay slot-accurate. (#67)

---

## [0.12.1] — Primary-language fallback for missing translations

### 🐛 Fixes

- **Line translation fallback** — When a requested line translation is missing or empty, renderers now fall back to the primary language instead of dropping the text. (#65)

---

## [0.12.0] — German H alias, CLI HTML input & HTML fix

### ✨ Features

- **German H alias for B** — German chord charts use H for B natural and Hm for B minor. Parse `H` like `B` in roots, keys, and slash bass so Worship Pro imports succeed; output still uses English B spellings (#64).
- **CLI HTML input** — The `chordlib` binary accepts Ultimate Guitar `.html` song files via the existing HTML parser (#62).

### 🐛 Fixes

- **HTML multi-byte whitespace** — Line rendering no longer panics on UTF-8 whitespace such as U+2005 (FOUR-PER-EM SPACE) when splitting word spans (#63).

### 🛠️ Other

- **Dependencies** — Updated clap, scraper, serde_json, and askama (#62).

---

## [0.11.0] — Keyed Nashville input & HTML sections

### ✨ Features

- **Keyed Nashville numeral input** — With `{key: …}`, chord roots written as Nashville numerals (`[1]`, `[b7]`, `[6m/1]`, …) are parsed as scale degrees relative to the key. Letter roots (e.g. `[C]`, `[F#]`) continue to use absolute pitch-class parsing. Chromatic Nashville spellings `b2`–`b7` are accepted on input.
- **HTML section rendering** — New `FormatHTML::format_html_sections` returns each song section as HTML plus CSS, without the full page wrapper — useful for embedding sections in custom layouts. `format_html_page` now reuses the same section rendering path.

---

## [0.10.0] — Root-aware slash bass & B fifth spelling

### 🐛 Fixes

- **Key of B — fifth spelling** — The default letter matrix spells the perfect fifth above B as **F#** instead of Gb (#61).

### ✨ Features

- **Slash bass and written root** — Chord roots parsed with `#` or `b` (e.g. `C#`, `Bb`) set a `RootSpellingHint` used when spelling slash bass, so pairs like **C#/F#** stay consistent instead of mixing in Gb. New API: `RootSpellingHint`, `ChordRepresentation::symbols_with_root_spelling`, `SimpleChord::format_with_key_root_spelling`, and `Chord::with_root_spelling_hint` (#61).

### 🛠️ Other

- **`Chord` JSON** — Optional `root_spelling_hint` (`default` / `prefer_sharp` / `prefer_flat`); omitted in older payloads. `Chord::transpose` resets the hint to default (#61).
- **Flat roots** — With a flat-written root, some slash chords align the bass to the same convention (e.g. **Bb/F** in key F may format as **Gb/Db** rather than Gb/C#) (#61).

---

## [0.9.0] — Default spelling matrix & keyed ChordPro parsing

### Breaking changes

- **Keyed ChordPro** — With `{key: …}`, chord roots must use **letter spellings** (e.g. `[C]`). Nashville numerals inside brackets (`[1]`, `[b7]`, …) are no longer interpreted as scale degrees. Nashville **output** (`ChordRepresentation::Nashville`) from letter chords is unchanged (#60).
- **`Chord` serde** — Removed field `main_is_nashville_numeral`; unknown JSON keys remain ignored by default deserialization (#60).

### 🛠️ Refactor

- **Default chord spelling** — Per-key symbol tables, `ChordRepresentation::symbols`, and slash-bass spelling aligned with the chord-root row; `SimpleChord::format` simplified; ChordPro tests and HTML benchmarks updated (#60).

---

## [0.8.3] — Nashville b7 spelling

### 🐛 Fixes

- **Nashville `b7` (default letters)** — Keyed numerals such as `b7` now print the diatonic lowered seventh (e.g. `Bb` in `C` instead of `A#`). Letter chords and ChordPro transposition behavior are unchanged (#58, #59).

### 🛠️ Other

- **`Chord` serde** — Optional `main_is_nashville_numeral` (default `false`) records whether the root came from the Nashville parse path with a song key; it is cleared on `normalize`.

---

## [0.8.2] — ChordPro pipe bars, HTML grid & chord spacing

### 🐛 Fixes

- **ChordPro pipe bars** — Empty bracket groups inside `|` bar lines are ignored; measures that use `|` are split so each bar matches a full notated measure (#56, #57).
- **ChordPro `{copyright}`** — Directive is emitted with the correct spelling (#52).
- **HTML chord-only bars** — Bar grid aligns when consecutive chord-only lines have different lengths (#54).
- **Chord text** — Unicode space separators are normalized and stripped consistently when parsing chord symbols (#55).

---

## [0.8.1] — Nashville degrees & key-aware ChordPro

### 🐛 Fixes

- **Nashville scale degrees** — Nashville output no longer double-counts the song key; chord roots use the correct degree relative to the key (#50, fixes #49).
- **ChordPro + key** — With a resolvable `{key: …}`, chord roots are parsed key-relative so Nashville numerals and letter chords align with the key; documents absolute vs key-relative conventions on `Chord` and `SimpleChord::normalize` (#50).

---

## [0.8.0] — Song vectors, chord spelling & HTML bars

### ✨ New features

- **🎸 HTML equal-length chord segments** — When every chord segment in a full bar has the same duration, render chord names only (no per-beat `/` or `·` continuation tokens). Partial bars and unequal lengths keep the beat grid. (#47)

### 🐛 Fixes

- **Chord spelling (slash bass)** — `Chord::format` now emits extensions before the slash bass (e.g. `C4/E` instead of the incorrect `C/E4`). (#44)
- **HTML bar continuation** — When explicit chord segments end before the bar duration, remaining beat cells continue the last harmony with `/` instead of `·`. (#45)

### ⚠️ Breaking change & migration

**`Song` uses vectors only for titles, artists, and languages (#46)**

Scalar `title` / `artist` / `language` and `Option<Vec<…>>` wrappers are removed. Primary values come from index 0 via `title()`, `artist()`, and `language()` (empty string when the vector is empty). ChordPro parsing and Worship Pro I/O use the vectors directly; serde defaults missing fields to empty `Vec`s.

**What to do:** Update downstream code to the new public `Song` fields and getters. If you deserialize stored JSON, align payloads with the new shape or rely on serde defaults where applicable.

---

## [0.7.0] — HTML bars, chord parsing & layout

### ✨ New features

- **🎸 HTML 6/8 chord-only bars** — Compound-beat and two-eighth layouts for 6/8 time; continuation uses `/` or `·` when the second beat splits. (#37)
- **🎸 HTML full-bar chords** — When one harmonic segment spans the full bar, render only the chord symbol (no per-beat `/` or `·` fillers). (#39)

### 🐛 Fixes

- **Chord duration in meter** — Interpret `:n` chord duration in meter beats consistently in layout. (#36)
- **Locale decimals** — Accept comma as the decimal separator in chord duration tokens (normalized to a dot for parsing). (#35)
- **Slash bass spelling** — Derive default slash-bass letter names from the root, semitone interval to the bass, and enharmonic tables (parsing still accepts `B#`, `E#`, `Cb`, `Fb`). (#34)

### 🛠️ Other

- **GitHub** — Bug and feature issue templates with structured fields. (#33)

---

## [0.6.0] — Repeat, Nashville & tags

Lots of improvements since 0.5.0: ChordPro repeat directives, Nashville number notation, custom metadata tags, multi-language content, better HTML bar rendering, and Worship Pro timing fixes. One breaking change: Ultimate Guitar is no longer fetched over HTTP by the crate (see migration below).

### ✨ New features

- **🔄 ChordPro repeat directives** — Parse and emit `{repeat}` and `{repeat: N}`; section repeat counts are preserved and shown in HTML. (#17)
- **🎹 Nashville number notation** — ChordPro I/O supports Nashville chords (e.g. `[1][4][5]`) when key is a letter name; use `--nashville` when writing. (#18)
- **🏷️ Custom tags** — Songs have a `tags` map; ChordPro `{meta: name value}` is read/written for filtering and finding songs. (#28)
- **🌍 Multi-language song content** — Support for multiple titles, artists, and languages; ChordPro and Worship Pro I/O handle multi-language lines. (#24)
- **🥁 Beat slashes in HTML** — Chord-only lines are rendered as bars with one symbol per beat (chord or `/`). (#19)
- **⏱️ Worship Pro timing** — Chord duration as milliclicks and decimal clicks in the format. (#16)

### 🐛 Fixes

- **Chord duration in compound meter** — `:n` on chords is interpreted as **notated beats** (denominator of the time signature), so in 6/8 a `:1` chord spans one eighth-note column in HTML/SVG bar grids; 4/4 behavior is unchanged. (#30)
- **Ultimate Guitar import** — First section is no longer dropped when it has a section title (e.g. `[Verse 1]`). (#20)
- **Worship Pro export** — Repeat directives are preserved on export. (#23)
- **ChordPro import** — CCLI repeat markers `[||:]` and `[:||]` are stripped so import succeeds. (#6)

### 🛠️ Other

- **CI** — GitHub Actions workflow with `cargo fmt`, `cargo clippy`, `cargo test`. (#27)
- **Code quality** — Refactor, dependency updates, Clippy clean, and HTML rendering benchmarks. (#25)
- **Docs** — README improvements.
- **Chore** — `.DS_Store` removed from tracking. (#4)

### ⚠️ Breaking change & migration

**Ultimate Guitar HTTP fetching removed**

The crate no longer fetches Ultimate Guitar pages. The `download` feature and `reqwest` are gone. The CLI only accepts ChordPro (or ChordPro-like) files.

**What to do:** If you need Ultimate Guitar content, fetch or save the HTML yourself and call:

```rust
chordlib::inputs::ultimate_guitar::load_html(&html)
```

Parsing behavior is unchanged; only the way you obtain the HTML changes.

### 📦 JSON / database migration (songs stored as JSON)

The internal song model is used by some users for storage (e.g. JSON in a DB). Schema changes in 0.6.0 are **backward-compatible for reading**:

- **Song:** New optional fields `titles`, `artists`, `languages`, and new `tags` (object). When these are missing, 0.6.0 deserializes as `None` or empty `tags`. No change required to existing JSON for 0.6.0 to load it.
- **Section:** New field `repeat_count` (default `1`). Missing field is treated as 1.
- **Part:** Unchanged (`languages` array as before).

**If you store song JSON in a database:**

- **Option A — No migration:** Keep existing documents as-is. 0.6.0 will read them correctly. New or updated songs may include `titles`, `artists`, `languages`, `tags`, and `repeat_count`.
- **Option B — Normalize stored documents:** Run a one-off migration that adds default values so every document has the new shape (e.g. add `"tags": {}` where missing, `"repeat_count": 1` on sections).
- **Option C — Schema validation:** If you validate with a JSON Schema (or similar), update it to allow the new optional Song fields and the new Section field so 0.6.0 output is accepted.

**Summary:** No mandatory migration for reading; optional migration only if you want a uniform schema or stricter validation.

---

## [0.5.0] and earlier

See git history or tags for earlier releases.

[0.20.1]: https://github.com/xilefmusics/chordlib/releases/tag/0.20.1
[0.20.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.20.0
[0.19.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.19.0
[0.18.3]: https://github.com/xilefmusics/chordlib/releases/tag/0.18.3
[0.18.2]: https://github.com/xilefmusics/chordlib/releases/tag/0.18.2
[0.18.1]: https://github.com/xilefmusics/chordlib/releases/tag/0.18.1
[0.18.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.18.0
[0.17.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.17.0
[0.16.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.16.0
[0.15.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.15.0
[0.14.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.14.0
[0.13.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.13.0
[0.12.4]: https://github.com/xilefmusics/chordlib/releases/tag/0.12.4
[0.12.3]: https://github.com/xilefmusics/chordlib/releases/tag/0.12.3
[0.12.2]: https://github.com/xilefmusics/chordlib/releases/tag/0.12.2
[0.12.1]: https://github.com/xilefmusics/chordlib/releases/tag/0.12.1
[0.12.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.12.0
[0.11.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.11.0
[0.10.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.10.0
[0.9.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.9.0
[0.8.3]: https://github.com/xilefmusics/chordlib/releases/tag/0.8.3
[0.8.2]: https://github.com/xilefmusics/chordlib/releases/tag/0.8.2
[0.8.1]: https://github.com/xilefmusics/chordlib/releases/tag/0.8.1
[0.8.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.8.0
[0.7.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.7.0
[0.6.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.6.0
[0.5.0]: https://github.com/xilefmusics/chordlib/releases/tag/0.5.0
