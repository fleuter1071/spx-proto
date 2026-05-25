# Sponsor Rapid

Local static prototype for the OASIS ACF Sponsor Application, focused on Section 2: Background.

## What Is In This Repo

- `index.html` is the clean local prototype to edit.
- `assets/` contains the images, audio, and video used by the prototype.
- `Section 2.html` is the original Salesforce Experience Cloud browser export.
- `Section 2_files/` contains assets and runtime files saved with the original export.

## Run Locally

```bash
npm run dev
```

Then open:

```text
http://localhost:8000
```

No package install is required. The script uses Python's built-in static file server.

Note: the prototype currently loads Salesforce Lightning Design System CSS from the public CDN so the local page matches the intended styling. The app media files are local.

## Current Prototype Behavior

- Shows the Section 2 background form as a static page.
- Includes accordion sections for child information, sponsor identity, previous names, birth place, current address, past addresses, background status, and authorization.
- Includes local audio, video, and document-help media.
- Uses Salesforce Lightning Design System styling from a CDN.
- Does not submit to Salesforce or save form data.

## Recommended Working Pattern

Make prototype changes in `index.html` first. Keep `Section 2.html` as a reference snapshot unless you need to compare against the original Salesforce page.
