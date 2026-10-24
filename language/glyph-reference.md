# Technomonography Glyph Reference

This is the keyboard-to-glyph reference for the current script. The keyboard character is the input key used in the font; the value column gives the intended sound or function. Glyph artwork is shown in the FontForge glyph map and the installed Technomonography font.

## Vowels

| Keyboard key | Value | Notes |
|---|---|---|
| `a` | Ah | Vowel |
| `e` | Eh | Vowel |
| `i` | Ee | Vowel |
| `o` | Oh | Vowel |
| `u` | Oo | Vowel |

## Consonants

| Keyboard key | Value | Notes |
|---|---|---|
| `p` | P | Consonant |
| `t` | T | Consonant |
| `k` | K | Consonant |
| `s` | S | Consonant |
| `f` | F | Consonant |
| `b` | B | Consonant |
| `d` | D | Consonant |
| `g` | Hard G | Consonant |
| `z` | Z | Consonant |
| `v` | V | Consonant |
| `l` | L | Consonant |
| `r` | R | Consonant |
| `m` | M | Consonant |
| `n` | N | Consonant |
| `h` | Sh | Consonant |

## Punctuation and special signs

| Keyboard key | Function | Notes |
|---|---|---|
| `[` | Sentence start | Coordinate 5-1 |
| `.` | Pause / period | Coordinate 5-2; not the sentence-ending sign |
| `?` | Explicit word separator | Coordinate 5-3; words are separated with this sign rather than spaces |
| `,` | Comma | Coordinate 5-4 |
| `]` | Sentence end / next line | Coordinate 5-5 |
| `q` | Yes/no question marker | Exact placement in a sentence is still to be documented |
| `\\` | Administrator logogram | Dedicated logogram, not a phonetic letter |

## Script layout

The core script uses a 5×5 coordinate grid. Coordinates are written **column-row**.

| Row | Column 1 | Column 2 | Column 3 | Column 4 | Column 5 |
|---|---|---|---|---|---|
| 1 | Ah (1-1) | Eh (2-1) | Ee (3-1) | Oh (4-1) | Oo (5-1) |
| 2 | P (1-2) | T (2-2) | K (3-2) | S (4-2) | F (5-2) |
| 3 | B (1-3) | D (2-3) | Hard G (3-3) | Z (4-3) | V (5-3) |
| 4 | L (1-4) | R (2-4) | M (3-4) | N (4-4) | Sh (5-4) |
| 5 | Sentence start (1-5) | Pause / period (2-5) | Word separator (3-5) | Comma (4-5) | Sentence end / next line (5-5) |

**Reading direction:** lines alternate direction: the first line is read left-to-right, the second right-to-left, and so on.

**Important:** the coordinate chart above follows the agreed sound/function grid. The keyboard keys are a separate input mapping; do not assume a key's alphabetical order determines its grid position.

## To verify later

- Confirm that every glyph shown in the latest FontForge map matches the key listed here.
- Add the finished base-4 numeral glyphs once their design and keyboard mapping are settled.
- Confirm whether the question marker `q` has a fixed position rule.
