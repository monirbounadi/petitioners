# Swedish Women's Suffrage Petitioners, 1913–14

This repository contains transcribed and harmonized data from the nationwide Swedish petition for women's political suffrage and eligibility for office in 1913–14.

In September 1921, Sweden held its first parliamentary election in which women and men could both vote and stand for office. The reform followed a long political campaign led by the National Association for Women's Suffrage in Sweden (NAWS; *Landsföreningen för kvinnans politiska rösträtt*), which coordinated local suffrage associations across the country. In 1913, NAWS launched a mass petition in which Swedish women demanded political suffrage. Through extensive organizing, the association submitted about 350,000 signatures to the Swedish Parliament in 1914, equivalent to roughly 18 percent of women aged 18 or older in Sweden at the time.

The source material was digitized through *I demokratins namn: kvinnorna som krävde rösträtt* on FromThePage, using scanned archival volumes from the [National Archives of Sweden](https://riksarkivet.se/en). The transcriptions come from a citizen-science project launched in 2022 by Monir Bounadi and Mattias Folkestad, the authors of this harmonized data release, together with [Karl-Magnus Johansson](https://sv.wikipedia.org/wiki/Karl-Magnus_Johansson) at the [National Archives of Sweden](https://riksarkivet.se/en). About 370 contributors have participated. This release is based on the completed transcriptions as they stood on 25 December 2026. The [source images and collaborative transcriptions are available here](https://fromthepage.com/riksarkivet/i-demokratins-namn).

The data cover the whole petition, with 18,735 lists and 350,200 lines, of which 349,973 have a name. Since the volunteers have finished their work, we expect this to be the last large update. Compared with earlier versions, we have filled the cells that volunteers left empty where the handwriting allows it, geocoded the address that each woman wrote, and compared the number of names in each county with the figures that the suffrage association published in 1914. Version 1.0.2 improves the coordinates, reviews the least certain AI readings and corrects a few lines that were not women. Versions 1.0.3 and 1.0.4 correct the marital status of 4,895 women. Since version 1.0.4, the same address on lists from the same place always has the same point, and where we know only the parish or the town of a woman, the data say so and give its borders.

You can search the petition by name, address, place and occupation, with a map, at [monirbounadi.com/petitioners](https://www.monirbounadi.com/petitioners/). The search page shows the same version as the files here.

<p align="center">
  <img src="assets/suffrage-petitioners-cover.png" alt="Swedish suffragists at the Sixth Conference of the International Woman Suffrage Alliance, Stockholm, 1911" width="720">
</p>

<p align="center"><em>Swedish suffragists in 1911, with their 1913–14 petition signatures superimposed</em></p>

## Citation

If you use this data, please cite:

```bibtex
@dataset{bounadi_folkestad_2026_suffrage,
  title   = {Swedish Women's Suffrage Petitioners, 1913–14},
  author  = {Bounadi, Monir and Folkestad, Mattias},
  year    = {2026},
  version = {1.0.4}
}
```

## Data features

- Covers roughly 350,000 signatures, about 18 percent of women aged over 18 in Sweden at the time.
- Provides petition-list and petitioner-level files linked by `image_id`.
- Retains cleaned transcriptions alongside harmonized research variables.
- Includes harmonized counties, historical localities, and coordinates for lists and signatories.
- Harmonizes contributions in Swedish kronor (SEK).
- Infers IPUMS-style marital status from titles, and from occupations that state it.
- Classifies occupations using SwedPop HISCO codes inferred from transcribed titles and occupations, with OccCANINE used for occupational strings the rules leave unclassified.
- Says for every name, title, occupation and address whether it was read by people or by AI.
- Includes a one-file version in the manner of IPUMS, with numeric codes, labels and quality flags.

## Transcription and AI

About 370 volunteers read the names in this dataset. In 6,037 cells, out of about 1.7 million, they had left the cell empty or added a question mark, and for these cells only we asked AI models for a reading. We never overwrite what a volunteer wrote. The original text is in the columns ending in `_transcribed`, while `first_name`, `last_name`, `title`, `occupation` and `address` combine it with the AI readings that we accepted. Each of these five columns has a flag, for example `first_name_flag`, that tells who read the value:

| Read by | Flags | First name | Last name | Title | Occupation | Address |
|---|---|---:|---:|---:|---:|---:|
| Volunteers only | 0 | 348,168 | 348,034 | 295,802 | 80,846 | 336,459 |
| Volunteers, who were in doubt; AI read it afterwards, their text kept | 1, 2, 10, 11 | 1,079 | 1,482 | 87 | 247 | 1,155 |
| Volunteers in part, AI filled in the rest | 3 | 61 | 21 | 0 | 0 | 0 |
| AI only | 4, 5, 6 | 247 | 316 | 70 | 19 | 85 |
| No value: nothing on the list, or nobody can read it | 7, 8, 9 | 645 | 347 | 54,241 | 269,088 | 12,501 |

Researchers who prefer names read by people only can keep the 349,679 lines with `ai_name_used == 0`. The 81 lines with `added_by_ai == 1` are women who appear on a list but whom no volunteer had entered.

To learn how often the models are right, we hid names that volunteers had already read. When the two models gave the same answer, they were right in 86 of 89 ordinary cases and in 43 of 50 cases that volunteers had first found difficult. When they gave different answers, the one we chose was right in about half of the cases. For version 1.0.2 we therefore had these names read a third time, without the earlier readings at hand. Names that the third reading confirmed moved up one flag, and 19 were changed. Those that still have flag 5 or 6 are best treated as suggestions. All flags, tests and models are described in [documentation/ai_readings.md](documentation/ai_readings.md). We have not trained any model on the petition.

## Comparison with the totals of 1914

On 1 August 1914, a month after the petition was handed to parliament, the association published the number of names in each county. The total was 351,454. Our data have 349,973 names, which is 1,481 (0.4 percent) fewer, and in 20 of the 24 counties the difference is about 1 percent or less. The largest gap is in Stockholm, where the city and the county together lack 1,054 names compared with the published figure. We have looked for the reason and not found it. Missing transcriptions are an unlikely one, since the number of names is stated at the foot of each list, and these numbers sum to within 10 names of our totals in every county.

The comparison also led us to errors of our own. Two lists with 32 women had been dropped from earlier versions because we took them for duplicates, one woman had been left out by mistake, and 11 women had never been entered. They are now in the data. Version 1.0.2 removes 16 lines from the count, because they held a remark, a pair of initials or half of a name, and not a woman of their own (`line_note`). The figures for each county are in [documentation/county_check.md](documentation/county_check.md).

## Coordinates

The coordinates in `data/geocoding.csv` refer to the address that each woman wrote next to her name, which we could locate for 326,729 signatories (93.3 percent). Another 13,105 wrote no address, or one that cannot be read, and they are placed at the locality in the heading of their list. The variable `precision` tells what the point stands for:

| `precision` | Signatories | Percent |
|---|---:|---:|
| `house`: house number | 60,045 | 17.1 |
| `street`: the street, but not the exact house | 46,960 | 13.4 |
| `place`: village, farm or town | 178,773 | 51.0 |
| `town`: the street or block is not on the map | 24,141 | 6.9 |
| `parish` | 16,810 | 4.8 |
| `list`: no address, place of the list | 13,105 | 3.7 |
| `none` | 10,366 | 3.0 |

Many Swedish place names occur in several parishes, which makes it easy to pick the wrong one. We estimate that about 94 percent of the farms and villages are placed in the right parish, with a 95 percent confidence interval of 92 to 96. The share is lower, 81 percent, among women whom we place in another parish than that of their list. Streets can be checked against the census of 1910, since many women still lived where they had lived three years before. In Malmö, Uppsala and three other towns where the census gives the block, 43 percent lived within 100 meters of our point, compared with 21 percent when we used the middle of the street, as in version 1.0. In Stockholm it is 41 percent. In towns with several parishes, 71 percent lived in the parish that we give. These shares can never reach 100 percent, since many women had moved.

Some women signed from abroad. Five lists came from Bremen, Dresden, England and Alexandria, with 70 names. Another 29 women gave an address abroad on lists in Sweden. The variable `country` tells them apart.

The method and the tests are described in [documentation/geocoding.md](documentation/geocoding.md).

## Data construction

The data were built from a June 17, 2026 export of completed FromThePage transcriptions, with later manual review of selected pages. Version 1.0 adds AI readings of what volunteers left empty or doubted, the addresses' coordinates, and the volunteers' corrections up to 25 December 2026. The construction has four main steps:

1. Combine and clean the FromThePage CSV exports.
2. Preserve all transcribed fields after Unicode normalization and whitespace trimming.
3. Harmonize counties, localities, name counts, contributions, titles, occupations, marital status, and coordinates.
4. Classify occupations with the SwedPop HISCO coding scheme using both transcribed titles and occupations. Occupational strings that the rules leave unclassified are coded with OccCANINE ([Dahl, Johansen and Vedel 2024](https://arxiv.org/abs/2402.13604)) when the model probability is at least 0.95 and the code passed a manual review.

Transcribed titles and occupations were matched to a SwedPop code-list workbook supplied to the authors. The workbook is not redistributed here. The public SwedPop documentation used for coding is included unchanged in `documentation/hisco/`.

Key measurement notes:

- The petition was intended for women only, and only women aged 18 or older were eligible to sign.
- `entry_id` identifies a petitioner entry in this release. It is not a cross-list person identifier: a woman could sign more than one list, even though canvassers tried to remove duplicate signatures.
- `name_count` is a reviewed list-level count and need not equal the number of petitioner entries in `individuals.csv`.
- Coordinates in `lists.csv` refer to the locality heading on the petition list. Coordinates in `geocoding.csv` refer to the address of the signatory.
- Blank individual contribution fields are coded as zero. Ambiguous, crossed-out, or non-currency contribution entries are left missing.
- Some petition lists record öre amounts in the kronor field. These are retained as transcribed and flagged in `contribution_kronor_field_interpreted_as_ore`; a small number of other source-reviewed contribution cases are flagged in `contribution_source`.
- `total_contribution_sek` uses the transcribed list total when available; otherwise it uses the sum of individual contributions when that sum is positive.
- HISCO code `99999` denotes an unclear occupation following SwedPop. Code `-1` denotes no recorded current occupation.
- Students and apprentices (for example seminary or nursing students) and former occupations marked "f.d." are not current occupations and receive code `-1`.
- `hisco_method` records whether the HISCO code comes from the rule-based SwedPop mapping (`rules`) or from OccCANINE (`occcanine`). `hisco_occcanine_code` and `hisco_occcanine_prob` give the OccCANINE prediction for comparison.

## Getting started

| File | Unit of observation | Observations |
|---|---|---:|
| `ipums_style/petition1913.csv`, `petition1913_dta.zip` (Stata) | Petitioner, list variables included | 350,200 |
| `data/individuals.csv` | Petitioner | 350,200 |
| `data/lists.csv` | Petition list | 18,735 |
| `data/geocoding.csv` | Petitioner | 350,200 |
| `data/areas_1914.geojson` | Parish or town of 1914, with its borders | 2,547 |
| `data/ai_readings.csv` | Cell read by AI | 6,037 |
| `data/county_check.csv` | County | 24 |

The IPUMS-style file is the easiest one to start with. Its variables are described in `ipums_style/codebook.md`, and their names follow IPUMS where IPUMS has the same variable. The file is not made or endorsed by IPUMS.

`lists.csv` and `individuals.csv` merge one-to-many using `image_id`. `individuals.csv` and `geocoding.csv` merge one-to-one using `entry_id`. `geocoding.csv` and `areas_1914.geojson` merge many-to-one using `area_code`.

Important variables in `lists.csv` include:

- `image_id`: petition-list identifier and merge key.
- `source_url`: link to the source image and transcription on FromThePage.
- `riksarkivet_url`: link to the source image at the National Archives of Sweden.
- `county`, `place`: harmonized county and locality.
- `name_count`: harmonized list-level count of names.
- `names_total`, `names_minus_count`: names in the data, and the difference from `name_count`.
- `count_note_ai`: what explains a difference, where the list was examined.
- `total_contribution_sek`: harmonized list contribution in SEK.
- `total_contribution_source`: source of the harmonized list contribution.
- `place_latitude`, `place_longitude`: locality coordinates.

Important variables in `individuals.csv` include:

- `entry_id`: petitioner-entry identifier in this release.
- `first_name`, `last_name`, `title`, `occupation`, `address`: the values to use, each with a flag (`first_name_flag` and so on).
- `added_by_ai`, `ai_name_used`, `ai_used`: the line, a name on it, or any value on it comes from AI.
- `line_on_list`: place of the line on the list, from the top.
- `crossed_out`: the name is crossed out on the list and left blank.
- `line_note`: why a line holds no woman of her own, or that her name takes two lines.
- `first_name_transcribed`, `last_name_transcribed`: names as transcribed.
- `title_transcribed`, `occupation_transcribed`, `address_transcribed`: source fields as transcribed.
- `title_harmonized`, `occupation_harmonized`: harmonized title and occupation strings.
- `marital_status`: IPUMS-style marital-status code (`1` single/never married, `2` married/in union, `3` separated/divorced/spouse absent, `4` widowed, `9` unknown/missing).
- `contribution_sek`: harmonized individual contribution in SEK.
- `contribution_source`: source of the harmonized individual contribution.
- `contribution_kronor_field_interpreted_as_ore`: equals 1 when a value transcribed in the kronor field is interpreted as öre after source review.
- `hisco_code`, `hisco_label`, `hisco_classification`: HISCO assignment.
- `hisco_method`: `rules` or `occcanine`.
- `hisco_occcanine_code`, `hisco_occcanine_prob`: OccCANINE prediction and model probability.

All files are UTF-8 encoded. Empty CSV cells represent missing values.

### Code examples

<details>
<summary>Python</summary>

```python
import pandas as pd

lists = pd.read_csv("data/lists.csv")
individuals = pd.read_csv("data/individuals.csv", low_memory=False)
places = pd.read_csv("data/geocoding.csv")

data = (individuals
        .merge(places, on="entry_id", validate="one_to_one")
        .merge(lists, on="image_id", validate="many_to_one"))
```

</details>

<details>
<summary>R</summary>

```r
lists <- read.csv("data/lists.csv", fileEncoding = "UTF-8")
individuals <- read.csv("data/individuals.csv", fileEncoding = "UTF-8")
places <- read.csv("data/geocoding.csv", fileEncoding = "UTF-8")

data <- merge(merge(individuals, places, by = "entry_id"), lists, by = "image_id")
```

</details>

<details>
<summary>Stata</summary>

```stata
* unzip petition1913_dta.zip first
use "ipums_style/petition1913.dta", clear

* names that only people have read, located at least to the village
keep if AINAME == 0 & inlist(GEOPREC, 1, 2, 3)
```

</details>

## License

The data are released under CC0 1.0, with one exception: the coordinates. Some of them come from OpenStreetMap, whose license requires that a database built on it stays open. `data/geocoding.csv`, the coordinates in `data/lists.csv`, and the variables `PLACELAT`, `PLACELON`, `LAT`, `LON`, `GEOPREC`, `GEOBASIS`, `PARISH14`, `PARCODE`, `PARFROM`, `COUNTRY`, `AREA` and `AREACODE` in the IPUMS-style file are therefore under the Open Database License (ODbL) 1.0. Papers, maps and tables made with them only need the attribution in [LICENSE-geocoding.md](LICENSE-geocoding.md).

The SwedPop PDF in `documentation/hisco/` is third-party documentation, included unchanged. It remains attributable to SwedPop/CEDAR and its named author.

## Image credits

Image source: [Folkestad, Mattias. *Power and Politics: Essays in Applied Microeconomics*. Doctoral thesis, Stockholm University, 2026](https://urn.kb.se/resolve?urn=urn:nbn:se:su:diva-253369).

The reproduction is from Eva Andén's collection A 67:6, KvinnSam, Göteborgs universitetsbibliotek. It shows Stockholm during the Sixth Conference of the International Woman Suffrage Alliance, 12–17 June 1911. The superimposed signatures are from the 1913–14 mass petition and were written by women in the image: Märta Tamm, Lydia Mattsson, Beth Hennings, Elin Odencrantz, Karin Pettersson, Alfhild Lamm, Barbro Wästberg, Elin Svanström, Eva Andén, Emmy Helander, Ida Fischer, and Maja Cronquist.

## Version history

### Version 1.0.4

- The same address on lists from the same place now has the same point. It could have several before, because the gazetteers disagree about where a village lies or because the house number was written as "7.b." and not "7 b". 9,648 women and 609 lists have another point. The median shift is 0.4 km.
- New columns `area` and `area_code` in `data/geocoding.csv`, `AREA` and `AREACODE` in `ipums_style/`, and a new file with borders, `data/areas_1914.geojson`. For 114,939 women we know only the parish or the town. The point is then a best guess, and the area is what we know.
- `marital_status` corrected for 3,860 women. The title *Fr.* had been read as *Fru* (Mrs). In the census of 1910, five in six of the women with this title were unmarried, so it is short for *Fröken* (Miss). 1,778 women are now coded as single, and `title_harmonized` is changed accordingly. 158 women with a title from their husband, such as *Doktorinna* or *Prostinna*, had no status and are now coded as married. 1,924 women who gave *Jungfru* as their occupation are now single, as those who gave it as their title already were.

### Version 1.0.3

- `marital_status` corrected for 1,035 women. 598 women with the title *Jungfru* had been coded as married, because the word contains *fru*. It was the title of an unmarried woman, often a maid, and they are now coded as single. The other 437 had no status although their title or occupation states one, such as *Arbetarhustru* (wife of a worker) or *Bondedotter* (daughter of a farmer).
- Only `marital_status` and `marital_status_label` in `data/individuals.csv` and `MARST` in `ipums_style/` differ from version 1.0.2.

### Version 1.0.2

- Better coordinates for 66,402 women. For 51,349 women outside Stockholm, the point now follows the house number, where earlier versions used the middle of the street. The same number is on the map for 25,012 of them. In Stockholm, 3,333 women now stand beside the block that the calendar of 1914 gives for their house. 2,248 women have moved more than 3 km, mostly because the earlier place was a namesake.
- The parish of 1914 has changed for 17,629 women, mostly in towns with several parishes. New column `parish_from`.
- New column `country`. 94 women signed from abroad.
- Streets that no longer exist now have `precision` equal to `street`. It used to be `place`.
- The names with flag 5 or 6 were read a third time. 19 names have changed, and the third reading is in `data/ai_readings.csv`.
- 16 lines no longer count as women, so the number of names is 349,973 instead of 349,989. New column `line_note`. No line was removed, and all `entry_id` are the same.
- Three lists from Stockholm were headed by Malmöhus county. `county` is now Stockholm.
- The table of 1914 is in no. 15 of the journal, not no. 14.

### Version 1.0.1

- Coordinates corrected for 1,582 women on 146 lists. If a list was headed by a small place and then a larger one, such as "Mårbacka, Sunne", version 1.0 could place them at the larger one. They are now at the place that they wrote. Only `data/geocoding.csv` and the coordinates in `ipums_style/` differ from version 1.0.

### Version 1.0

- Gaps and question marks in names, titles, occupations and addresses read by AI, with a flag for every field.
- 81 women added whom no volunteer had entered (`added_by_ai`).
- Two lists restored, `30002890_00881` (Göteborg, 24 women) and `30002890_00004` (Strömstad, 8 women). Earlier versions had taken them for duplicates. One woman restored on `30002907_00291`.
- Coordinates for every address that could be found.
- **The coordinates of lists have changed.** In versions 0.1 and 0.2, the points with `geocode_method` equal to `comparison_geocode` appear to come from Google Maps, whose terms do not allow them in an open dataset. We have replaced them with points from open sources. The median shift is 0.3 km. Please do not reuse the old ones.
- The volunteers' corrections up to 25 December 2026 (455 cells). `changed_since_v02` marks the lines and lists.
- 6 lines dropped where one woman had been entered twice (`30002888_00864-002`, `30002899_00471-016`, `30002910_00138-002`, `30002910_00138-004`, `30002892_00495-004`, `30002903_00432-011`). All other `entry_id` are the same as before.
- New files: `ipums_style/`, `geocoding.csv`, `ai_readings.csv` and `county_check.csv`.

### Version 0.2

Revised occupational coding in `individuals.csv`. `lists.csv` is unchanged. In total, 612 entries change HISCO code. Entries coded as teachers (HISCO 13xxx) increase from 9,434 to 9,599.

### Version 0.1

Initial public release from the June 17, 2026 FromThePage export.
