# Maintenance Notes

## dan/maintenance — 2026-11-23

### What we did

#### Comment fix — `documentNotesApi.js`
- **Problem:** The JSDoc comment in `src/modules/commitModule/documentNotes/documentNotesApi.js`
  referred to "dan-api documentnotes module" (the old module path). The actual backend
  module was moved to `commitModule` in an earlier refactor.
- **Fix:** Updated the comment to reference `commitModule` so the source of truth is clear
  for anyone reading the frontend API wrapper.
- **Files changed:** `src/modules/commitModule/documentNotes/documentNotesApi.js`

### Why this was maintenance, not a feature
No logic was changed. This corrects a stale reference left behind after the backend
module was reorganised into `commitModule`.
