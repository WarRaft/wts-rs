# wts-rs

Parser, editor and highlighter for WTS (`war3map.wts`,
`war3campaign.wts`), the string table that object data, triggers and map
info name as `TRIGSTR_<n>`. Structured like the other language crates;
everything not WTS-specific is [parser-rs](../parser-rs/README.md)'s.

## At a glance

- **Code:** `src/lexer.rs`, `parser.rs`, `ast.rs` (`Document`: `get`,
  `lookup`, `resolve`), `edit.rs` (`set_string`, `remove_string`, `apply`,
  `split_bom`), `lint.rs`, `semantic.rs`, `html.rs`, `printer.rs`,
  `main.rs`.
- **Build / test:** `cargo test`; `WTS_CORPUS=<folder> cargo test --release
  --test corpus -- --ignored`; `UPDATE_SNAPSHOTS=1 cargo test --test
  html_snapshot` after an intended change.
- **CLI:** `wts-rs [--ast|--dot|--html] file`; `--get <n> file`;
  `--resolve <text> file`.

## Rules

- **Parsing never fails as a whole:** a bad line goes to
  `Document::errors`, the rest parses. Checked on 209 files (26,539
  strings): no problems, every text matches a separate reading.
- **Edits change only their string:** `set_string(&doc, n, text)` gives
  text edits (lines between the braces replaced, or a new block at the end
  in World Editor's layout); `remove_string` drops a block and the blank
  line after; everything else, line breaks included, stays. Checked on the
  corpus: 3,574 strings set and removed, one added per file.
- Spans count after the BOM: `split_bom` takes it off, the writer puts it
  back.
- Highlighting comes straight from the scanner (works on broken files):
  `STRING` keyword, number, comment, braces operator, text string, colour
  codes regexp.

## Reference: format

```text
STRING 0
// Units: h000 (Knight), Name (unam)
{
Knight
}
```

- `STRING` and a number, then `// comments` (World Editor says there what
  uses it), then the text between `{` and `}`, each on its own line; blank
  lines between blocks.
- `TRIGSTR_003` and `TRIGSTR_3` both name string 3 (padding allowed in the
  file and in references).
- Text is every line up to the first line that is `}` alone (spaces
  allowed): `STRING 4` or `// ...` inside are text; a string can't hold a
  line that is only `}`.
- `|cAARRGGBB` starts a colour, `|r` ends it, `|n` a line break.
- Files start with a UTF-8 BOM and use `\r\n` (World Editor); both
  optional.
- Checked: a header is `STRING` + number alone on its line, followed by
  `{`; `{` follows a header; a string ends with `}`; outside strings a line
  is a header, a brace, a comment or blank.
- Lint: `duplicate-string` (a number defined twice).
