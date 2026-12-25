# Coordinates

Each woman is placed at the address she wrote. The place in the heading of the list helps to choose between places with the same name, and replaces the address only if she wrote none. No address was placed by hand.

## Method

1. **Spelling.** Spelling from before 1906 is modernized. A name that does not exist is read as the only name in the same town or parish that differs by one letter.
2. **Streets.** We look in the town that she wrote, or else in the town of the list. In Stockholm, the address calendar of 1914 gives the block of each house number. Elsewhere we use the same number on the street today, or the nearest one. If the street has no numbers on the map, the point is its middle. 156 streets that no longer exist were found in local histories.
3. **Farms and villages.** We look in the parish of the list, then in the parishes around it, then in those around them. The first with the name decides, unless the census of 1910 shows that people lived at the name only in another. If she wrote a parish or a post office, we start there instead.
4. **Far from the list.** We accept a parish farther away if other names on the sheet point to it, or if only one parish has the name.
5. **Several places in the heading**, such as "Borgsjö socken, Ånge". A woman who wrote one of them is placed there.
6. **Parish, checked with the census of 1910.** In towns, it is the parish where most of the 20 nearest women lived in 1910. A village is moved if its women are recorded in another parish. These women have `parish_from` equal to `census`, so do not use their parish to test a link to that census.
7. **Abroad.** A foreign address needs a town together with a street, district or country, unless the list itself is from abroad (`country`).
8. **One address, one point.** The same address on lists from the same place has the same point.
9. **Areas.** If we know only the parish or the town, `area_code` points to its borders. The point is then a best guess.

## Precision

| `precision` | Meaning | Signatories | Percent | Only an area |
|---|---|---:|---:|---:|
| `house` | The same house number | 60,045 | 17.1 | 0 |
| `street` | The street, not the exact house | 46,960 | 13.4 | 0 |
| `place` | Village, farm or town | 178,773 | 51.0 | 60,953 |
| `town` | Street or block not found | 24,141 | 6.9 | 24,080 |
| `parish` | Farm not found | 16,810 | 4.8 | 16,810 |
| `list` | No address, place of the list | 13,105 | 3.7 | 13,096 |
| `none` | Not located | 10,366 | 3.0 | |

## Accuracy

- **Farms and villages.** About 94 percent are in the right parish (95 percent confidence interval: 92 to 96), 98 percent if it is the parish of the list and 81 percent if it is another. We tested this on 9,858 women who wrote both a farm and its parish, with the parish hidden.
- **Streets.** We compared the points with where women with rare names lived in the census of 1910. In Stockholm, 41 percent lived within 100 meters, and in other towns where the census gives the block, 43 percent. Many had moved in the three years between, so 100 percent is out of reach. By chance it would be about 1 percent in Stockholm.
- **Parishes in towns.** 71 percent of the women with a street or house lived in the parish we give.
- **Only the parish known.** 57 percent lived within 1 km of the point.

House numbers outside Stockholm are those of today, and some streets have been renumbered. In towns with several parishes, the parish is uncertain if `precision` is `town` or `list`.

## Columns of `data/geocoding.csv`

| Column | Meaning |
|---|---|
| `entry_id` | Signature, as in `individuals.csv` |
| `latitude`, `longitude` | WGS 84 |
| `precision` | See above |
| `basis` | `address`, `address_is_list_place` (she wrote the place in the heading), `list` or `none` |
| `parish_1914`, `parish_1914_code` | Parish of 1914, with the code of the National Archives |
| `parish_from` | `map` or `census` (rule 6) |
| `area`, `area_code` | `parish` or `town` if only that is known, and its code in `areas_1914.geojson` |
| `country` | Country today |
| `matched_name`, `point_source` | Name in the source, and the source |
| `distance_to_list_km` | Distance to the place in the heading |
| `ambiguous` | 1 if several places fit about equally well |
| `located_in_v1` | 1 for 208 lines located with a simpler look-up |

`data/areas_1914.geojson` has all parishes of 1914 and the 14 towns with several parishes. The borders come from the National Archives through histmaps, with some corrections, and are simplified to about 60 meters. Around towns they can be those of a later year.

## Sources

| `point_source` | Signatories |
|---|---:|
| OpenStreetMap | 75,890 |
| Statistics Sweden, urban areas | 74,586 |
| SwedPop Parish Register 2.0 | 57,322 |
| Stockholm 1914: address calendar of 1914, city map of 1913, street lines from OpenStreetMap | 42,800 |
| TORA, National Archives of Sweden | 34,511 |
| Wikidata | 29,251 |
| GeoNames | 22,195 |
| Census of 1910, places that no gazetteer has | 1,443 |
| Ortnamnsregistret, Institute for Language and Folklore | 1,080 |
| Rosenberg's geographical dictionary, 1882–83 | 305 |
| Parish map of 1914 | 237 |
| Project: worked out by us, mostly for a farm named like its parish | 214 |

## Coordinates of lists

`lists.csv` has a point for the place in the heading of 18,716 of 18,735 lists. `geocode_method` says how it was found:

| `geocode_method` | Meaning |
|---|---|
| `swedpop_gazetteer` | SwedPop |
| `open_gazetteer`, `nearest_named_place` | Open source with the same name near the point of version 0.2, or the nearest named place |
| `corrected` | The old point was wrong |
| `other_information_on_list` | The heading is empty, and the addresses gave the place |
| `heading_part` | One of several places in the heading |
| `moved_by_census_1910` | Moved with its village (rule 6) |
