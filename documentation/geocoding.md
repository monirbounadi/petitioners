# How the signatories were placed on the map

Each woman wrote an address next to her name. We locate that address. The heading of the list also names a place, and we use it to choose between places with the same name. It replaces the address only if she wrote none.

The difficulty is that Swedish place names repeat. The national register of place names has a Lund in 384 parishes. We therefore find the parish first and the point second. The parishes and towns of 1914 define what is near, not a distance.

1. **Spelling.** We bring the spelling before the reform of 1906 into the modern form, so that Wexiö is Växjö. If a name does not exist in Sweden, and exactly one name in the same town or parish differs from it by one letter, we read it as that name. After this, names must agree exactly.
2. **Streets.** We look for the street in the town that she wrote, or else in the town of the list. In Stockholm, the address calendar of 1914 lists all properties by house number and says in which block they lie. If we have only the middle of the street, or if a house lands more than 200 meters from its block, we place it on the street beside the block. In other towns, we use the same number on the street today. If the number is not on the map, the point is between the nearest numbers on the same side, or at the nearest one. If the street has no numbers on the map, the point is its middle. We searched local histories for the 300 most common streets that a modern map lacks and settled 156. They stand at the street that runs there now.
3. **Farms and villages.** We look in the parish of the list, then in the parishes that border it, and then in those that border them. The first step at which we find the name decides, unless the census of 1910 shows that people lived at the name in another of these parishes and not in that one. If she also wrote a parish or a post office, we look around that instead.
4. **Addresses far from the list.** Some women signed away from home. We accept a parish farther away if the other names on the sheet point to it, or if only one parish has the name.
5. **The point.** It comes from a gazetteer. If no gazetteer has one, we know only the parish. The point is then that of the list, if it is in the parish, and otherwise the middle of the parish.
6. **Headings with several places.** Some lists are headed by several places, such as "Borgsjö socken, Ånge". A woman who wrote one of them is placed there: in the parish of the list, or in one that borders it. Two parishes away, we accept only the place that gave its parish the name.
7. **The parish in towns.** The maps of parishes are rough inside towns. For a street or house, we take the parish where most of the 20 nearest women lived in 1910, among those whom we find by name in the census. The women on her own list do not count.
8. **The parish of a village.** If the women of a village are found by name in another parish than ours in 1910, the village is moved there. We require at least three women with rare names in that parish, three times as many as in ours, and a quarter of all of them. This settles namesakes, and land that changed parish after 1914.
9. **Abroad.** Women on a list headed by a place abroad are placed in the town that they wrote, or in that of the heading. On Swedish lists we require a foreign town together with a street, a district or a country. Only "London" or "England" is not enough, unless the list is headed by a town, since many crofts have such names. These women have `ambiguous` equal to 1, and so have the women whom we place in London because their list is headed only "England". Women on the lists from abroad who wrote an address in Sweden are placed there. Points for foreign towns are from Wikidata, and if we know only the country there is no point.

10. **One address, one point.** Women who wrote the same address on lists from the same place get the same point. If the first nine rules gave them different ones, we take the most exact, then the one that most women have. Capitals, points and brackets do not count. In the same way, a house number has one point, and so has a place in a parish where the points of the gazetteers are within 3 km of each other.
11. **Areas.** Often we know only the parish or the town. It is so if no source has the farm or the street, if she wrote no address, and if she wrote only the name of the parish or the town: a woman who wrote "Mora" may have lived in the village by the church or anywhere in the parish. For these 114,939 women, `area_code` points to the borders in `data/areas_1914.geojson`. The area is the parish of 1914, or the whole town if it has several parishes. The point is our best guess within it. Use the area if you need to know how sure the location is.

Rules 7 and 8 use the census of 1910. Researchers who link the petition to that census should know this, since a part of the agreement in parish is then by construction. `parish_from` equal to `census` marks these women.

Rules 6 to 9 are new in version 1.0.2, and rules 10 and 11 in version 1.0.4. No address was placed by hand. If a rule was wrong, we changed the rule.

## The columns of `data/geocoding.csv`

| Column | Meaning |
|---|---|
| `entry_id` | The signature, as in `individuals.csv` |
| `latitude`, `longitude` | WGS 84 |
| `precision` | `house` (the same number), `street` (the street, but not the exact house: a number nearby, the right block, or the middle of the street), `place`, `town` (street or block not found), `parish`, `list` (no address), `none` |
| `basis` | `address`; `address_is_list_place`, if she wrote the same place as in the heading; `list`; `none` |
| `parish_1914`, `parish_1914_code` | Parish of 1914, with the code of the National Archives |
| `parish_from` | `map`, the parish around the point; `census`, the parish of the census of 1910 according to rule 7 or 8 |
| `area` | `parish` or `town` if we know only that she lived somewhere in it (rule 11). Empty if the point is that of her address, or if she could not be located or lived abroad |
| `area_code` | The area in `areas_1914.geojson`. For a parish it is `parish_1914_code` |
| `country` | Country today. Empty if the woman could not be located |
| `matched_name` | The name in the gazetteer or register |
| `point_source` | Where the point comes from, see below |
| `distance_to_list_km` | Distance to the place in the heading |
| `ambiguous` | 1 if several places fit about equally well |
| `located_in_v1` | 1 for 208 lines that were added or got another address late, and were placed with a simpler look-up in the same registers |

## The areas

`data/areas_1914.geojson` has 2,547 polygons: all parishes of 1914, and the 14 towns with several parishes. Each has `area_code`, `name`, `type` and `km2`. The borders come from the National Archives through histmaps, with corrections of our own, and are simplified to about 60 meters. Around towns they can be those of a later year, because the maps rarely follow land that a town took in before 1950.

| `precision` | An area | A point |
|---|---:|---:|
| `house` | 0 | 60,045 |
| `street` | 0 | 46,960 |
| `place` | 60,953 | 117,820 |
| `town` | 24,080 | 61 |
| `parish` | 16,810 | 0 |
| `list` | 13,096 | 9 |

Why keep a point at all? Of the women whom we find in the census of 1910, and of whom we know only the parish, 57 percent lived within 1 km of our point, which is mostly that of the list. Only 22 percent lived that near the middle of the parish.

## How good is it?

9,858 women wrote both a farm and its parish. We hid the parish and located them from the farm and the list alone. We found a place for 87 percent. Of these, 81 percent were in the parish that she wrote, and 96 percent in that parish or one that borders it.

She often wrote a post office in the next parish, so 81 percent is too low. Where the two parishes differ, the woman's name in the census of 1910 supports ours in 71 percent of the cases. Counting them as right, about 94 percent are in the right parish (95 percent confidence interval: 92 to 96). It is 98 percent if we place her in the parish of the list and 81 percent if we place her in another.

This test covers farms and villages. It gives only the parish, not how far the point is from the house.

For streets and for the new rules, we used the census of 1910. We looked for women whose names are so rare that there is only one or a few of them in the area, and compared our point with where they lived in 1910. Many had moved during the three years in between, so even perfect points would be far from 100 percent. What matters is the difference between the rows.

| Test | Women | Before | Now |
|---|---:|---:|---:|
| Stockholm, all women with a street: lives within 100 meters of our point | 5,909 | 39% | 41% |
| Stockholm, only those placed by their block (rule 2) | 413 | 19% | 44% |
| Towns outside Stockholm where the census gives the block, mostly Malmö and Uppsala, house number: lives within 100 meters of our point | 1,405 | 21% | 43% |
| Rule 6, women whose parish changed: lives in our parish | 341 | 20% | 49% |
| Rule 7, all women with a street or house: lives in our parish | 17,227 | 64.5% | 70.6% |
| Rule 7, only those whose parish changed | | 13% | 59% |
| Rule 8, women whose parish changed: lives in our parish | 609 | 22% | 59% |

"Before" is version 1.0.1. By chance, about 1 percent of the women in Stockholm would live within 100 meters. In Stockholm, both the petition and the census are placed with the calendar of 1914, so the test shows whether we have the right house. Where the houses stood was tested with corner houses, whose place is known: when we left them out one at a time, the median error was 28 meters, and 92 percent were within 100 meters. The women in the row for rule 8 had no part in the decision to move their village.

Three limits remain. First, in towns with several parishes, the parish is known only if the woman wrote a street that we found. If `precision` is `town` or `list`, the parish is that of the middle of the town. Second, in parishes formed after 1910, rule 7 cannot be used, and the parish is that of the map. Third, house numbers outside Stockholm are those of today. Some streets have been renumbered since 1914, which the test cannot separate from women who had moved.

10,366 signatories have no location. Most of them wrote the name of a house or farm that no source has near the list.

## Where the points come from

| `point_source` | Source | Signatories |
|---|---|---:|
| OpenStreetMap | OpenStreetMap: streets, and small places that the others lack | 75,890 |
| Statistics Sweden | Statistics Sweden, urban areas (tätorter) | 74,586 |
| SwedPop | SwedPop Parish Register 2.0, which gave the places of about half of the lists | 57,322 |
| Stockholm 1914 | Stockholm by house number: the address calendar of 1914 and the city map of 1913 (Stockholmskällan), with street lines from OpenStreetMap | 42,800 |
| TORA | TORA, National Archives of Sweden | 34,511 |
| Wikidata | Wikidata | 29,251 |
| GeoNames | GeoNames | 22,195 |
| Census 1910 | Places in the census of 1910 that no gazetteer has | 1,443 |
| Ortnamnsregistret | The place-name register of the Institute for Language and Folklore | 1,080 |
| Rosenberg | Rosenberg's geographical dictionary of 1882–83 | 305 |
| Parish map 1914 | Parish maps of the National Archives | 237 |
| Project | Worked out by us, mostly for a house or farm named like its parish | 214 |

## The points of the lists

`lists.csv` has a point for the place in the heading of 18,716 of 18,735 lists. In versions 0.1 and 0.2, 1,753 places had points that appear to come from Google Maps or were set by hand. We replaced them all with one rule. We take the open gazetteer point with the same name, or a part of it, within 3 km of the old one, or in the same parish within 10 km. If there is none, we take a name with almost the same spelling within 3 km. For 153 places we found neither, and there we use the nearest named place (`geocode_method` is `nearest_named_place`). The median shift is 0.3 km.

`geocode_method` says how the point of the list was found: `swedpop_gazetteer` (SwedPop, as before), `open_gazetteer` and `nearest_named_place` (the rule above), `corrected` (the old point was at a namesake or otherwise wrong), `other_information_on_list` (the heading is empty, and the addresses on the list gave the place), `heading_part` (rule 6: the heading names several places, and most women on the list wrote one of them), and `moved_by_census_1910` (rule 8).
