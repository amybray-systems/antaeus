# Antaeus — Changelog

## v1.3 — Automatic published library loading (pending browser acceptance)
- Load knowledge/retirement-library.json on HTTP(S) startup.
- Add new articles and sources without overwriting existing records; skip duplicate articles and conflicting source references.
- Preserve pending verification status, record changes in import history, and report load failures.
- Manual import remains available for reviewed updates.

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
