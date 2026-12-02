# Stage 8 — Testing & Quality Assurance Report

**Date:** 2026-12-02

**Scope:** Version 3 screens only: [My Library](../version-3/index.html), [Manage Books](../version-3/my-book-collection.html), and [Reading Progress](../version-3/reading-journey.html). Version 1 and Version 2 were not modified.

## Summary

The three screens and Add a Book modal render and navigate correctly, and the responsive layout issues found at 320px were corrected. However, the inspected Version 3 bundle is still a static prototype: most requested Interactive MVP workflows are not implemented. The app should **not be considered ready as a functional Interactive MVP**.

Testing was performed manually in the integrated browser. The project has no package manifest or automated test runner. Visual comparison was manual; no pixel-diff tool was used.

## Functional test results

| # | Test | Result | Evidence |
|---|---|---|---|
| 1 | Navigate between My Library, Manage Books, and Reading Progress | **PASS** | Clicked the bottom-navigation links through all three screens; each loaded the expected page. |
| 2 | Open and close Add a Book modal | **PASS** | Add a Book opened the native dialog; both the close icon and Cancel closed it. |
| 3 | Add a new book | **FAIL — not implemented** | Save to My Library is a no-op. After clicking it, the dialog remained open and the collection stayed at 5 books. |
| 4 | Form validation | **FAIL — not implemented** | The modal has no form or required fields. An empty title passes native validity; a page count of 0 is invalid, but Save does not submit or report validation. |
| 5 | Search by title and author | **FAIL — not implemented** | Entering a non-matching query did not change the 5 displayed books. |
| 6 | Filter by reading status | **FAIL — not implemented** | Clicking Finished left All selected and the list unchanged. |
| 7 | Filter by genre | **FAIL — not implemented** | Clicking Romance left Classics selected and the list unchanged. |
| 8 | Open Book Details | **FAIL — not implemented** | Collection rows have no detail action and no details view/dialog exists. |
| 9 | Change reading status | **PARTIAL** | The modal's status radio options can be selected. There is no way to update an existing book or persist that choice. |
| 10 | Update read pages and reading percentage | **FAIL — not implemented** | Reading percentages are static markup; no current-page input or update control exists. |
| 11 | Update statistics | **FAIL — not implemented** | Displayed statistics are fixed values and do not react to book changes. |
| 12 | Remove books | **FAIL — not implemented** | Collection rows have no remove controls. |
| 13 | Save data to localStorage | **FAIL — not implemented** | After the Save attempt, browser localStorage contained no keys; no application storage logic was found. |
| 14 | Persistence after refresh | **FAIL — not implemented** | A temporary modal title edit was lost on refresh; the modal returned to its hard-coded Jane Eyre example and the collection remained at 5 books. |

## Responsive test results

Tested all three screens at **390 × 844** and **320 × 700**.

| Check | 390 × 844 | 320 × 700 |
|---|---|---|
| Horizontal overflow | **PASS** — no document or content overflow | **PASS after fixes** — no document or screen-content overflow |
| Navigation visibility | **PASS** — all three links visible within the viewport | **PASS** — all three links visible within the viewport |
| Content and text | **PASS** — no clipping observed | **PASS after fixes** — collection filters wrap; shelf subtitles and goal text wrap; statistic labels remain visible |
| Book cards | **PASS** — rows fit the 358px design width | **PASS** — rows fit within the 288px content width; long titles/authors may be ellipsized |
| Add a Book modal | **PASS** — matches the 390px Figma frame dimensions | **PASS with scrolling** — modal fits the viewport width and close control is visible; action buttons require scrolling within the modal to reach |

At 390 × 844, the modal measured **390 × 599px**, positioned at **y=245px**; its actions began at **y=765px**, matching the Figma frame layout. At 320 × 700, the modal had no horizontal overflow and its Cancel/Save actions were visible after scrolling the modal content.

## Visual review

Compared browser screenshots at 390 × 844 with the Figma frames for My Library, Manage Books, Reading Progress, and Add a Book modal. The warm palette, DM Serif Display/Nunito typography, book-cover artwork, card styling, spacing, modal, and bottom navigation were visually consistent. No redesign was made.

## Bugs found and fixes applied

The 320px checks exposed clipping that was hidden by overflow rules:

- Manage Books status and genre chips extended beyond their rows.
- Reading Journey goal text was clipped and overlapped the decorative bunny; statistic labels were truncated.
- My Library shelf subtitles were clipped.

Added narrow-screen CSS rules in [styles.css](../version-3/styles.css) to wrap those elements, adjust the affected card heights, and hide the decorative bunny at widths below 360px. Re-ran the viewport checks; the layouts no longer have horizontal overflow or the identified clipping. The 390px design is unchanged.

## Remaining limitations

- Add/save, validation, search, filtering, details, editing, read-page updates, statistics updates, removal, and persistence are not implemented in the inspected app bundle.
- The cover upload area is visual-only; Save to My Library is intentionally not wired to data.
- Long book titles/authors can be ellipsized in the 320px collection cards.
- At 320 × 700, the modal's action buttons are below the initial visible area and require internal scrolling.

**Overall status:** Navigation, modal open/close, Figma-sized visual layout, and tested responsive layouts pass. The broader Interactive MVP functional checklist mostly fails because its workflows are absent from the current Version 3 implementation.
