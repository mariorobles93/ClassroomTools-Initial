# ClassroomTools-Initial — Code Review: Potential Issues & Bugs

Reviewed: 2026-12-11 · Branch: `development-branch` (includes the uncommitted `Sandbox/Sandbox.html` changes and the untracked `Number Theory Practice.html`).

Every tool is a self-contained HTML page with inline CSS and JS. Severity levels:

- **High**: a core feature is broken or gives wrong results.
- **Medium**: wrong behavior in a common or plausible case.
- **Low**: an edge case, cosmetic problem, dead code or maintainability issue.

---

## Summary of the most important findings

| # | File | Issue | Severity |
|---|------|-------|----------|
| 1 | `Timer.html` | Starting the timer throws a `TypeError`, and pausing shows `NaN:NaN` and breaks the timer | High |
| 2 | `Number Theory Practice.html` | The `exponent_expr` answer type is never handled: **Exponent Rules** (all levels) and **Powers of 10** (levels 2–5) can't be answered | High |
| 3 | `Number Theory Practice.html` | Radical answers like `6*sqrt(2)` or `6sqrt(2)` are always rejected, even though the hint says to use that format | High |
| 4 | `BarcodeValidation.html` | No persistence: the whole code list is lost on refresh or tab close | High |
| 5 | `Base Converter - Positional Expansion…` / `Two's Complement` | `parseInt`/`Number` lose precision past 2^53, so large inputs give silently wrong results | Medium |
| 6 | `Base Converter - Two's Complement.html` | Negative decimal → bin/oct/hex is wrong below −256 and the steps table comes out empty | Medium |
| 7 | `RuleMeasuringGame.html` | Canvas `fillStyle = 'var(--danger)'` is invalid, so the target arrow draws in the wrong color | Medium |
| 8 | `RandomGroupGenerator.html` | The summary line is appended on every click and never cleared | Medium |
| 9 | `Sandbox/Sandbox.html` | After **Load Example**, the **Return Names** button stays disabled | Medium |
| 10 | `IsItReallyThisSimpleToFixQuestionMark/AlarmDashboard.html` | Overnight schedules don't work, and a disarm on a closed day never re-arms | Medium |

---

## 1. `Timer.html` (resizable countdown timer)

**What it does:** A countdown timer with presets (3–60 min), ±1 minute buttons, keyboard shortcuts and synthesized Web Audio alert sounds. You can resize it by dragging its corner.

| Severity | Issue | Location |
|---|---|---|
| **High** | `timerInterval.endTime = endTime;` runs under `"use strict"`. In browsers `setInterval` returns a **number**, and setting a property on a primitive in strict mode throws `TypeError: Cannot create property 'endTime' on number`. Because the interval was already created, the countdown still runs, but `startTimer()` aborts with an uncaught error. In `pauseTimer()`, `timerInterval.endTime` is `undefined`, so `remainingSeconds` becomes `NaN` and the display shows `NaN:NaN`. After that, Start never works again: `NaN <= 0` is false, so the timer is never reset. **Fix:** keep `endTime` in a module-level variable. | L1080–1114, L1130–1139 |
| Medium | `pauseTimer()` sets the status to "Paused", then immediately calls `updateDisplay()`, which overwrites it with "Ready". "Paused" never shows. | L1150–1153, L1010–1019 |
| Low | Restarting after "Time's up!" with Start doesn't remove the `finished` class, so the border keeps flashing while the new countdown runs. | `startTimer()` |
| Low | `adjustTimer()` when paused rounds `remainingSeconds/60`, so 9:30 + 1 becomes 11:00 and the partial minute is lost. It also overwrites `totalSeconds`. | L1268–1283 |
| Low | Shortcut `1` sets **10** minutes, which isn't intuitive. Pressing Space while a button has focus can both click the button and run the shortcut, depending on the browser. | L1488–1513 |
| Low | The "Sound: X" status message is overwritten within 100 ms while the timer runs. | L1383 |

---

## 2. `Number Theory Practice.html` (untracked, new)

**What it does:** A practice lab for 13 topics (multiples, divisors, factors, primes, prime factorization, LCM, GCF, remainders, exponent rules, powers of 10, and adding, multiplying and simplifying radicals). It has 5 difficulty levels and generates sets of 5 problems. It includes an answer parser, session stats (accuracy, average time, highest level), a symbol keypad and a dark mode.

| Severity | Issue | Location |
|---|---|---|
| **High** | Ten generators return `type: "exponent_expr"`, but `evaluateAnswer()` has no case for it. They fall through to `default`, which returns "Unsupported problem type." As a result, **Rules of Operations with Exponents** can't be solved at any level, and **Powers of 10** can only be solved at level 1. | L1294–1436 vs. L1619–1822 |
| **High** | `parseRadicalExpression` strips `*` and then matches `\bsqrt`. In `6sqrt(2)` there's no word boundary between `6` and `s`, so any coefficient followed by `sqrt` fails: `6*sqrt(2)`, `6 sqrt(2)` and `-4*sqrt(3)` are all rejected. The topic hints tell students to use exactly this format. **Fix:** drop the `\b`. | L1836 |
| Medium | The "Multiplication and Division of Radicals" hint shows `√5/2` as a valid answer, but the parser can't accept fractions and no problem produces one. | L905, L1825 |
| Low | Radicals add/sub, level 4: `while (k2 === k1) k2 = randInt(2, 5);` can produce 5 even though level 4 is meant to cap at 4. | L1485 |
| Low | Unused variables `a, b, prod, m, n` in the Powers of 10 level-5 generator (dead code). | L1423–1427 |
| Low | "Divisors" and "Factors" are identical topics with the same generator. | L1073–1109 |
| Low | Submitting the same wrong answer again counts as another wrong attempt, which lowers accuracy. Space-separated factors (`2 2 3`) are rejected with a misleading message. | |

---

## 3. `BarcodeValidation.html` (barcode validator)

**What it does:** Checks a scanned or typed barcode against a code list and shows VALID, ALREADY USED or INVALID. A valid code can be marked "used" explicitly. A Details tab adds and edits codes and imports/exports CSV. A Sample tab uses dummy data.

| Severity | Issue | Location |
|---|---|---|
| **High** | `codes` lives only in memory (no `localStorage`). Refreshing or closing the tab during an event loses every "used" status, and a used code would validate again. | L909, L2397 |
| Medium | There's no way to delete a code. Changing the barcode while editing creates a **new** record, and the old one stays. | `editCode()` / form submit |
| Low | The CSV export writes barcodes as plain text. If it's opened in Excel and re-saved, leading zeros are stripped (`000123` → `123`), and they then won't match. | `exportCsv()` |
| Low | `escapeAttribute()` only escapes for a JS string and doesn't HTML-escape. It's safe today only because barcodes are digits-only. This is fragile if that rule changes. | L2378 |
| Low | The empty-barcode branch can never run because the input has `required`. The "initial dataset" comment describes an empty array. Sample-mode changes can't be reset. | L1075, L2390 |

---

## 4. `Numbering Systems/Base Converter - Positional Expansion & Succesive Division.html`

**What it does:** Converts between bases 2, 8, 10 and 16 and shows step-by-step working: positional expansion to decimal, then successive division. It also has a 0–15 reference table, a copy button and a dark mode. It's built with Tailwind and FontAwesome from CDNs.

| Severity | Issue | Location |
|---|---|---|
| Medium | It uses `parseInt` and `Math.pow`, which are only exact up to 2^53. Converting a 60-bit binary value gives `1152921504606847000` instead of `…846975`, with no warning. The `try/catch` around `parseInt` never fires. **Fix:** use `BigInt`, as the other two converters do. | L396, L520–522 |
| Medium | It depends on `cdn.tailwindcss.com`, Google Fonts and cdnjs. **Offline or behind a school filter, the page loads unstyled and without icons.** The Tailwind Play CDN is also not meant for production. | L8, L23, L25 |
| Low | Converting from a non-decimal base to the same base (e.g. 16 → 16) runs a needless two-step conversion. The badge text format differs between the error state and the success state. | |
| Low | "Succesive" is misspelled in the filename. | |

## 5. `Numbering Systems/Base Converter - Two's Complement.html`

**What it does:** The same converter plus 8-bit two's complement as a source and target format, with step-by-step bit inversion and +1.

| Severity | Issue | Location |
|---|---|---|
| Medium | Negative decimal → bin/oct/hex uses `(dec + 256) % 256`. That's only correct for −256…−1. For example, −1000 gives `-E8`, which is wrong. Even inside that range, values from −256 to −129 produce bit patterns that aren't valid 8-bit two's complement. The steps table is **empty** for those cases because `tempVal` stays negative. Nothing explains to the user that the result was wrapped to 8 bits. | L515, L700 |
| Medium | Same `parseInt` precision and CDN dependency problems as file 4. | |
| Low | With target = 8-bit TC, clicking a non-decimal source silently forces base 10 and **doesn't reconvert**, so the old result stays on screen. The `isNaN(parseInt(...))` check lets `"1A"` through, which then fails the decimal check. | L279–283, L300 |

## 6. `Numbering Systems/Base Converter - Succesive Division.html`

**What it does:** Converts between bases 2, 8, 10 and 16 using `BigInt`, and shows a repeated-division table that you read from bottom to top.

No functional bugs found. It handles large numbers correctly. Minor issues:
- The procedure always says "divide the decimal value by N", even when the target is base 10, where that division is trivial.
- A very long input renders a very long table.
- "Succesive" is misspelled in the filename.

## 7. `Numbering Systems/Number Base Converter.html`

**What it does:** Converts one number from any base 2–36 to any number of output bases you add or remove. It uses `BigInt` and supports negative numbers.

No functional bugs found. One cosmetic issue: the option label reads "Base 36 (Base 36)".

---

## 8. `RuleMeasuringGame.html` (ruler reading quiz)

**What it does:** Draws a 12 cm (mm ticks) or 6 in (1/16″ ticks) ruler with a random target marker. The student types the measurement. The quiz tracks attempts, correct answers and average time.

| Severity | Issue | Location |
|---|---|---|
| Medium | `ctx.fillStyle = 'var(--danger)'` and `strokeStyle = 'var(--danger)'` are ignored because canvas doesn't resolve CSS variables. The arrow head draws in the earlier translucent fill (`rgba(220,38,38,0.2)`), and the pointer line draws in `#333`. **Fix:** use `'#dc2626'`. | L382, L388 |
| Medium | `parseUsInput` is too lenient and accepts wrong answers. `"1 2"` is read as 1 inch, `"3/16/2"` as 0, `"1.5"` as 1, and `"-1/2"` as 1/2. | L445–478 |
| Low | The canvas is a fixed 840 px wide but sits inside a ~836 px content box, so it overflows slightly, and badly on mobile. | L176 |
| Low | The `else` branch of the Enter handler is dead because the input is disabled at that point. `keypress` is deprecated. The feedback inserts user input with `innerHTML` (self-XSS only). | L237–245, L432 |

---

## 9. `RandomGroupGenerator.html`

**What it does:** You paste a list of names. Digits are stripped, the list is shuffled with Fisher–Yates, and it's split into groups of N.

| Severity | Issue | Location |
|---|---|---|
| Medium | `summary.appendChild(summaryText)` adds another "X items randomized…" line on every click, and they're never cleared. Validation errors also leave the old summary in place. | L459 |
| Low | **All** digits are removed from every name, by design, but this breaks names like "Room 101" or "Student 2". The last group can be a lone member (e.g. 10 items, size 3 → 3/3/3/1). | L184 |
| Low | `.group { width: 25% }` plus the 16 px gap means only 3 groups fit per row instead of 4. | L96 |

## 10. `RandomNumberSelector.html`

**What it does:** Draws random integers in [min, max], with an optional "exclude already drawn" mode. It shows draw history and stats: mean, median, mode, a frequency chart, and how many numbers remain.

| Severity | Issue | Location |
|---|---|---|
| Medium | `getAvailableNumbers()` builds an array of the **entire** range. A range like 1 – 1,000,000,000 freezes or crashes the tab. It also calls `includes()` inside the loop, which is O(range × draws). | L501–516 |
| Medium | `validateRange()` treats `selectedNumbers.length >= rangeSize` as "all drawn". That count includes duplicates drawn before Exclude was turned on and numbers outside a changed range, so it can block draws while numbers remain. (`updateRemaining()` counts this correctly.) | L487–495 |
| Low | An empty min or max field becomes `Number("") = 0`, which is accepted silently. A document-level Enter handler draws a number from any focused element, including checkboxes. | L455, L831 |

## 11. `BoardLayout.html` (sheet shape layout planner)

**What it does:** You define a parent sheet and rectangular pieces with quantities and spacing. A guillotine bin-packing heuristic (with 90° rotation) places them, draws the layout on a canvas, and lists the pieces that don't fit.

| Severity | Issue | Location |
|---|---|---|
| Medium | `draw()` uses `maxW = Math.max(1, s.w)` and a minimum canvas of 300×180 px. Sheets smaller than 1 unit, or very narrow or tall sheets (e.g. 1×100), are drawn with a border that doesn't match the sheet's real proportions, so the pieces look misplaced. | L428–432 |
| Low | Changing a piece's amount in the list doesn't clear the current layout, so stale results stay on screen. Re-rendering also drops focus from the amount box. | L218–222 |
| Low | Switching units repeatedly drifts the sheet and gap values, because they're rounded to 4 decimals while the pieces aren't (e.g. 1 in → 0.0833 ft → 0.9996 in). | L258–262 |
| Low | Dead or misleading code. The `reqW`/`reqH` "gap" comment does nothing. The comment in `addPiece()` describes a conversion that happens elsewhere. The stat "32" is hard-coded in the HTML. The results table doesn't show which pieces were rotated. | L290–292, L243–245 |

## 12. `CodeDifferenceVisualizer.html`

**What it does:** Shows two code versions side by side as a diff (LCS-based) with added, removed and changed highlighting, synced scrolling, auto-compare on typing, Tab-to-spaces and Ctrl+Enter.

| Severity | Issue | Location |
|---|---|---|
| Medium | "Changed" pairing only merges one removed line that sits next to one added line. A 3-line replacement shows as removed, removed, changed, added, added, which is confusing for students. | L625–640 |
| Medium | The LCS table is O(n × m) in memory. Two 5,000-line files allocate 25 M cells and can freeze the tab. | L526 |
| Low | After you clear both text areas by hand, the old diff stays, because auto-compare skips empty input. Tab insertion doesn't fire `input`, so auto-compare doesn't run, and it also breaks native undo. Only `\r\n` is normalized, not a lone `\r`. | L958, L919–939, L491 |

## 13. `IsItReallyThisSimpleToFixQuestionMark/AlarmDashboard.html`

**What it does:** A browser-only demo of a door access and alarm system. It has an operating schedule and days, demo user logins, 4 doors (authentication during hours, an access code after hours), auto-arming 15 minutes after closing, and an activity log saved in `localStorage`.

| Severity | Issue | Location |
|---|---|---|
| Medium | Overnight schedules (closing earlier than opening, e.g. 22:00–06:00) are never "open". Opening must be earlier than closing, and that isn't validated. A cleared time field produces `NaN`. | L764–766, `saveSchedule()` |
| Medium | On a closed day, `checkAutomaticArming()` returns early. An after-hours disarm on a weekend leaves the alarm **disarmed indefinitely**. Before opening on an open day (e.g. 06:30), an after-hours disarm also stays off until closing + 15 min. | L1207–1216, L1232 |
| Medium | Alarm, door and login state aren't saved (only the schedule and logs are), so a reload resets everything to "armed / all closed". | `saveState()` |
| Low | `closingTimeReached` and `alarmDisarmedUntil` are set but never read (dead state). Before opening, the countdown box says "Automatic arming pending…" with a many-hours countdown to tonight. | L594–596, L1427–1466 |
| Info | Credentials and the access code are hard-coded and shown in the page. This is acceptable only as a classroom demo, and the comments already say so. | L546–555, L474–478 |

## 14. `Sandbox/Sandbox.html` (class code → name resolver; uncommitted changes)

**What it does:** You paste a curriculum and a list of class codes. It extracts `CODE 1234 Name` entries and `CODE 1234` tokens, lets you add or remove them by hand, and returns the course name for each code. A copy button is included.

| Severity | Issue | Location |
|---|---|---|
| Medium | The **Load Example** handler calls `renderEntries()` and `renderCodes()` but not `syncReturn()`, so **Return Names** stays disabled after loading the example. | L401–407 |
| Medium | `nameLooksReal()` counts only **lowercase** letters for single-word names. "Calculus" counts 7 and "BIOLOGY" counts 0, so real one-word course names are dropped. | L179–180 |
| Low | `CODE_RE` is case-insensitive, so `Fall 2026`, `June 2024` and `Room 101` are picked up as codes. You have to remove them by hand. | L157 |
| Low | `CUR_RE` requires an uppercase subject, so a lowercase curriculum (`math 2413 …`) isn't recognized even though the codes list accepts it. | L156 |
| Low | `known` is computed but never used. The result list doesn't refresh when the inputs change after Return. The example text "andd Techincal" contains typos. | L185, L304 |

## 15. `MultilineToSingleLine.html`

**What it does:** When you paste multi-line text, it collapses it to a single line, copies that to the clipboard, and shows it.

| Severity | Issue | Location |
|---|---|---|
| Low | The result is inserted with `innerHTML`, so pasted HTML is rendered or executed (self-XSS). Use `textContent`. | L59 |
| Low | The `clipboard.writeText` promise isn't awaited or checked. On `file://` or without permission, it fails silently but still says "Copied". Typing (not pasting) does nothing. A comment says "Insert the converted text", but the code clears the box. | L52, L57–58 |

## 16. `RandomCodeGenerator.html`

**What it does:** Shows a random 6-digit "verification code" that expires after 15 minutes, with a countdown.

| Severity | Issue | Location |
|---|---|---|
| Low | `Math.random()` isn't cryptographically secure. That's fine for a classroom, but use `crypto.getRandomValues` if the code ever gates real access. | L78 |

## 17. `README.md`

A two-line description of the repo. It doesn't list or describe the tools yet.

---

## Cross-cutting observations

1. **No persistence** in most tools. A refresh loses state (Barcode Validator, Alarm Dashboard, Number Theory stats, Board Layout).
2. **External CDN dependencies** in the two "RadixMaster" converters. Every other tool works fully offline.
3. **Number precision:** two converters use `Number`/`parseInt`, while the other two already use `BigInt`. Standardize on `BigInt`.
4. **`innerHTML` with user text** in a few places (MultilineToSingleLine, RuleMeasuringGame feedback). Prefer `textContent`.
5. There are **no automated tests**. Pure functions such as `parseUsInput`, `parseRadicalExpression`, `evaluateAnswer`, `diffLines`, `packPieces` and `parseCsv` would be easy to unit-test and would have caught bugs #2 and #3.
