# Grist connectors

Two single-file [Grist](https://github.com/gristlabs/grist-core/) custom widgets that match a name in a row against external authorities and write the result back to the table.

| File | Purpose | Sources | Output column(s) |
|---|---|---|---|
| `authority_select.html` | Find authority IDs for a name | Wikidata, GND, Getty ULAN / AAT / TGN | `external_id`, e.g. `wikidata:Q42, GND:118540238, AAT:300198841` |
| `geo.html` | Find coordinates for a place | GeoNames, Wikidata, Getty TGN | Latitude, Longitude, optional source ID |

Each source is validated separately; IDs from other sources in the same cell are kept.

## Setup

1. Host the files with GitHub Pages (**Settings → Pages → branch `main`, root**):
   `https://<user>.github.io/<repo>/authority_select.html`
2. In Grist: **Add widget → Custom → Custom URL**, paste the URL, set access to **Full document access**.
3. Link it to your table with **Select By**, then map the columns in the creator panel.
4. Choose the sources in **⚙ Sources / Settings** (or with `?sources=aat,wikidata` in the URL).

`geo.html` needs a free [GeoNames](https://www.geonames.org) username (with "free web services" enabled), set in ⚙ Settings or via `?geonames_user=...`.

## Notes

- Hover the ↗ or 📍 icons for a preview box (page or map).
- Wikidata, GND and OpenStreetMap work from the browser. Getty endpoints may be blocked by CORS depending on your setup.
- Runs entirely in the browser; users need internet access to the sources.

## Credits

Built with Claude (Sonnet 5.5 Medium).
