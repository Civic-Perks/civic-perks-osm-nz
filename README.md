# New Zealand — OpenStreetMap places and cities

The named places and the cities of **New Zealand** (NZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 375,543 places in 29 part(s) of this repository
- 6,629 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **22 cities**, **201 towns** and 6,406 smaller settlements, 6,629 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Auckland | city | -36.8521 | 174.7632 |
| Christchurch | city | -43.5309 | 172.6364 |
| Dunedin | city | -45.8741 | 170.5036 |
| Gisborne | city | -38.6613 | 178.0206 |
| Hamilton | city | -37.7879 | 175.2818 |
| Hastings | city | -39.6418 | 176.8431 |
| Hibiscus Coast | city | -36.6095 | 174.7086 |
| Invercargill | city | -46.4119 | 168.3471 |
| Lower Hutt | city | -41.2126 | 174.9058 |
| Napier | city | -39.5123 | 176.8724 |
| Napier | city | -39.4902 | 176.9178 |
| Nelson | city | -41.2711 | 173.2837 |
| New Plymouth | city | -39.0580 | 174.0806 |
| Palmerston North | city | -40.3563 | 175.6112 |
| Porirua | city | -41.1354 | 174.8398 |
| Rotorua | city | -38.1361 | 176.2525 |
| Rotorua | city | -38.1329 | 176.2492 |
| Tauranga | city | -37.6830 | 176.1681 |
| Upper Hutt | city | -41.1241 | 175.0700 |
| Wellington | city | -41.2888 | 174.7772 |
| Whanganui | city | -39.9325 | 175.0519 |
| Whangārei | city | -35.7275 | 174.3194 |
| Ahipara | town | -35.1713 | 173.1534 |
| Alexandra | town | -45.2551 | 169.3922 |
| Amberley | town | -43.1513 | 172.7330 |
| Arrowtown | town | -44.9406 | 168.8351 |
| Ashburton | town | -43.9024 | 171.7503 |
| Ashhurst | town | -40.2893 | 175.7558 |
| Balclutha | town | -46.2378 | 169.7399 |
| Bay View | town | -39.4269 | 176.8640 |
| Bayfair | town | -37.6871 | 176.2104 |
| Bayfair | town | -37.6763 | 176.2223 |
| Beachlands | town | -36.8824 | 174.9972 |
| Bethlehem | town | -37.6959 | 176.1132 |
| Bethlehem | town | -37.6959 | 176.1132 |
| Blenheim | town | -41.5119 | 173.9546 |
| Bluff | town | -46.5988 | 168.3434 |
| Brighton | town | -45.9485 | 170.3304 |
| Brightwater | town | -41.3749 | 173.1066 |
| Bulls | town | -40.1745 | 175.3849 |
| Burnham | town | -43.6174 | 172.2987 |
| Cambridge | town | -37.8918 | 175.4691 |
| Carterton | town | -41.0243 | 175.5259 |
| Clarks Beach | town | -37.1369 | 174.7045 |
| Clive | town | -39.5828 | 176.9155 |
| Clyde | town | -45.1872 | 169.3167 |
| Coromandel | town | -36.7602 | 175.4973 |
| Cromwell | town | -45.0371 | 169.1973 |
| Dannevirke | town | -40.2074 | 176.0982 |
| Darfield | town | -43.4882 | 172.1087 |
| Dargaville | town | -35.9412 | 173.8686 |
| Diamond Harbour | town | -43.6272 | 172.7399 |
| Edgecumbe | town | -37.9764 | 176.8280 |
| Eltham | town | -39.4282 | 174.3048 |
| Featherston | town | -41.1168 | 175.3227 |
| Feilding | town | -40.2263 | 175.5644 |
| Flaxmere | town | -39.6251 | 176.7862 |
| Flaxmere | town | -39.6200 | 176.7897 |
| Foxton | town | -40.4730 | 175.2822 |
| Foxton Beach | town | -40.4614 | 175.2226 |

The other 163 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
