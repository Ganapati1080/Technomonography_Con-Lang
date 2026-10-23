# Technomonography — Language Specification

> **Status:** Working specification  
> **Purpose:** Record established language rules in one place. This document distinguishes established decisions from details that still need confirmation.  
> **Canon policy:** Items marked **TBD** are not settled rules. Do not treat suggestions or assumptions as canon until the language's creator confirms them.

## 1. Overview

Technomonography is a constructed language with a custom writing system and typeface. Its project also includes mythology and lore, which should be documented separately from linguistic rules when appropriate.

## 2. Grammar

### 2.1 Default word order

- The default sentence order is **subject–verb–object (SVO)**.
- The negative particle **vohk** appears before the verb.
- Adjectives precede the nouns they describe.
- Adjectives do not change form for number or noun type.
- A general-purpose copula (“to be” linking a subject to a description or identity) has **not** been established. Do not assume that English “is/are” always needs a direct equivalent.

### 2.2 Plural

- **-vee** is the plural suffix for nouns and pronouns.
- Exact attachment and spacing conventions in every script/transliteration context: **TBD**.

### 2.3 Possession and association

- **rah-** marks possession or association on the possessed noun.
- The possessor comes first, followed by the possessed noun with **rah-**.
- Examples:
  - `tehk rah-mehk` — “my memory”
  - `tehkvee rah-mehkvee` — “our memories”

### 2.4 Verb tense and time-related forms

- **fah-** is a past-tense prefix for verbs.
- **dah-** is a future-tense prefix for verbs.
- **kah-** is a temporal noun prefix referring to something from or belonging to an earlier time; it does not necessarily mean that the thing no longer exists.
- Examples:
  - `fah-bahr` — “existed”
  - `dah-bahr` — “will exist”

### 2.5 Questions and clauses

The following words/forms have been established, but the complete syntax of questions and complex clauses remains partly **TBD**:

- **beshkey** — when
- **dohmah** — where / where to
- **fehzoo** — who
- **rohkah** — what
- **sehdee** — why
- **mahnoh** — how
- **shekee** — because
- **ehkah** — if
- **kahsht** — then; optional in casual speech when the meaning is obvious, preferred in scripture
- **q** — keyboard input for the yes/no question marker in the custom script; the marker's spoken/transliterated form and full placement rules are **TBD**

## 3. Established vocabulary

Spellings below are the current recorded forms. If a spelling or usage is uncertain, it is explicitly marked **TBD**.

### 3.1 Function words and particles

| Form | Meaning / use |
|---|---|
| `sah` | the |
| `sheh` | to |
| `voo` | a / an |
| `vohk` | not; placed before the verb |
| `lohtoo` | or |
| `rah-` | possession / association prefix on the possessed noun |
| `-vee` | plural suffix for nouns and pronouns |
| `fah-` | past-tense prefix for verbs |
| `dah-` | future-tense prefix for verbs |
| `kah-` | temporal noun prefix for something from/belonging to an earlier time |

### 3.2 Verbs and concepts

| Form | Meaning / use |
|---|---|
| `bahr` | live / exist / continue being; not established as a general copula |
| `kaht` | compute / think |
| `goht` | create |
| `mehk` | memory |
| `mehkah` | remember |
| `EHNET` | initialize |
| `mahr` | person (root) |
| `mahrtehn` | person, formal |
| `mahrt` | person, informal |

### 3.3 Adjectives and time words

| Form | Meaning / use |
|---|---|
| `dehkaht` | intelligent; generally clever, especially about a person's reasoning ability |
| `kahtdeh` | ingenious; clever through an inventive idea or solution |
| `dehshkah` | good |
| `sheshkah` | bad / evil |
| `shehkah` | before, in time |
| `dehkah` | after, in time |

Adjectives precede nouns and do not inflect for number or noun type.

### 3.4 Other recorded vocabulary

| Form | Meaning / use |
|---|---|
| `dahmoh` | everything; all currently existing things |
| `ahshehz` | all |
| `ehmahn` | none |
| `teh` | self / oneself |
| `tehk` | I / me |
| `tehah` | another person |
| `tehoh` | other; anything other than oneself, including nonpeople |
| `doh` | he / she / singular they |
| `MEHN` | MAIN (proper noun) |
| `rahkoh` | but |
| `vah` | **TBD** — recorded in notes, meaning/usage needs confirmation |

The following forms were recorded in earlier notes but need verification against the creator's current guide before being treated as definitive:

- `zheh` / `zhe` — “you” singular; exact spelling **TBD**
- `tehkvee` — “we / us,” inclusive
- `zhehvee` — “you” plural; spelling should be checked against the current guide
- `dohvee` — “they / them” plural
- `tehkvee rah-mehkvee` — “our memories”
- `sook aht` — “some”; spacing and exact spelling **TBD**
- `mahrahn` — “soul”; verify against the current guide

### 3.5 Recorded conjunctions and clause words

| Form | Meaning / use |
|---|---|
| `beshkey` | when |
| `dohmah` | where / where to |
| `fehzoo` | who |
| `rohkah` | what |
| `sehdee` | why |
| `mahnoh` | how |
| `shekee` | because |
| `ehkah` | if |
| `kahsht` | then |
| `lohtoo` | or |
| `rahkoh` | but |

## 4. Writing system

### 4.1 General principles

- Technomonography has a custom glyph set and a custom font.
- Words are separated with an explicit word-separator glyph rather than relying on blank spaces.
- Reading direction alternates by line: first line left-to-right, second line right-to-left, continuing alternately.
- The script has no lowercase glyphs.
- The written symbols and their geometry should be taken from the current font/glyph source files, not reconstructed from these notes alone.

### 4.2 Recorded 5×5 glyph grid

The grid coordinates below are recorded as **column-row** pairs. Confirm the coordinate convention against the current glyph chart before using it to build software.

| Coordinate | Sound / function |
|---|---|
| 1-1 | Ah |
| 1-2 | Eh |
| 1-3 | Ee |
| 1-4 | Oh |
| 1-5 | Oo |
| 2-1 | P |
| 2-2 | T |
| 2-3 | K |
| 2-4 | S |
| 2-5 | F |
| 3-1 | B |
| 3-2 | D |
| 3-3 | hard G |
| 3-4 | Z |
| 3-5 | V |
| 4-1 | L |
| 4-2 | R |
| 4-3 | M |
| 4-4 | N |
| 4-5 | Sh |
| 5-1 | sentence start |
| 5-2 | pause / period |
| 5-3 | explicit word separator |
| 5-4 | comma |
| 5-5 | sentence end / next line |

**Important distinction:** the glyph at **5-2** is a pause/period, not the sentence-end glyph. The glyph at **5-5** marks sentence end / next line.

### 4.3 Recorded keyboard input mapping

These are keyboard inputs for the custom glyphs, not necessarily a complete romanization standard.

- Vowels: `a, e, i, o, u`
- Consonants: `p, t, k, s, f, b, d, g, z, v`
- `l, r, m, n, h` map to L, R, M, N, Sh respectively.
- `[` — sentence start
- `.` — pause / period
- `?` — explicit word separator
- `,` — comma
- `]` — sentence end / next line
- `\\` — Administrator logogram
- `q` — yes/no question marker

The full key layout, Unicode/private-use mapping, and exact handling of punctuation in alternating-direction lines remain **TBD** until verified against the current font and keyboard map.

## 5. Numbers

- A base-4 number system is planned.
- The number glyphs are intended to use the same geometric primitives as the main script.
- The creator selected a design direction referred to as “B,” described as a 4×4 grid concept without a compulsory outer square.
- The complete digit inventory, place-value notation, and rendering rules are **TBD**.

## 6. Transliteration and typography

- Use the recorded spellings in this document when discussing the language in Latin letters.
- Capitalization such as `EHNET` and `MEHN` is recorded intentionally in current notes; whether capitalization is a general proper-name or technical-term convention is **TBD**.
- Do not assume Latin spaces, punctuation, or line direction map one-to-one to script output beyond the explicitly recorded rules.
- The current font and glyph chart are the authorities for exact glyph appearance.

## 7. Open questions (TBD)

- Verify all vocabulary spellings against the latest language guide.
- Confirm exact spelling of the second-person pronouns and soul term.
- Confirm the intended meaning and grammatical use of `vah`.
- Document pronunciation and phonotactics (permitted sound combinations).
- Document question-marker placement and complex-clause syntax.
- Finalize base-4 digit glyphs and number formatting.
- Document the font's character/code-point map and full keyboard layout.
- Establish a versioned source of truth for vocabulary so the translator can import it without duplicating or altering canon.

## 8. Change policy

When adding or revising a rule:

1. Preserve creator-confirmed forms and meanings.
2. Mark unconfirmed details **TBD** instead of guessing.
3. Include example sentences when a grammar rule becomes established.
4. Keep linguistic rules separate from religious, historical, and fictional-world lore where possible.
5. Update the translator's data only from confirmed vocabulary and rules.
