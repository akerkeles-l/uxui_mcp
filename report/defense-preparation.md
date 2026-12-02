# Little Book Nook — Defense Preparation

## Short project explanation

“Little Book Nook is a mobile-first reading-library design made in Figma and implemented in HTML, CSS, and SVG. I kept three separate code versions. Version 3 adds the book collection and reading journey screens, linked navigation, and an Add a Book modal. The data-management features are not complete, so I describe Version 3 as a visual prototype rather than a full Interactive MVP.”

## Design and design system

- **Colors:** warm cream `#f7f1e7`, cocoa brown `#8b6952`, deep cocoa `#6e5240`, sage `#dce6d5`, dusty pink `#f0d9dd`, soft caramel `#e9d8bd`, and latte beige `#d8c2a8`.
- **Typography:** DM Serif Display for headings and prominent numbers; Nunito for body text and controls.
- **Design details:** rounded cards and controls, pastel background shapes, illustrated book covers, shelf decorations, rating stars, and bottom navigation.
- The Figma Design System page contains color swatches, typography specimens, spacing/radius examples, and reusable element frames. See the screenshots under [report/screenshots/](./screenshots/).

## What Figma MCP does

“Figma MCP lets the coding assistant retrieve structured information from the Figma file, such as selected node design context, layer metadata, asset references, and screenshots. It helps the implementation use the real design rather than guessing.”

## How it was connected to VS Code

“The workspace already had Figma MCP configured when the coding stages began. The project includes a Figma server entry in `.mcp.json`, and the workspace also had `.vscode/mcp.json`. I used the connected Figma tools to inspect nodes and get screenshots. I did not set up or re-authenticate the connection during this final stage. The configuration files are excluded from the public upload because they are machine-specific and may contain private connection details.”

If asked for the exact authentication sequence: “That setup sequence is not recorded in the source files, so I cannot accurately describe the exact sign-in steps.”

## How Version 1 was generated

“I started with the My Library Figma frame, retrieved its design context and assets through Figma MCP, and built the screen using standalone HTML and CSS. I used local SVG artwork and the Figma color and typography choices. Version 1 is preserved in its own folder.”

## What changed in Version 2

“I compared the first screen with the Figma design and created Version 2 as a separate copy. I adjusted the reading-cover proportions and progress-row spacing, made labels easier to read, adjusted the bottom navigation sizing, and replaced several cover motifs with the Figma moon, diamond, and cup-like artwork. Version 1 was kept unchanged.”

The code comparison confirms those targeted changes; Version 2 is still a static My Library screen.

## What was implemented in Version 3

“I kept Version 1 and Version 2 and created Version 3 separately. It contains My Library, My Book Collection, and Reading Journey. The bottom navigation links work between those pages. The Add a Book button opens a modal, and its close button, Cancel, and backdrop close it. The collection data and dashboard values remain hard-coded.”

## Difference between the three versions

- **Version 1:** initial static My Library screen; its bottom navigation is labels and icons, not links.
- **Version 2:** separate My Library iteration with improved book artwork, card proportions, progress layout, typography, and navigation sizing; still static.
- **Version 3:** three screens, linked navigation, Figma assets, a modal, and narrow-screen CSS fixes; data features remain static.

## What “Interactive MVP” means here

“An Interactive MVP is a minimum usable version with working core user flows, not only a visual mockup. For a reading library, that would mean adding and managing books, searching/filtering them, updating reading progress, and keeping data after refresh.”

“The current workspace does not contain those complete flows. The Stage 8 audit found that only the page navigation and Add a Book modal open/close behavior work. I report the missing parts instead of claiming they are implemented.”

## How the current interactions work

- Navigation is made of ordinary links between the three Version 3 HTML files.
- The Add a Book button calls the browser’s native dialog `showModal()`.
- The close icon and Cancel call `close()`; clicking the dialog backdrop also closes it.
- The Save button, cover upload area, search input, and filter chips are visual controls only. The rows and statistics are hard-coded.

## How localStorage works

“It is not implemented in this project. The app does not save books to localStorage, and a refresh restores the hard-coded sample content. I verified this during Stage 8.”

## Testing and responsive design

“I manually checked navigation and modal open/close. I checked the three screens at 390 × 844 and 320 × 700 for horizontal overflow, clipping, navigation visibility, text, cards, and modal access. The 320px checks exposed clipping; I fixed it with narrow-screen CSS rules and rechecked. The modal actions fit at 390px and are reachable by scrolling inside the modal at 320px. The broader book-management tests failed because those features are not implemented.”

“There is no automated test runner or pixel-diff report. The screenshots are real Figma MCP and browser captures, and the comparison was manual.”

## Possible teacher questions and simple answers

**Q: Why did you choose HTML and CSS?**

A: “The workspace inspection found no existing framework, and standalone HTML and CSS were the simplest fit for this mobile UI assignment.”

**Q: What does Figma MCP contribute?**

A: “It provides access to actual Figma design context, metadata, assets, and screenshots, which helps me implement the design more accurately.”

**Q: What is the main difference between Version 1 and Version 2?**

A: “Version 2 improves the My Library screen’s book artwork, reading-card sizing, progress layout, typography, and bottom navigation. It stays in a separate folder.”

**Q: What is new in Version 3?**

A: “It adds My Book Collection and Reading Journey screens, linked navigation, a responsive Add a Book modal, and mobile-width fixes.”

**Q: Can you save a book right now?**

A: “No. The Save button is present, but saving has not been implemented. That is listed as a limitation in my QA report.”

**Q: Can you open Book Details?**

A: “No. There is no Book Details view in the current source.”

**Q: Does the application use localStorage?**

A: “No. The data is static and does not persist after refresh.”

**Q: What did you test?**

A: “I tested navigation and modal closing, compared the screens with Figma, and checked responsive layouts at 390 by 844 and 320 by 700. I recorded missing workflows as failures instead of claiming they passed.”

**Q: What would you do next?**

A: “I would implement and test the core book data flows: add and validate books, search and filter, edit progress/status, view details, remove books, update statistics, and save data locally.”

## Evidence to show

Show the [final report](./final-report.md), [Stage 8 QA report](./stage-8-testing-report.md), and [screenshot index](./screenshots/README.md). Be clear that screenshots of absent Book Details and book-data workflows do not exist yet.
