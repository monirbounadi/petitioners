# How the signatories were placed on the map

Each woman wrote an address next to her name. We locate that address. The heading of the list also names a place, and we use it to choose between places with the same name. It replaces the address only if she wrote none.

The difficulty is that Swedish place names repeat. The national register of place names has a Lund in 384 parishes. We therefore find the parish first and the point second. The parishes and towns of 1914 define what is near, not a distance.

1. **Spelling.** We bring the spelling before the reform of 1906 into the modern form, so that Wexiö is Växjö. If a name does not exist in Sweden, and exactly one name in the same town or parish differs from it by one letter, we read it as that name. After this, names must agree exactly.
2. **Streets.** We look for the street in the town that she wrote, or else in the town of the list. The point is the middle of the street. We searched local histories for the 300 most common streets that a modern map lacks and settled 156. In Stockholm, the address calendar of 1914 lists all properties by house number.
3. **Farms and villages.** We look in the parish of the list, then in the parishes that border it, and then in those that border them. The first step at which we find the name decides, unless the census of 1910 shows that people lived at the name in another of these parishes and not in that one. If she also wrote a parish or a post office, we look around that instead.
4. **Addresses far from the list.** Some women signed away from home. We accept a parish farther away if the other names on the sheet point to it, or if only one parish has the name.
5. **The point.** It comes from a gazetteer. If no gazetteer has one, we know only the parish. The point is then that of the list, if it is in the parish, and otherwise the middle of the parish.

Some lists are headed by a small place and then a larger one, such as "Mårbacka, Sunne". A woman who wrote the first of them is placed there, if a gazetteer has it within 10 km of the point of the list. This was corrected in version 1.0.1.

No address was placed by hand. If a rule was wrong, we changed the rule.

## The columns of `data/geocoding.csv`

| Column | Meaning |
|---|---|
| `entry_id` | The signature, as in `individuals.csv` |
| `latitude`, `longitude` | WGS 84 |
| `precision` | `house`, `street`, `place`, `town` (street or block not found), `parish`, `list` (no address), `none` |
| `basis` | `address`; `address_is_list_place`, if she wrote the same place as in the heading; `list`; `none` |
| `parish_1914`, `parish_1914_code` | Parish of 1914, with the code of the National Archives |
| `matched_name` | The name in the gazetteer or register |
| `point_source` | Where the point comes from, see below |
| `distance_to_list_km` | Distance to the place in the heading |
| `ambiguous` | 1 if several places fit about equally well |
| `located_in_v1` | 1 for 208 lines that were added or got another address late, and were placed with a simpler look-up in the same registers |

## How good is it?

9,858 women wrote both a farm and its parish. We hid the parish and located them from the farm and the list alone. We found a place for 87 percent. Of these, 81 percent were in the parish that she wrote, and 96 percent in that parish or one that borders it.

She often wrote a post office in the next parish, so 81 percent is too low. Where the two parishes differ, the woman's name in the census of 1910 supports ours in 71 percent of the cases. Counting them as right, about 94 percent are in the right parish (95 percent confidence interval: 92 to 96). It is 98 percent if we place her in the parish of the list and 81 percent if we place her in another.

The test covers farms and villages. It says nothing about streets and house numbers. It also gives only the parish, not how far the point is from the house.

10,445 signatories have no location. Most of them wrote the name of a house or farm that no source has near the list.

## Where the points come from

| `point_source` | Source | Signatories |
|---|---|---:|
| OpenStreetMap | OpenStreetMap: streets, and small places that the others lack | 76,034 |
| Statistics Sweden | Statistics Sweden, urban areas (tätorter) | 74,635 |
| SwedPop | SwedPop Parish Register 2.0, which gave the places of about half of the lists | 56,193 |
| Stockholm 1914 | Stockholm by house number: the address calendar of 1914 and the city map of 1913 (Stockholmskällan), with street lines from OpenStreetMap | 42,849 |
| TORA | TORA, National Archives of Sweden | 35,745 |
| Wikidata | Wikidata | 29,763 |
| GeoNames | GeoNames | 22,117 |
| Ortnamnsregistret | The place-name register of the Institute for Language and Folklore | 1,110 |
| Census 1910 | Places in the census of 1910 that no gazetteer has | 567 |
| Rosenberg | Rosenberg's geographical dictionary of 1882–83 | 305 |
| Parish map 1914 | Parish maps of the National Archives | 222 |
| Project | Worked out by us, mostly for a house or farm named like its parish | 215 |

## The points of the lists

`lists.csv` has a point for the place in the heading of 18,716 of 18,735 lists. In versions 0.1 and 0.2, 1,753 places had points that appear to come from Google Maps or were set by hand. We replaced them all with one rule. We take the open gazetteer point with the same name, or a part of it, within 3 km of the old one, or in the same parish within 10 km. If there is none, we take a name with almost the same spelling within 3 km. For 153 places we found neither, and there we use the nearest named place (`geocode_method` is `nearest_named_place`). The median shift is 0.3 km.

`geocode_method` says how the point of the list was found: `swedpop_gazetteer` (SwedPop, as before), `open_gazetteer` and `nearest_named_place` (the rule above), `corrected` (the old point was at a namesake or otherwise wrong), and `other_information_on_list` (the heading is empty, and the addresses on the list gave the place).
