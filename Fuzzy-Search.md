## Overview

dnGrep's **Fuzzy Search** mode finds matches even when the search pattern contains
typos, transpositions, or minor spelling differences. This page explains how it works,
what changed from the previous implementation (GoogleMatch), and how it behaves across
different languages.

---

## The Threshold Slider

The **Threshold** slider in the Options dialog is the single control for fuzzy matching. 
A higher value is stricter; a lower value allows more differences.

- **1.0** — exact matches only  
- **0.8** — one typo per word (recommended starting point)  
- **0.6** and below — progressively looser matching  

Exact matches always succeed at any threshold.

The **Case-sensitive** and **Whole-word** options work the same way as in other search
modes.

---

## How Fuzzy Search Works

### The unit of matching is the word, not the character

Fuzzy Search splits the pattern on whitespace and compares each word independently.

> **Example:** `brown fox` becomes the tokens `["brown", "fox"]`.
> Each token must match a real, consecutive word in the text.

This eliminates the *false-positive cliff* that existed in the previous implementation,
where a small threshold change went from "only exact matches" to "enormous numbers of
unrelated matches".

| Text | Previous (GoogleMatch) `0.7` | Fuzzy Search `0.8` |
|---|---|---|
| `the quick brown fox` | ✅ match | ✅ match |
| `the brwon fox` | ❌ likely miss (character-window) | ✅ match (`brwon` → 1 transposition) |
| `rownfox jumps` | ✅ false positive (chars overlap) | ❌ no match |
| `fox brown` | ✅ false positive (same characters) | ❌ no match (wrong order) |
| `the workaround` | ✅ false positive at loose threshold | ❌ no match |

---

### The threshold has a concrete, predictable meaning

Allowed edits per token are calculated as:

floor((1 − threshold) × tokenLength)

| Threshold | 5-char token (e.g. `brown`) | 7-char token (e.g. `receive`) |
|---|---|---|
| 1.0 | 0 edits — exact only | 0 edits — exact only |
| 0.8 | 1 edit — `brwon` ✅ | 1 edit — `recieve` ✅ |
| 0.6 | 2 edits | 2 edits |
| 0.5 | 2 edits | 3 edits |

The slider position directly corresponds to how many typos are tolerated per word.

---

### Transpositions count as a single edit

Fuzzy Search uses **Optimal String Alignment (OSA) distance**, which counts adjacent
character swaps as one edit. Common typing errors that now cost **1 edit** instead of 2:

| Typed | Intended |
|---|---|
| `teh` | `the` |
| `brwon` | `brown` |
| `recieve` | `receive` |
| `thier` | `their` |

---

### Multi-word patterns work sensibly

Searching for `brown fox` finds lines containing two consecutive words that each
independently resemble `brown` and `fox`. The threshold applies **per word**, not
across the whole phrase. The result count changes gradually as you move the slider —
there is no cliff-edge jump from "nothing" to "everything".

---

### No pattern length limit

The previous implementation used bitmask arithmetic that silently produced incorrect
results for patterns longer than 31 characters. Fuzzy Search has no such limit — a
pattern of any length works correctly.

---

### Patterns with no word characters fall back to literal search

Patterns like `@`, `://`, or `==` contain no word tokens. Fuzzy Search detects this
and performs a plain literal (`IndexOf`) search automatically.

---

## What Fuzzy Search Does Not Do

- **No proximity preference.** The previous implementation scored matches that appeared
  closer to a target location higher. Fuzzy Search finds the first match scanning
  left-to-right. In practice this made little difference for file search.

- **No partial-word (prefix) matching within a single token.** `program` will not
  fuzzy-match the word `programmer` — the OSA distance between them is 3, which
  exceeds any reasonable edit budget. If you want prefix matching, use a regular
  expression (`program.*`) instead.

---

## Language Support

### European languages — ✅ Works well

`.NET`'s `\w+` tokeniser matches all Unicode letters and digits, so accented characters
(`é`, `ü`, `ö`, `ß`, `ñ`, `ø`, `ą`, etc.) are treated as word characters. French
`l'été`, German `Straße`, and Polish `źródło` all tokenise correctly — the apostrophe
or space acts as a word boundary.

Case folding uses `ToLowerInvariant()`, which handles European scripts correctly and
avoids the Turkish-İ problem.

A single accented character such as `é` (U+00E9) counts as one character, so `été` vs
`ete` costs 2 edits (two substitutions) — the correct and expected behaviour.

---

### Arabic and Hebrew — ✅ Works well (with one caveat)

Arabic and Hebrew letters are `\w` characters in .NET. Words separated by spaces
tokenise correctly:

> `مرحبا بالعالم` → `["مرحبا", "بالعالم"]`

**Diacritics caveat:** Arabic *harakat* (U+064B–U+065F) and Hebrew *niqqud*
(U+05B0–U+05C7) are separate Unicode code points. `مَرْحَبًا` (with diacritics) vs
`مرحبا` (without) costs 4 edits — one per diacritic. A search in the plain consonant
form will not fuzzy-match fully diacritised text unless the threshold is set quite low.
This behaviour is the same as the previous implementation; neither engine stripped
diacritics.

---

### Korean — ✅ Works well

Korean uses spaces between words (*eojeol* spacing), so text tokenises correctly:

> `안녕하세요 세계` → `["안녕하세요", "세계"]`

Exact and near-exact Korean searches work correctly.

---

### Chinese, Japanese, and Thai — ❌ Not supported

This is the most significant language limitation.

**Chinese:** The sentence `今天天气很好` has no spaces between characters, so it
tokenises as a single token. The pattern `天气` is also a single token. The OSA
distance between them is 4 — far above any reasonable edit budget. Chinese fuzzy search
does not work unless the text has been pre-segmented with spaces.

**Japanese:** Hiragana, katakana, and kanji runs are all `\w` characters, but Japanese
also has no word-boundary spaces. `きょうはいいてんきです` is one token. Searching
for `いいてんき` fails for the same reason as Chinese.

**Thai:** Thai script has no spaces between words. `สวัสดีชาวโลก` is one token —
same failure mode as Chinese and Japanese.

> **Note:** This is not a regression. The previous implementation had the same
> structural problem; it just expressed the failure differently.

---

### Language support summary

| Script family | Tokenises correctly | Case folding | Fuzzy edits meaningful | Overall |
|---|---|---|---|---|
| European (Latin, Cyrillic, Greek) | ✅ | ✅ `ToLowerInvariant` | ✅ per-word | ✅ Works well |
| Arabic / Hebrew | ✅ (space-delimited) | ✅ | ✅ (diacritics caveat) | ✅ Works well |
| Korean | ✅ (space-delimited) | n/a | ✅ | ✅ Works well |
| Chinese | ❌ no word boundaries | n/a | ❌ whole sentence = 1 token | ❌ Not supported |
| Japanese | ❌ no word boundaries | n/a | ❌ whole run = 1 token | ❌ Not supported |
| Thai | ❌ no word boundaries | n/a | ❌ whole run = 1 token | ❌ Not supported |
