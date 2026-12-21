# rust-maps-data-asia

Prebuilt map data of **Asia** (Russia included, as its 8 federal districts) for **rust-maps**, a compact OpenStreetMap backend (reverse and
forward geocoding, routing, road snapping, map matching) meant to serve a whole region, and one
day the planet, from a Raspberry Pi.

One of the data repos of the hub [`Addemin94/rust-maps-data`](https://github.com/Addemin94/rust-maps-data),
which lists them in its `index.json` and holds the binaries, the shared pipeline and the planet
diffs.

| What | Where |
|---|---|
| **Map data** (ODbL) | releases `data-YYYY-MM-DD-r<run>` (daily), one set of files per region |
| **`latest.json`**, `graph/` | the newest build of every region and the patch graph; `rust-maps` reads them through the hub's index |
| **This repo's pipeline** | `pipeline/regions.json` (the regions), `pipeline/polys/`, and `.github/workflows/build-maps.yml`, `schedule.yml` (daily, 06:00 UTC) and `bases.yml`, calling the hub's at a pinned commit |

## Regions (45)

`afghanistan`, `armenia`, `azerbaijan`, `bahrain`, `bangladesh`, `bhutan`, `brunei`, `cambodia`, `china`, `east-timor`, `india`, `indonesia`, `iran`, `iraq`, `israel-and-palestine`, `japan`, `jordan`, `kazakhstan`, `kuwait`, `kyrgyzstan`, `laos`, `lebanon`, `malaysia`, `maldives`, `mongolia`, `myanmar`, `nepal`, `north-korea`, `oman`, `pakistan`, `philippines`, `qatar`, `saudi-arabia`, `singapore`, `south-korea`, `sri-lanka`, `syria`, `taiwan`, `tajikistan`, `thailand`, `turkmenistan`, `united-arab-emirates`, `uzbekistan`, `vietnam`, `yemen`.

All are cut from openstreetmap.fr's asia extract, downloaded once per re-cut by `bases.yml`
(`rust-maps extract`, polygon in `pipeline/polys/`: osm.fr's extract polygon, or the country
boundary for the countries osm.fr has no extract of: `azerbaijan`, `bangladesh`, `iran`, `iraq`, `jordan`, `kazakhstan`, `kyrgyzstan`, `mongolia`, `nepal`, `north-korea`, `pakistan`, `south-korea`, `sri-lanka`, `syria`, `taiwan`, `tajikistan`, `thailand`, `turkmenistan`, `uzbekistan`, `vietnam`, `yemen`); the schedule gate
re-cuts every 35 days when the extract is newer, and every build rolls the regions forward with
the planet's hourly diffs. `israel-and-palestine` is one region; Georgia and Cyprus are in the
Europe repo; Russia is not included yet.

## Licence

The map data is © OpenStreetMap contributors, available under the Open Database License (ODbL
1.0); see [`LICENSE-DATA`](LICENSE-DATA).
