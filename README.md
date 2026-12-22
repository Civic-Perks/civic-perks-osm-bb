# Barbados — OpenStreetMap places and cities

The named places and the cities of **Barbados** (BB), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 6,035 places in 1 part(s) of this repository
- 815 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 280 transport stops and 21 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **6 towns** and 808 smaller settlements, 815 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bridgetown | city | 13.0978 | -59.6184 |
| Holetown | town | 13.1856 | -59.6373 |
| Oistins | town | 13.0632 | -59.5422 |
| Oistins | town | 13.0640 | -59.5422 |
| Six Cross Roads | town | 13.1178 | -59.4770 |
| Speightstown | town | 13.2495 | -59.6409 |
| Speightstown | town | 13.2500 | -59.6424 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
