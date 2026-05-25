# Repository Instructions

## Project Purpose

This repository is a local static prototype for the OASIS ACF Sponsor Application, focused on Section 2: Background.

## Local Project Defaults

- Treat `index.html` as the primary editable prototype.
- Treat `Section 2.html` as the original Salesforce Experience Cloud export/reference snapshot.
- Keep prototype assets in `assets/`.
- Avoid editing files inside `Section 2_files/` unless the task specifically requires working from the original export.

## Running Locally

Use the project script:

```bash
npm run dev
```

The script serves the folder as a static site at `http://localhost:8000`.

## Implementation Notes

- This is a static project; there is no Salesforce backend connection.
- Keep changes visually consistent with the existing Salesforce Lightning Design System and USWDS styling.
- Prefer small, clear edits to `index.html` until the prototype becomes complex enough to justify splitting CSS or JavaScript into separate files.
- Do not commit generated browser-export files or operating system metadata unless explicitly needed.
