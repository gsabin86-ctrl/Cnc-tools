# CNC Toolbase

[CNC Toolbase](https://cnctoolbase.com/) opens Foundry, the machine shop simulator. The [tool database](https://cnctoolbase.com/database/) provides a searchable reference for Swiss CNC inserts, holders, modules, shanks, adapters, specifications, compatibility and cutting data.

## Repository Layout

| Path | Purpose |
|---|---|
| `toolbase/` | Owner-approved data seed, canonical schema, provenance records, build scripts, audits, and tests. |
| `docs/` | GitHub Pages site with Foundry at the root, the custom domain and the catalog. |
| `catalogs/` | Local manufacturer-document library. PDFs are intentionally not tracked by normal Git; schema maps are tracked. |
| `legacy/` | Preserved v1/v2 databases, experiments, scripts, and historical planning documents. Nothing here is canonical. |

- `toolbase/docs/ARCHITECTURE.md` - current source-of-truth and directory rules.
- `toolbase/README.md` - build, source, and audit commands.
- `docs/index.html` - published build from the [Foundry repository](https://github.com/gsabin86-ctrl/Foundry).
- `docs/database/index.html` - public catalog interface.
- [HaasSim](https://cnctoolbase.com/HaasSim/) in `docs/HaasSim/index.html` embeds [neka-nat’s VF-2 simulator](https://haasvf2-web.vercel.app/). The simulator runs on the author’s site. Keep the [GitHub project credit](https://github.com/neka-nat/haasvf2-web) and the direct link visible.

Existing bookmarks under `/foundry/` and `/v3/` still work. The catalog uses the same scripts, styling, generated data and offline cache at both `/database/` and `/v3/`. The worker for each route stays in its own directory so neither controls the simulator. When editing the catalog page or install manifest, keep the copies in `docs/database/` and `docs/v3/` identical. The data build writes only to `docs/v3/data/`.

## Data Flow

```text
owner-approved JSONL seed + manufacturer-source manifest + approved imports + shop inputs
                                   |
                                   v
                       deterministic v3 build
                                   |
                   +---------------+---------------+
                   |                               |
                   v                               v
           canonical SQLite               search/detail JSON
                   |                               |
                   +---------------+---------------+
                                   v
                         audits and GitHub Pages
```

SQLite and published JSON files are generated outputs. Do not hand-edit them.

## Quick Start

To preview the published site from the repository root, run the following command.

```powershell
python -m http.server 8000 --directory docs
```

Open [Foundry](http://127.0.0.1:8000/) or the [tool database](http://127.0.0.1:8000/database/).

To rebuild and audit the catalog from a full checkout, use these commands.

```powershell
python toolbase/scripts/build.py
python toolbase/scripts/audit.py toolbase/build/toolbase.sqlite
python -m unittest discover -s toolbase/tests -v
```

## Data Rules

- Existing canonical records are owner-approved.
- Missing is better than invented.
- Manufacturer catalog and website provenance stays attached to the published record.
- Approval is separate from citation precision; a broad catalog range can later be refined to an exact page without invalidating the record.
- Compatibility follows `station -> holder -> insert` or `station -> shank -> module -> insert`.
- Work-material recommendations, not manufacturer grades, are the primary public organization for inserts.
- Internal workflow states remain available for maintenance but are not public-facing badges.
- Unit conversions and RPM/feed-rate calculations are display-only.
