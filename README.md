# blood-fmt

A conservative formatter for Blood, written in Blood (pure `std`, no deps).
Upstream has no `blood fmt` yet and `blood lsp` advertises no formatting,
so this fills the gap as an external formatter (Neovim conform calls it
on save for `.blood` files).

## Usage

```sh
blood build -o ~/.local/bin/blood-fmt   # or: blood run   (in this repo)
blood-fmt FILE...                       # format in place; dirs walk *.blood
blood-fmt --check FILE...               # list would-change files, exit 1
blood-fmt -                             # stdin -> stdout
```

Exit codes: `0` ok, `1` = `--check` found differences, `2` = error.
Unparseable input (unterminated literal, unbalanced brackets) is refused
with a message and never written back.

## How it works

`src/lexer.blood` tokenises source (strings — including interpolations
and nested literals — are single tokens, so bracket matching downstream
is sound). `src/format.blood` then walks the token stream:

- Pairing of `()[]{}` with kind classification for braces
  (block / brace-list / match / catch) by content scan.
- Transparent pairs: parens/brackets/struct-literals whose first
  content token sits on the opener line add no indent level
  (`emit(b, [`, `push_linear(fork {`, `Const { dst: r, value: ... }`).
- Arm-body indent levels for match/catch bodies starting on the line
  after `=>`, suppressed inside arm block bodies.
- Line breaks are preserved (compiler/pkg corpus packs statements and
  fields per line deliberately); indentation, intra-line spacing and
  blank-line runs (max one) are normalized. Token text is never altered,
  except redundant semicolons: Blood style omits trailing `;`, so a `;`
  is dropped when the next token is on a later line (or is `}`), and kept
  only where it separates two tokens on the same line.

Style rules were derived from the Blood repo itself (`examples/`, `std/`,
`pkg/`, `compiler/`, `apps/`, `tools/`). Identity on that corpus with
this binary (files byte-identical after formatting):

| area      | identical | of  |
|-----------|-----------|-----|
| examples  | 20        | 20  |
| std       | ~490      | 600 |
| pkg       | ~1110     | 2254 |
| compiler  | ~1100     | 2111 |
| tools     | ~80       | 129 |
| apps      | ~300      | 523 |

(Residual diffs are mostly nested-match continuation indent, packed
numeric tables, generated code with its own style, and a few files in
the repo that are themselves mis-indented. A handful of files with
exotic literals are refused loudly instead of being mangled.)

## Checks

```sh
blood check
blood lint
blood test
```
