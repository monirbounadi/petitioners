# Swedish Women's Suffrage Petitioners, 1913–14

This repository contains transcribed and harmonized data from the nationwide Swedish petition for women's political suffrage and eligibility for office in 1913–14.

In September 1921, Sweden held its first parliamentary election in which women and men could both vote and stand for office. The reform followed a long political campaign led by the National Association for Women's Suffrage in Sweden (NAWS; *Landsföreningen för kvinnans politiska rösträtt*), which coordinated local suffrage associations across the country. In 1913, NAWS launched a mass petition in which Swedish women demanded political suffrage. Through extensive organizing, the association submitted about 350,000 signatures to the Swedish Parliament in 1914, equivalent to roughly 18 percent of women aged 18 or older in Sweden at the time.

The source material was digitized through *I demokratins namn: kvinnorna som krävde rösträtt* on FromThePage, using scanned archival volumes from the [National Archives of Sweden](https://riksarkivet.se/en). The transcriptions come from a citizen-science project launched in 2022 by Monir Bounadi and Mattias Folkestad, the authors of this harmonized data release, together with [Karl-Magnus Johansson](https://sv.wikipedia.org/wiki/Karl-Magnus_Johansson) at the [National Archives of Sweden](https://riksarkivet.se/en). About 370 contributors have participated. This release is based on the completed transcriptions as they stood on 25 December 2026. The [source images and collaborative transcriptions are available here](https://fromthepage.com/riksarkivet/i-demokratins-namn).

Version 1.0 covers the whole petition, with 18,735 lists and 350,200 lines, of which 349,989 have a name. Since the volunteers have finished their work, we expect this to be the last large update. Compared with earlier versions, we have filled the cells that volunteers left empty where the handwriting allows it, geocoded the address that each woman wrote, and compared the number of names in each county with the figures that the suffrage association published in 1914.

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
  version = {1.0.1}
}
```

## Data features

- Covers roughly 350,000 signatures, about 18 percent of women aged over 18 in Sweden at the time.
- Provides petition-list and petitioner-level files linked by `image_id`.
- Retains cleaned transcriptions alongside harmonized research variables.
- Includes harmonized counties, historical localities, and coordinates for lists and signatories.
- Harmonizes contributions in Swedish kronor (SEK).
- Infers IPUMS-style marital status from titles.
- Classifies occupations using SwedPop HISCO codes inferred from transcribed titles and occupations, with OccCANINE used for occupational strings the rules leave unclassified.
- Says for every name, title, occupation and address whether it was read by people or by AI.
- Includes a one-file version in the manner of IPUMS, with numeric codes, labels and quality flags.

## Transcription and AI

About 370 volunteers read the names in this dataset. In 6,037 cells, out of about 1.7 million, they had left the cell empty or added a question mark, and for these cells only we asked AI models for a reading. We never overwrite what a volunteer wrote. The original text is in the columns ending in `_transcribed`, while `first_name`, `last_name`, `title`, `occupation` and `address` combine it with the AI readings that we accepted. Each of these five columns has a flag, for example `first_name_flag`, that tells who read the value:

| Read by | Flags | First name | Last name | Title | Occupation | Address |
|---|---|---:|---:|---:|---:|---:|
| Volunteers only | 0 | 348,179 | 348,041 | 295,802 | 80,846 | 336,459 |
| Volunteers, who were in doubt; AI read it afterwards, their text kept | 1, 2, 10, 11 | 1,077 | 1,482 | 87 | 247 | 1,155 |
| Volunteers in part, AI filled in the rest | 3 | 60 | 20 | 0 | 0 | 0 |
| AI only | 4, 5, 6 | 251 | 316 | 70 | 19 | 85 |
| No value: nothing on the list, or nobody can read it | 7, 8, 9 | 633 | 341 | 54,241 | 269,088 | 12,501 |

Researchers who prefer names read by people only can keep the 349,677 lines with `ai_name_used == 0`. The 81 lines with `added_by_ai == 1` are women who appear on a list but whom no volunteer had entered.

To learn how often the models are right, we hid names that volunteers had already read. When the two models gave the same answer, they were right in 86 of 89 ordinary cases and in 43 of 50 cases that volunteers had first found difficult. When they gave different answers, the one we chose was right in about half of the cases, so names with flag 5 or 6 are best treated as suggestions. All flags, tests and models are described in [documentation/ai_readings.md](documentation/ai_readings.md). We have not trained any model on the petition.

## Comparison with the totals of 1914

In July 1914, two weeks after the petition was handed to parliament, the association published the number of names in each county. The total was 351,454. Our data have 349,989 names, which is 1,465 (0.4 percent) fewer, and in 20 of the 24 counties the difference is about 1 percent or less. The largest gap is in Stockholm, where the city and the county together lack 1,052 names compared with the published figure. We have not been able to explain it. Missing transcriptions are an unlikely reason, since the number of names is stated at the foot of each list, and these numbers sum to within 11 names of our totals in every county.

The comparison also led us to errors of our own. Two lists with 32 women had been dropped from earlier versions because we took them for duplicates, one woman had been left out by mistake, and 11 women had never been entered. They are now in the data. The figures for each county are in [documentation/county_check.md](documentation/county_check.md).

## Coordinates

The coordinates in `data/geocoding.csv` refer to the address that each woman wrote next to her name, which we could locate for 326,650 signatories (93.3 percent). Another 13,105 wrote no address, or one that cannot be read, and they are placed at the locality in the heading of their list. The variable `precision` tells what the point stands for:

| `precision` | Signatories | Percent |
|---|---:|---:|
| `house`: house number, Stockholm only | 34,812 | 9.9 |
| `street` | 69,609 | 19.9 |
| `place`: village, farm or town | 181,114 | 51.7 |
| `town`: the street or block is not on the map | 24,216 | 6.9 |
| `parish` | 16,899 | 4.8 |
| `list`: no address, place of the list | 13,105 | 3.7 |
| `none` | 10,445 | 3.0 |

Many Swedish place names occur in several parishes, which makes it easy to pick the wrong one. We estimate that about 94 percent of the farms and villages are placed in the right parish, with a 95 percent confidence interval of 92 to 96. The share is lower, 81 percent, among women whom we place in another parish than that of their list. For streets we have no such estimate. The method and the test are described in [documentation/geocoding.md](documentation/geocoding.md).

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
| `data/ai_readings.csv` | Cell read by AI | 6,037 |
| `data/county_check.csv` | County | 24 |

The IPUMS-style file is the easiest one to start with. Its variables are described in `ipums_style/codebook.md`, and their names follow IPUMS where IPUMS has the same variable. The file is not made or endorsed by IPUMS.

`lists.csv` and `individuals.csv` merge one-to-many using `image_id`. `individuals.csv` and `geocoding.csv` merge one-to-one using `entry_id`.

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

The data are released under CC0 1.0, with one exception: the coordinates. Some of them come from OpenStreetMap, whose license requires that a database built on it stays open. `data/geocoding.csv`, the coordinates in `data/lists.csv`, and the variables `PLACELAT`, `PLACELON`, `LAT`, `LON`, `GEOPREC`, `GEOBASIS`, `PARISH14` and `PARCODE` in the IPUMS-style file are therefore under the Open Database License (ODbL) 1.0. Papers, maps and tables made with them only need the attribution in [LICENSE-geocoding.md](LICENSE-geocoding.md).

The SwedPop PDF in `documentation/hisco/` is third-party documentation, included unchanged. It remains attributable to SwedPop/CEDAR and its named author.

## Image credits

Image source: [Folkestad, Mattias. *Power and Politics: Essays in Applied Microeconomics*. Doctoral thesis, Stockholm University, 2026](https://urn.kb.se/resolve?urn=urn:nbn:se:su:diva-253369).

The reproduction is from Eva Andén's collection A 67:6, KvinnSam, Göteborgs universitetsbibliotek. It shows Stockholm during the Sixth Conference of the International Woman Suffrage Alliance, 12–17 June 1911. The superimposed signatures are from the 1913–14 mass petition and were written by women in the image: Märta Tamm, Lydia Mattsson, Beth Hennings, Elin Odencrantz, Karin Pettersson, Alfhild Lamm, Barbro Wästberg, Elin Svanström, Eva Andén, Emmy Helander, Ida Fischer, and Maja Cronquist.

## Version history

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
