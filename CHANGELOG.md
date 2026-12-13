# Antaeus — Changelog

## v1.3.2 — Clear filters (candidate)
- Add a secondary Clear filters button that resets search and all four dropdowns without modifying stored knowledge.
- Maintain a 44px minimum target height and visible keyboard focus.
- Browser acceptance and regression testing pending.

## v1.3.1 — Accessibility remediation (deployed)
- Associate Domain, Category, Topic and Verification labels with their select controls (DEF-002).
- Correct main article heading hierarchy from H3 to H2, retaining existing CSS (DEF-003).
- Embed a Solid Blue diamond favicon (DEF-001).
- Production desktop Lighthouse retest: performance 100, accessibility 100, best practices 100, SEO 91; DevTools reported no issues.
- Duplicate import review still offers Skip; final regression and dialog contrast testing pending.

## v1.3 — Automatic published library loading (browser acceptance completed)
- Load knowledge/retirement-library.json on HTTP(S) startup.
- Add new articles and sources without overwriting existing records; skip duplicate articles and conflicting source references.
- Preserve pending verification status, record changes in import history, and report load failures.
- Manual import remains available for reviewed updates.

### v1.3 QA baseline — December 13, 2026
- User confirmed automatic loading, article/PDF access, rejection of four invalid imports, data preservation, local edit preservation and browser isolation.
- User confirmed keyboard navigation, dialog keyboard behavior, 200% zoom, Narrator content reading and portrait mobile layout, editing, filters and PDF access.
- Desktop Lighthouse: performance 100, accessibility 89, best practices 96, SEO 91. Main-page automated contrast passed; select labels and heading order failed.
- Dialog contrast, detailed screen reader control announcements, landscape and other browser environments remain unverified.

## v1.2.1 — Readability refinement (accepted)
- Increased main text and controls to 18px, article headings to 22px, metadata to 16px and footer text to 15px.
- Increased main line spacing and search placeholder contrast.
- Preserved application logic and dialog styling. JavaScript syntax checked; browser appearance accepted by user.

## v1.2 — Typography and readability
- Increased main text to 16px, article headings to 20px and metadata to 14px.
- Improved line spacing and dashboard typography.
- User testing found the visual improvement insufficient; superseded by v1.2.1 candidate.

## v1.1 — Article dialog improvements
- Added header dismissal and persistent bottom Close controls.
- Improved dialog colors and visual separation.

## v1.0 — Initial release
- Knowledge article management, search and filters, JSON import, backup export, source registry and import history.
- Local browser storage, duplicate review and revision handling.

## Known limitations
- Automatic loading currently targets the retirement library only; existing records require manual review for updates.
- Retirement articles remain pending verification.
- Formal accessibility and full production regression testing remain pending.

Historical release dates have not been independently verified.
