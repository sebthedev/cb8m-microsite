# cb8m.sebthedev.com

Personal GitHub Pages microsite for sharing civic concepts, workflow prototypes, public-data analyses, and draft committee proposals related to Manhattan Community Board 8 (CB8M).

> **Attribution:** Maintained by Sebastian Hallum Clarke (CB8M Board Member & Co-Secretary) in a personal capacity for discussion. Materials hosted here are personal concepts and drafts and do not represent official adopted positions of Manhattan Community Board 8 unless explicitly noted.

## Structure

- `/` (`index.html`): Unified project directory hub showcasing all 4 projects
- `/assets/site.css`: Shared design tokens, layout, card grids, tables, and responsive rules
- `/autominutes/`: AutoMinutes for CB8M first-draft meeting minutes and committee resolution engine
  - `/autominutes/index.html`: Architecture overview, interactive excerpt viewer, 25 committee styleguide profiles, and Reviewer Queue preview
  - `/autominutes/samples/`: Sanitized sample PDF, Word (`.docx`), and page-1 preview outputs (Full Board, Transportation Committee, Street Life Committee)
- `/resolutions-backfill/`: Historical CB8M Resolutions Backfill project (2003 to 2026)
  - `/resolutions-backfill/index.html`: Searchable, filterable ledger of all 4,899 historical resolutions with live Airtable upload status and R-numbers, year-by-year progress table, and end-to-end acquisition/OCR/stamping pipeline summary
  - `/resolutions-backfill/data/`: Sanitized JSON and CSV exports of all 4,899 historical resolutions
- `/resolution-outcomes/`: 23-year CB8M Resolution Outcomes & Effectiveness project (2003 to 2026)
  - `/resolution-outcomes/index.html`: Resolution Outcomes project hub linking all 3 pillars and the UI mockup
  - `/resolution-outcomes/tracker.html`: Searchable Resolution Impact Tracker across 4,775 verified resolutions with primary-source PDF and agency links
  - `/resolution-outcomes/effectiveness-study.html`: Empirical Effectiveness Study Report and committee-by-committee proposer playbook
  - `/resolution-outcomes/system-and-operations.html`: System & Operations Guide covering historical data provenance, autonomous verification pipeline, Airtable schema, and `cb8m.com` integration
  - `/resolution-outcomes/mockup.html`: Interactive `cb8m.com` UI mockup across all 5 public outcome status labels
  - `/resolution-outcomes/explorer.html`: Redirect shim preserving legacy links to `/resolution-outcomes/tracker.html`
- `/nlz-proposal/`: District-wide Neighborhood Loading Zone (NLZ) expansion proposal
  - `/nlz-proposal/index.html`: Audited block-by-block methodology, DOT & neighbor safeguards, ranked priority tables, 33 existing NLZs inventory, and draft committee resolution
  - `/nlz-proposal/map.html`: Full-screen interactive Leaflet map across all 303 CD8 blocks with mid-block suggested strips (~50 ft) and 33 verified existing DOT NLZs
  - `/nlz-proposal/data/`: Open CSV, curb-strip GeoJSON, and summary JSON datasets

## Adding a new project

1. Create a new subfolder (for example, `/my-concept/`) with an `index.html` containing `<meta name="robots" content="noindex, nofollow" />`, favicon links, and the unified top notice strip and navigation bar.
2. Add a project card to `/index.html` and link it in the top navigation if appropriate.
3. Commit and push to `main` to deploy automatically via GitHub Pages.
