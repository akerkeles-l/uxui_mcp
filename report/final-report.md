# Little Book Nook — Final Project Report

**Project type:** UI/UX Design-to-Code assignment

**Implementation:** Standalone HTML, CSS, and SVG

**Figma file:** [Little Book Nook — Untitled](https://www.figma.com/design/faC0aHlLBqk9zHaWRAnVTa/Untitled?node-id=0-1)

## 1. Introduction

This report documents the actual Little Book Nook source in this workspace, its three implementation iterations, the connected Figma design, available evidence, and QA status. It distinguishes implemented behavior from intended features so that the project is not presented as more complete than the code supports.

## 2. Project Overview — Little Book Nook

Little Book Nook is a cozy, mobile-first reading-library interface. The source is organized into separate `version-1/`, `version-2/`, and `version-3/` folders. Each iteration uses HTML, CSS, and SVG assets; there is no framework, package manifest, build step, or dependency installation.

Version 1 and Version 2 contain a My Library screen. Version 3 contains My Library, My Book Collection, and Reading Journey screens, plus an Add a Book modal. The Version 3 book data and dashboard values are static.

## 3. Original Figma Design

The connected design file has top-level pages named `00 — Cover & Overview`, `01 — My Library`, `02 — Manage Books`, `03 — Reading Progress`, and `04 — Design System`. Retrieved screen frames are 390 × 844 px:

- My Library — node `12:2`
- My Book Collection / Manage Books — node `16:587`
- Reading Journey / Reading Progress — node `18:2`
- Screen 02b — Add a Book modal — node `17:225`

The screen designs use book shelves, book-cover illustrations, reading statistics, a bottom navigation bar, search and filter controls, and an add-book sheet. The modal's design is present in Version 3; saving a book is not implemented.

The Figma file's top-level pages do not identify a separate Welcome screen. No Welcome HTML page is present in the three version folders.

## 4. Design System

The Figma Design System page includes color swatches, typography specimens, spacing/radius examples, and named reusable frames such as Book Cover Card, Status Badge, Add Book Button, Nav Item, Rating Stars, Stat Card, Filter Chip, Bottom Navigation, and Achievement Badge.

| Token | Value |
|---|---|
| Warm cream | `#f7f1e7` |
| Cocoa brown | `#8b6952` |
| Deep cocoa | `#6e5240` |
| Sage | `#dce6d5` |
| Dusty pink | `#f0d9dd` |
| Soft caramel | `#e9d8bd` |
| Latte beige | `#d8c2a8` |
| White | `#fffdf9` |

Headings use DM Serif Display; supporting text uses Nunito. The Figma specimens specify:

| Style | Figma specimen |
|---|---|
| Heading H1/H2/H3/H4 | DM Serif Display Regular, 28/22/18/15px |
| Number / Stat | DM Serif Display Regular, 24px |
| Body Regular / SemiBold | Nunito, 14px |
| Body Small / Small SemiBold | Nunito, 12px |
| Body Caption / Label Caption | Nunito, 11px |
| Label Tiny | Nunito, 10px |
| Label Button | Nunito ExtraBold, 15px |

Spacing examples include 4, 8, 12, 16, 20, and 24px; radius examples include 8, 14, 20px, and pill. The implementation defines the main colors as CSS custom properties and loads the two fonts from Google Fonts with fallbacks.

See the captured [palette](./screenshots/figma-design-system-color-palette.png), [typography](./screenshots/figma-design-system-typography.png), and [spacing/radius](./screenshots/figma-design-system-spacing.png) evidence.

## 5. Figma MCP Integration

The workspace already had a Figma MCP server configured, and the project's `.mcp.json` contains a `figma` server entry. Figma MCP was used during the project to retrieve design context, node metadata, asset references, and screenshots. This final documentation pass also retrieved screenshots for the named screen and design-system nodes.

The exact authentication/setup sequence is not preserved in the project source. MCP endpoint details and editor configuration are excluded from the public Git candidate; the connection is described without publishing secrets or machine-specific settings.

## 6. Version 1 — Initial Implementation

Version 1 is the initial My Library screen in [version-1/index.html](../version-1/index.html) and [version-1/styles.css](../version-1/styles.css), with SVG illustrations in `version-1/assets/`. It includes the three statistics cards, three bookshelf sections, reading percentages, decorative elements, and a bottom navigation presentation.

The bottom navigation entries in Version 1 are static list items, not links. The screen does not contain book-management or persistence behavior.

## 7. Version 2 — Design Improvements

Version 2 is kept in its own folder. Its HTML retains the Version 1 screen structure. The code comparison shows targeted visual refinements: reading-cover sizing and card height, more legible cover titles and percentages, adjusted progress-row/plank placement, and a more consistently sized bottom navigation. Several book-cover illustrations were changed to the requested Figma motifs (moon, diamond, and cup-like artwork).

Version 2 also remains a single static My Library screen with non-clickable navigation labels; it is not a functional book manager.

## 8. Version 3 — Third Iteration

Version 3 is kept separately in `version-3/`:

- [index.html](../version-3/index.html) — My Library, based on the Version 2 visual foundation, with links between screens.
- [my-book-collection.html](../version-3/my-book-collection.html) — My Book Collection / Manage Books with five hard-coded book rows and an Add a Book modal.
- [reading-journey.html](../version-3/reading-journey.html) — reading goal, statistics, monthly chart, achievements, and favorite-book presentation.
- [styles.css](../version-3/styles.css) and local SVG assets — screen and modal styling/artwork.

Version 3 adds working bottom-navigation links and modal open/close behavior. Its search input, filter chips, collection rows, reading progress, and statistics are presentation-only. The Save button and cover upload area are not wired to application data. Narrow-screen CSS adjustments were added during Stage 8 QA.

## 9. Comparison of Version 1, Version 2, and Version 3

| Aspect | Version 1 | Version 2 | Version 3 |
|---|---|---|---|
| Screens in folder | My Library | My Library | My Library, My Book Collection, Reading Journey |
| Main purpose | First screen implementation | Visual refinement of the first screen | Extend the design to additional screens |
| Main changes | Initial layout, styles, and artwork | Cover motifs, reading-card proportions, text sizing, progress-row layering, navigation dimensions | Additional screens/assets, linked navigation, Add a Book modal, narrow-screen refinements |
| Navigation | Static labels | Static labels | Working links between the three HTML pages |
| Data and management behavior | Static | Static | Static; modal open/close only |
| Persistence | None | None | None |

The comparison is based on the actual HTML/CSS and the captured same-viewport screenshots. Versions were not renamed or merged.

## 10. Interactive MVP

The Stage 8 request refers to a completed Interactive MVP, but inspection found no separate Interactive MVP folder, data layer, or feature implementation in this workspace. The only JavaScript in the three versions is the Add a Book dialog's `showModal()`, close-button, Cancel, and backdrop-close wiring in Version 3.

The Save button, form validation, search, status/genre filtering, Book Details, editing existing books, read-page updates, dynamic statistics, removal, and localStorage are not implemented. Accordingly, the current source is a visual prototype with a small number of working interactions, not a complete Interactive MVP. See the [Stage 8 test results](./stage-8-testing-report.md).

## 11. Testing and Quality Assurance

The QA review was performed manually in the browser. At 390 × 844 and 320 × 700, the three Version 3 screens were checked for horizontal overflow, clipped content, navigation visibility, book-card fit, and modal reachability. Responsive clipping found at 320px was fixed in Version 3 CSS and rechecked.

Navigation and modal open/close passed. Most requested data workflows failed because they are absent. At 320 × 700, the modal actions are reachable by scrolling within the modal. There is no automated test runner or pixel-diff result. Full pass/fail evidence is in [stage-8-testing-report.md](./stage-8-testing-report.md).

## 12. Before-and-After Comparison

Genuine Figma MCP captures and browser captures are included in [screenshots/](./screenshots/). The My Library captures are all 390 × 844 CSS pixels:

| Design/reference | Initial | Refined | Third iteration |
|---|---|---|---|
| [Figma My Library](./screenshots/figma-my-library-390x844.png) | [Version 1](./screenshots/version-1-my-library-390x844.png) | [Version 2](./screenshots/version-2-my-library-390x844.png) | [Version 3](./screenshots/version-3-my-library-390x844.png) |

Additional like-for-like captures are available for [Manage Books Figma](./screenshots/figma-my-book-collection-390x844.png) and [Version 3](./screenshots/version-3-my-book-collection-390x844.png), [Reading Progress Figma](./screenshots/figma-reading-journey-390x844.png) and [Version 3](./screenshots/version-3-reading-journey-390x844.png), and the [Add a Book Figma modal](./screenshots/figma-add-book-modal-390x844.png) and [Version 3 modal](./screenshots/version-3-add-book-modal-390x844.png).

These are unaltered screenshots of the source design and the actual HTML pages. The comparison is visual/manual; no pixel-difference score is claimed.

## 13. Challenges and Solutions

- **Accurate Figma assets:** Retrieved and stored local SVG artwork for the additional Version 3 screens rather than substituting generic icons.
- **Preserving prior iterations:** Kept Version 1 and Version 2 in their existing folders and created Version 3 separately.
- **Small-screen clipping:** QA at 320px exposed wrapping/overlap issues in filters, shelf headings, goal text, and statistic labels. Narrow-screen CSS overrides corrected those issues without changing the 390px layout.
- **Scope versus expected MVP:** The requested feature list was not present in the inspected source. The QA and defense documents identify this directly instead of inventing functionality or claiming tests passed.
- **Public repository safety:** The target GitHub repository is empty, while this workspace has no Git repository yet. MCP/editor settings will be ignored, and the final push will wait for explicit user approval.

## 14. Conclusion

The source preserves three separate design iterations and provides real screen and design-system evidence. Version 3 includes the requested additional visual screens, responsive refinements, linked navigation, and the Add a Book modal. It does not include most Interactive MVP data workflows, Book Details, or localStorage. Those limitations should be stated clearly during submission and defense.
