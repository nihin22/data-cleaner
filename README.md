# Data Cleaner

**Live:** https://nihin22.github.io/data-cleaner/ (demo with a messy sample file: https://nihin22.github.io/data-cleaner/?demo)

A browser tool for the most common clean-up jobs on customer and finance data exported from different systems. It runs entirely in the browser: the file is never uploaded, so it can be used on confidential data.

## Data Desk: the game version

**Play:** https://nihin22.github.io/data-cleaner/game.html

A pixel-art desk game built on the same cleaning engine. You are the controller on month-end; rows from a messy ERP export land on your desk one at a time. Click each suspicious field (date, amount, customer name) and pick the clean value, then stamp the row **CLEAN** or **REJECT** (duplicates and unreadable values) before 17:00. The CFO sets new rules each day: Danish formats on day 1, duplicates and name variants on day 2, and a US branch that writes dates month first on day 3.

The budget uses the cost logic from my Build-A-Case: a wrongly cleaned field costs DKK 75 of rework, a booked duplicate DKK 1,000. Every correct answer is computed by the tool's own parsing and matching functions, not written by hand, so the game and the tool always agree. Keys: C = clean, R = reject. `game.html?day=3` jumps to a day.

## What it does

1. **Load** a CSV or Excel file (first sheet).
2. **Column types** are guessed (text, number, date) and can be changed.
3. **Cleaning rules:**
   - trim and collapse spaces;
   - turn placeholders such as `N/A`, `-`, `null` and `?` into blanks;
   - optional text case (Title Case keeps A/S, ApS, I/S, GmbH and so on);
   - numbers in Danish and English formats: `1.250,00 kr`, `12,500.50`, `(350,00)`, `8 400`, `100-`;
   - dates to `YYYY-MM-DD`: `03-04-2026`, `15.04.2026`, `3. april 2026`, `April 5, 2026`, `04/22/2026` and Excel serial numbers. Ambiguous dates like `03/04` follow the chosen setting, and impossible dates (`31-02-2026`) are flagged rather than guessed;
   - exact duplicate rows are removed after cleaning.
4. **Spelling variants:** names are normalised (case, accents, æ/ø/å, `&`/`and`, legal suffixes such as A/S, ApS and Ltd) and compared with Jaro-Winkler similarity. Pairs above the threshold are shown as suggestions only. The user decides which are the same, because a wrong automatic merge usually costs more than a manual check.
5. **Review:** changed cells are highlighted with the old value shown. Values that cannot be read as the column's type are flagged in a "Needs attention" list instead of being guessed.
6. **Export:** the cleaned file and a change log (row, column, before, after, rule) as CSV, with a semicolon or comma separator for Danish or English Excel.

## Design choices

- **No AI on the data.** The tool was built with AI (Claude Code), but the cleaning itself is plain, deterministic code. The same input always gives the same output, every change is logged, and no data is sent to a model.
- **Flag, don't guess.** A value that does not fit the column is shown for review, not converted to something plausible.
- **Human in the loop for matching.** Fuzzy matches are suggestions; merges happen only when the user confirms them.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript). It uses PapaParse and SheetJS from cdnjs.
