# Base Converter — iOS Shortcut

A native, offline iPhone Shortcut companion to this repo's [Base Conversion
Calculator](../index.html). Converts a number between any two bases from 2
to 36 (binary, octal, decimal, hex, or custom), using only built-in
Shortcuts actions — no internet, no scripting extension needed.

Why a build guide instead of a ready-made `.shortcut` file: Shortcuts files
are an undocumented binary plist format, and a hand-written one can fail to
import correctly with no way to debug it remotely. Building it directly in
the Shortcuts app on your phone (which is also "editing it locally") takes
about 5 minutes and is guaranteed to work.

## How to build it

Open the **Shortcuts** app → **+** (new shortcut) → rename it "Base
Converter" (tap the name at the top). Then add the actions below **in
order**. Use the search bar at the bottom to find each action by name.
When an action's field needs a variable, tap the field and pick it from the
variable list (the little pill icons) instead of typing it.

| # | Action | Configuration |
|---|--------|----------------|
| 1 | **Text** | `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ` → tap **Set Variable** on the result, name it `Alphabet` |
| 2 | **Split Text** | Split `Alphabet` **by Every Character** → Set Variable `AlphabetList` |
| 3 | **Ask for Input** | Input Type: **Text**, Prompt: "Number to convert" → Set Variable `InputRaw` |
| 4 | **Change Case** | Input `InputRaw`, Case: **UPPERCASE** → Set Variable `Input` |
| 5 | **Ask for Input** | Input Type: **Number**, Prompt: "From base (2–36)", Default: `10` → Set Variable `FromBase` |
| 6 | **Ask for Input** | Input Type: **Number**, Prompt: "To base (2–36)", Default: `16` → Set Variable `ToBase` |
| 7 | **Split Text** | Split `Input` **by Every Character** → Set Variable `Chars` |
| 8 | **Set Variable** | Value `0` → Variable `Decimal` |
| 9 | **Repeat with Each** | Items: `Chars`, item name `Char` — see steps 9a–9c inside the loop |
| 9a | **Set Variable** | Value `-1` → Variable `DigitValue` (first action inside the repeat) |
| 9b | **Repeat with Each** | Items: `AlphabetList`, item name `AlphaChar` (nested inside 9) |
| 9b-i | **If** | `AlphaChar` **is** `Repeat Item` (from step 9, i.e. `Char`) |
| 9b-ii | **Calculate** | `Repeat Index` (of the *inner* repeat, step 9b) **−** `1` → Set Variable `DigitValue` |
| 9b-iii | **End If** | |
| 9c | (end of inner repeat 9b) **Calculate** | `Decimal` **×** `FromBase` **+** `DigitValue` → Set Variable `Decimal` (overwrite) |
| 10 | **End Repeat** (closes step 9) | |
| 11 | **If** | `Decimal` **is** `0` |
| 11a | **Text** | `0` → Set Variable `Final` |
| 11b | **Otherwise** | |
| 11c | **Set Variable** | `Decimal` → Variable `Remaining` |
| 11d | **List** | (empty list) → Set Variable `ResultChars` |
| 11e | **Repeat** | 64 times — see 11e-i inside |
| 11e-i | **If** | `Remaining` **is greater than** `0` |
| 11e-ii | **Calculate** | `Remaining` **mod** `ToBase` → Set Variable `DigitVal2` |
| 11e-iii | **Calculate** | `DigitVal2` **+** `1` → Set Variable `AlphaIndex` |
| 11e-iv | **Get Item from List** | List `AlphabetList`, Index `AlphaIndex` → Set Variable `DigitChar` |
| 11e-v | **Add to Variable** | `DigitChar` → Variable `ResultChars` |
| 11e-vi | **Calculate** | `Remaining` **÷** `ToBase` → then pipe into **Round Number** (Rounding: **Floor**) → Set Variable `Remaining` |
| 11e-vii | **End If** | |
| 11f | **End Repeat** (closes 11e) | |
| 11g | **Count** | `ResultChars` (Count: Items) → Set Variable `Len` |
| 11h | **List** | (empty list) → Set Variable `FinalChars` |
| 11i | **Repeat** | `Len` times |
| 11i-i | **Calculate** | `Len` **−** `Repeat Index` **+** `1` → Set Variable `RevIndex` |
| 11i-ii | **Get Item from List** | List `ResultChars`, Index `RevIndex` → Set Variable `RevChar` |
| 11i-iii | **Add to Variable** | `RevChar` → Variable `FinalChars` |
| 11j | **End Repeat** (closes 11i) | |
| 11k | **Combine Text** | List `FinalChars`, Custom separator: *(empty)* → Set Variable `Final` |
| 12 | **End If** (closes 11) | |
| 13 | **Copy to Clipboard** | `Final` |
| 14 | **Show Notification** | Title: "Result", Body: `Final` |

## Notes

- Bases 2–36 are supported, same range as the web calculator's custom-base
  field.
- Digits use `A–Z` for values 10–35, matching the web app's uppercase
  output.
- The 64-iteration cap in step 11e comfortably covers any number that fits
  in a standard 64-bit integer, in any base ≥ 2.
- Invalid characters for the chosen `FromBase` (e.g. typing `G` for base
  16) will leave `DigitValue` at `-1` for that character and throw the
  running total off — same "silent garbage in, garbage out" tradeoff as
  skipping input validation in the web version's `parseInput`. Add a
  `DigitValue < 0` check inside the outer repeat (9) if you want it to fail
  loudly instead.
- After adding the actions, run it once from the editor to test with a
  known value (e.g. `255` from base `10` to base `16` should give `FF`).
