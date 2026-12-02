# Little Book Nook

Little Book Nook is a mobile-first Figma-to-code UI/UX assignment implemented with plain HTML, CSS, and local SVG artwork. It contains three preserved iterations and documentation of the Stage 8 QA review.

## Project versions

- **Version 1:** [version-1/index.html](./version-1/index.html) — initial My Library screen.
- **Version 2:** [version-2/index.html](./version-2/index.html) — refined My Library screen.
- **Version 3:** [version-3/index.html](./version-3/index.html) — My Library, with navigation to My Book Collection and Reading Journey.
- **Version 3 screens:** [My Book Collection](./version-3/my-book-collection.html) and [Reading Journey](./version-3/reading-journey.html).

Open the relevant HTML file directly in a modern browser. No package installation, build step, or server is required. Google Fonts are requested over the network; local fallbacks are declared in the CSS.

## Current implementation status

Version 3 is a static screen prototype with working page navigation and Add a Book modal open/close controls. The collection, search/filter chips, reading statistics, and progress values are static. Saving books, validation, book details, editing/removal, computed statistics, and localStorage persistence are not implemented in the inspected source. There is no separate Interactive MVP folder in this workspace.

## Documentation and evidence

- [Final report](./report/final-report.md)
- [Prompts used](./report/prompts-used.md)
- [Defense preparation](./report/defense-preparation.md)
- [Stage 8 QA report](./report/stage-8-testing-report.md)
- [Screenshot evidence index](./report/screenshots/README.md)

The `.mcp.json` and `.vscode/` MCP/editor settings are deliberately excluded from Git. Figma MCP was already configured for the workspace; no credentials or private connection settings are part of this submission.
