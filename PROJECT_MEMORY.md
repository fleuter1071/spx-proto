# Project Memory

## 2026-05-24 13:46 ET

- Feature/work: Initial local project review and setup.
- Description/value: Reviewed the repository structure and identified `index.html` as the clean local prototype source, with `Section 2.html` and `Section 2_files/` serving as the original Salesforce export/reference materials.
- Files changed: `AGENTS.md`, `PROJECT_MEMORY.md`, `.gitignore`, `package.json`, `README.md`, `index.html`.
- Technical architecture/key decisions: Kept the app as a static HTML project instead of adding a framework. Added a no-install `npm run dev` command that uses Python's built-in static server. Kept `index.html` on the public SLDS CDN because the saved Salesforce `app.css` bundle did not preserve the intended clean prototype styling.
- Assumptions: The near-term goal is rapid local prototyping, not production Salesforce integration.
- Known limitations: Form actions are static; navigation buttons do not persist or submit data. The original export is large and includes Salesforce runtime code that is not suitable as day-to-day source. The page currently needs internet access for the SLDS stylesheet unless SLDS is vendored later.
- Key learnings: Use `index.html` for prototype iteration. Use the original export only when checking source copy, labels, or Salesforce-specific structure.
- Remaining TODOs: Consider splitting inline CSS and JavaScript into `assets/css/` and `assets/js/` once edits grow. Consider removing duplicated media in `Section 2_files/` after confirming it is only archival.
- Next steps: Run the local server and visually verify the prototype loads from local assets.
