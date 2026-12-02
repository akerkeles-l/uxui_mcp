# Little Book Nook — Prompts Used

This archive reproduces the substantive user requests retained in the local project-session history, organized by stage. Formatting is normalized; temporary local attachment paths are omitted. Short `#get_design_context` messages were MCP tool invocations, not project requirements, so they are not listed as design prompts. No Stage 7 implementation prompt was found in the retained history.

## Preliminary Figma structure audit

> Thank you for the initial design overview.
>
> Now I need a deeper structural audit of my actual Figma file for my UI/UX Design-to-Code assignment.
>
> The project contains four mobile screens:
> 1. Welcome
> 2. My Library
> 3. Reading Journey
> 4. My Book Collection
>
> Please inspect the actual Figma structure using MCP, especially the My Library screen. Verify layer naming, Auto Layout, reusable book/progress components, variants, color/typography variables, spacing/sizing consistency, and frame hierarchy. For every finding, say what you found, whether it is correct or problematic, why it matters for AI code generation, and how to improve it. If MCP cannot expose a property, say so explicitly.
>
> Do not generate code or modify my Figma file yet. Focus on My Library first, then briefly assess the other screens. I need concrete findings, not assumptions.

## Version 1 — initial generation and workspace inspection

### Workspace inspection request

> We have successfully connected Figma MCP.
>
> Figma returned the actual design context for:
> Screen 01 — My Library
> Node ID: 12:2
> Frame size: 390 × 844 px.
>
> Before generating any code, inspect my currently open VS Code workspace.
>
> Identify the existing project structure and relevant files; determine whether it uses HTML/CSS/JavaScript, React, or another framework; identify the entry point, launch method, and installed dependencies; recommend the simplest suitable approach; and explain exactly which files you plan to create or modify.
>
> Do not create a new project, delete or overwrite existing files, modify the Figma design, or generate code yet. Keep this implementation separate from my Flutter coursework if this workspace is not already the right project. Return a short workspace inspection report.

### Version 1 implementation request

> Now proceed with Version 1 of my Figma Design-to-Code assignment.
>
> SOURCE DESIGN:
> - Figma file: `https://www.figma.com/design/faC0aHlLBqk9zHaWRAnVTa/Untitled?node-id=12-2`
> - Selected frame: Screen 01 — My Library
> - Frame dimensions: 390 × 844 px
>
> Use the Figma MCP tools again to retrieve the actual design context, screenshot, layer tree, reference JSX/Tailwind, and available visual assets before implementation. Do not rely only on the previous summary.
>
> IMPLEMENTATION:
> Use standalone HTML and CSS, as recommended in the workspace inspection.
>
> Create only:
> - `version-1/index.html`
> - `version-1/styles.css`
> - `version-1/assets/` if required
>
> Reproduce the original Figma My Library screen as accurately as possible:
> - Warm cream background: `#f7f1e7`
> - Cocoa-brown text: `#8b6952`
> - Sage: `#dce6d5`
> - Dusty pink: `#f0d9dd`
> - Soft caramel: `#e9d8bd`
> - Headings: DM Serif Display
> - Supporting text: Nunito
> - Three reading statistics cards
> - Three bookshelf cards
> - Book titles, reading progress and decorative illustrations
> - Bottom navigation
>
> Preserve the original visual hierarchy, spacing, proportions, typography, rounded corners, colors and alignment. Use actual images and illustrations from Figma when available. Do not replace illustrations with random emoji or generic placeholders. Keep the page designed for 390 × 844 px and responsive for smaller and larger mobile screens without changing the original mobile design.
>
> Do not modify `.mcp.json` or `.vscode/mcp.json`. Do not create a new project, add unnecessary dependencies, modify the original Figma file, or work on the other screens yet.
>
> After implementation, tell me exactly which files you created, explain how to open Version 1 in a browser, report any Figma assets you could not retrieve, and do not claim pixel-perfect accuracy without comparing the actual screenshots. This is Version 1; we will compare and improve it later.

## Phase 4 — design comparison

> We are starting Phase 4: Design Comparison. Compare the attached Original Figma and HTML/CSS Version 1 screenshots.
>
> Analyze layout/alignment, typography, colors/backgrounds, statistics cards, bookshelves/covers, spacing/dimensions, illustrations, bottom navigation, and overall similarity. Create a table with: Criterion, Original Figma, Version 1, Difference, Required Fix. Identify the five most important visual differences.
>
> Do not modify code or invent measurements. Use the actual screenshots as evidence.

*Two screenshots were attached to that prompt; their temporary session paths are omitted here.*

## Phase 5 — Version 2 design improvement

> We are now starting Phase 5: Version 2 — Design Improvement.
>
> Use the Phase 4 comparison results to improve my existing Little Book Nook implementation.
>
> IMPORTANT:
> - Keep Version 1 completely unchanged.
> - Create a separate folder named `version-2`.
> - Use the original Figma design as the visual reference.
> - Retrieve the Figma design context and available assets again using Figma MCP.
> - Do not redesign the interface or introduce a new visual style.
>
> Fix these five issues:
>
> 1. WANT TO READ BOOK COVER ARTWORK
> Restore the original Figma cover motifs: Alice in Wonderland crescent moon; Peter Pan diamond; Anne of Green Gables cup-like motif. Use actual Figma assets if available. Do not substitute flowers, random icons or emoji; if an original asset cannot be retrieved, explain that instead of inventing a replacement.
> 2. CURRENTLY READING BOOK COVERS
> Adjust the cover proportions and heights to match the original Figma design more closely.
> 3. READING PROGRESS ROW
> Put the decorative shelf plank behind the progress bars; keep bars fully visible; make 65%, 32%, and 80% clearly visible below them; avoid overlap or clipping.
> 4. BOTTOM NAVIGATION
> Show all three icons and labels, selected My Library state, and home indicator within the 390 × 844 px viewport without hiding important content.
> 5. SMALL TYPOGRAPHY
> Improve readability of book titles, supporting labels, and progress percentages while retaining DM Serif Display for headings and Nunito for supporting text.
>
> Preserve the original warm cream, cocoa, sage, dusty pink, and caramel palette, all book titles/statistics/shelf content, responsiveness, and decorative illustrations that already match Figma. Do not modify the Figma file or Version 1.
>
> After implementation, list the files created in Version 2, explain each of the five improvements, explain how to run Version 2 in a browser, identify unavailable Figma assets, and do not claim pixel-perfect accuracy without a new screenshot comparison.

## Version 3 — remaining Figma screens

> We have successfully completed Version 2 of the Little Book Nook project. It works correctly, and I am satisfied with its current design.
>
> Do not restart the project. Do not modify or break Version 2.
>
> Next goal: include My Book Collection and Reading Journey. My Library is already implemented. The Welcome screen can remain an additional screen if appropriate, but prioritize the three main screens.
>
> Before coding:
> 1. Inspect the complete existing Version 2 folder.
> 2. Use Figma MCP to retrieve the My Book Collection and Reading Journey design context.
> 3. Identify layout, components, colors, typography, spacing, and navigation.
> 4. Check which existing CSS styles and SVG assets can be reused.
> 5. Compare the new screens with My Library.
>
> Preserve the Little Book Nook visual identity; use the existing warm cream, cocoa, sage, dusty pink, and caramel palette; keep DM Serif Display and Nunito; maintain consistent navigation; and reuse existing components/assets where possible. Do not invent a new visual style or introduce unnecessary dependencies.
>
> Keep Version 1 and Version 2 unchanged. Create a separate working implementation for the next stage using Version 2 as the visual foundation.
>
> Your first response must state what you found in the project, what you retrieved from the two Figma screens, which existing components/assets can be reused, which new files need to be created, and a clear implementation plan in small steps. Do not write or modify code yet. Wait for my approval.

## Stage 6 — Add a Book modal

> We are continuing the existing Little Book Nook Design-to-Code project. Manage Books and Reading Progress have already been implemented; My Library Version 2 is complete. Do not recreate those screens, restart the project, or modify Version 1 or Version 2.
>
> Implement the existing Figma screen “Screen 02b — Add a Book (Modal)” using Figma MCP. Include the Add a Book title, cover upload area, title/author, genre, page count, reading status (Want to Read, Reading, Finished), start and finish dates, rating, Cancel, Save to My Library, and close icon. Preserve the existing colors, typography, spacing, rounded corners, and shadows.
>
> Clicking Add a Book opens the modal over Manage Books; the close icon and Cancel close it; the layout works on mobile. Save must be present, but full saving is for Stage 7. Inspect first, reuse assets/styles, do not add dependencies, keep other screens working, and do not duplicate screens.
>
> Test open/close and report files, implementation, tests, and remaining issues. Do not proceed to Stage 7.

## Stage 7 — Interactive MVP

The Stage 8 request below says an Interactive MVP had been implemented, but no separate Stage 7 prompt or Interactive MVP source folder was found in the retained project history/files. The current source was tested as it exists; this archive does not invent a Stage 7 prompt or implementation.

## Stage 8 — testing and quality assurance

> The Little Book Nook Interactive MVP has been implemented. Perform a complete QA review. Do not redesign, add features, restart, modify Version 1/2, or break functionality; fix only actual bugs.
>
> Test navigation between My Library, Manage Books, and Reading Progress; modal open/close; adding a book; validation; title/author search; status/genre filters; Book Details; status changes; read-page and percentage updates; statistics; removal; localStorage; and persistence after refresh.
>
> Test 390 × 844 and 320 × 700 for overflow, clipping, modal visibility, button accessibility, navigation, text readability, and book cards. Compare colors, typography, spacing, cards, covers, modal, and navigation with Figma; do not redesign.
>
> Create `report/stage-8-testing-report.md` with performed tests, pass/fail, bugs, fixes, limitations, and responsive results. Do not claim unperformed tests passed; end with the actual application status.

## Stage 9 — final submission and GitHub preparation

The current request asks for a source-grounded final report, prompt archive, defense preparation, screenshot inventory, and a safe GitHub upload. It explicitly requires inspecting versions and evidence, preserving existing work, excluding secrets/settings, confirming the exact remote, showing the upload file list and commands, and waiting for explicit approval before pushing. No push has been authorized by this prompt.
