# Swedish Women's Suffrage Petitioners, 1913–14

The signatures on the nationwide Swedish petition for women's suffrage and eligibility for office: 18,735 lists and 350,200 lines, of which 349,973 have a name. That equals roughly 18 percent of women aged 18 or older in Sweden.

Search by name, address, place or occupation, with a map: **[monirbounadi.com/petitioners](https://www.monirbounadi.com/petitioners/)**

<p align="center">
  <img src="assets/suffrage-petitioners-cover.png" alt="Swedish suffragists at the Sixth Conference of the International Woman Suffrage Alliance, Stockholm, 1911" width="720">
</p>

<p align="center"><em>Swedish suffragists in 1911, with their 1913–14 petition signatures superimposed</em></p>

## Background

The National Association for Women's Suffrage in Sweden (NAWS; *Landsföreningen för kvinnans politiska rösträtt*) launched the petition in 1913 and submitted it to Parliament in 1914. In September 1921, women could vote and stand for office in a Swedish parliamentary election for the first time.

About 370 volunteers transcribed the lists on [FromThePage](https://fromthepage.com/riksarkivet/i-demokratins-namn) from volumes at the [National Archives of Sweden](https://riksarkivet.se/en). Monir Bounadi, Mattias Folkestad and [Karl-Magnus Johansson](https://sv.wikipedia.org/wiki/Karl-Magnus_Johansson) (National Archives) launched the project in 2022. This release uses the transcriptions as of 25 December 2026.

## Files

| File | One row per | Rows |
|---|---|---:|
| `ipums_style/petition1913.csv`, `petition1913_dta.zip` (Stata) | Signature, list variables included | 350,200 |
| `data/individuals.csv` | Signature | 350,200 |
| `data/lists.csv` | List | 18,735 |
| `data/geocoding.csv` | Signature | 350,200 |
| `data/areas_1914.geojson` | Parish or town of 1914 | 2,547 |
| `data/ai_readings.csv` | Cell read by AI | 6,037 |
| `data/county_check.csv` | County | 24 |

The IPUMS-style file is the easiest to start with. See the [codebook](ipums_style/codebook.md). It is not made or endorsed by IPUMS.

The files in `data/` merge on `image_id` (lists), `entry_id` (signatures) and `area_code` (areas). They are UTF-8, and empty cells are missing values.

<details>
<summary>Code examples</summary>

```python
import pandas as pd

individuals = pd.read_csv("data/individuals.csv", low_memory=False)
data = (individuals
        .merge(pd.read_csv("data/geocoding.csv"), on="entry_id", validate="one_to_one")
        .merge(pd.read_csv("data/lists.csv"), on="image_id", validate="many_to_one"))
```

```r
individuals <- read.csv("data/individuals.csv", fileEncoding = "UTF-8")
places <- read.csv("data/geocoding.csv", fileEncoding = "UTF-8")
lists <- read.csv("data/lists.csv", fileEncoding = "UTF-8")
data <- merge(merge(individuals, places, by = "entry_id"), lists, by = "image_id")
```

```stata
* unzip petition1913_dta.zip first
use "ipums_style/petition1913.dta", clear
* names from volunteers only, located at least to the village
keep if AINAME == 0 & inlist(GEOPREC, 1, 2, 3)
```

</details>

## Main variables

| `individuals.csv` | |
|---|---|
| `first_name`, `last_name`, `title`, `occupation`, `address` | Values to use, each with a flag (`first_name_flag` and so on) |
| Columns ending in `_transcribed` | The volunteers' text |
| `marital_status` | 1 single, 2 married, 3 separated or divorced, 4 widowed, 9 unknown. Inferred from the title, or from an occupation that states it |
| `hisco_code`, `hisco_label` | Occupation in HISCO. −1 no current occupation, 99999 unclear |
| `title_harmonized`, `occupation_harmonized` | Spelling harmonized |
| `birth_year`, `age_years`, `contribution_sek` | Year of birth and age where written, and contribution in kronor |
| `ai_name_used`, `ai_used`, `added_by_ai` | A name, any value, or the whole line comes from AI |
| `line_on_list`, `crossed_out` | Position on the list, and names crossed out |
| `line_note` | Why a line holds no woman of her own, or that her name takes two lines |

| `lists.csv` | |
|---|---|
| `county`, `place` | From the heading of the list, harmonized |
| `place_latitude`, `place_longitude` | Coordinates of that place |
| `name_count` | Number of names stated on the list, reviewed |
| `names_total`, `names_minus_count`, `count_note_ai` | Names in the data, the difference, and what explains it |
| `total_contribution_sek` | The list's total, or the sum of the individual contributions |
| `source_url`, `riksarkivet_url` | The picture on FromThePage and at the National Archives |

## Notes

- `entry_id` is a signature, not a person. A woman could sign more than one list.
- Only women aged 18 or older were eligible to sign.
- An empty contribution counts as zero. Unclear, crossed-out and non-currency entries are missing. `contribution_kronor_field_interpreted_as_ore` marks öre written in the kronor field.
- Occupations follow the [SwedPop coding of HISCO](documentation/hisco/), based on both title and occupation. Strings that its rules leave out are coded with [OccCANINE](https://arxiv.org/abs/2402.13604) if the probability is at least 0.95 and the code passed a manual review (`hisco_method`). Students, apprentices and former occupations ("f.d.") have code −1.

## What AI has read

Volunteers read the petition. AI read only the 6,037 cells, of about 1.7 million, that they had left empty or marked with a question mark. Their own text is never overwritten.

| Read by | Flags | First name | Last name | Title | Occupation | Address |
|---|---|---:|---:|---:|---:|---:|
| Volunteers | 0 | 348,168 | 348,034 | 295,802 | 80,846 | 336,459 |
| Volunteers in doubt, then AI. Volunteers' text kept | 1, 2, 10, 11 | 1,079 | 1,482 | 87 | 247 | 1,155 |
| Volunteers in part, AI the rest | 3 | 61 | 21 | 0 | 0 | 0 |
| AI only | 4, 5, 6 | 247 | 316 | 70 | 19 | 85 |
| No value | 7, 8, 9 | 645 | 347 | 54,241 | 269,088 | 12,501 |

For names from volunteers only, keep the 349,679 lines with `ai_name_used == 0`. Treat names with flag 5 or 6 as suggestions. In tests they were right about half of the time, and those with flag 4 in 129 of 139 cases. No model was trained on the petition. See [ai_readings.md](documentation/ai_readings.md).

## Coordinates

326,729 signatories (93.3 percent) are located by the address they wrote and 13,105 by the place of their list. `precision` says whether the point is a house, street, place, town, parish or list. For 114,939 we know only the parish or town. The point is then a best guess, and `area_code` gives the borders.

About 94 percent of farms and villages are in the right parish (95 percent confidence interval: 92 to 96). If you link the petition to the census of 1910, note that some parishes were set with that census (`parish_from`). See [geocoding.md](documentation/geocoding.md).

## Comparison with 1914

NAWS published 351,454 names by county in August 1914. The data have 1,481 (0.4 percent) fewer, 1,054 of them in Stockholm. We have not found the reason. The numbers stated on the lists agree with the data to within 10 names in every county. See [county_check.md](documentation/county_check.md).

## Citation

```bibtex
@dataset{bounadi_folkestad_2026_suffrage,
  title   = {Swedish Women's Suffrage Petitioners, 1913–14},
  author  = {Bounadi, Monir and Folkestad, Mattias},
  year    = {2026},
  version = {1.0.4}
}
```

## License

CC0 1.0, except the coordinates, which are under the Open Database License (ODbL) 1.0 because some come from OpenStreetMap. Papers, maps and tables that use them need the attribution in [LICENSE-geocoding.md](LICENSE-geocoding.md). The SwedPop PDF belongs to SwedPop/CEDAR and its author.

## Versions

| Version | Date | Change |
|---|---|---|
| 1.0.4 | 25 Dec 2026 | One point per address, borders of parishes and towns, marital status corrected for 3,860 women |
| 1.0.3 | 25 Dec 2026 | Marital status corrected for 1,035 women |
| 1.0.2 | 25 Dec 2026 | House numbers, parishes in towns, women abroad, least certain AI names read again |
| 1.0.1 | 25 Dec 2026 | Coordinates corrected for 1,582 women |
| 1.0 | 25 Dec 2026 | Gaps read by AI, addresses located, counts compared with 1914 |
| 0.2 | 12 Oct 2026 | Occupational coding revised |
| 0.1 | 20 Jul 2026 | First release |

Details are in the [release notes](https://github.com/monirbounadi/petitioners/releases). Do not reuse the coordinates of lists from versions 0.1 and 0.2. Some appear to come from Google Maps, whose terms do not allow them in an open dataset.

## Image credits

[Folkestad, Mattias. *Power and Politics: Essays in Applied Microeconomics*. Doctoral thesis, Stockholm University, 2026](https://urn.kb.se/resolve?urn=urn:nbn:se:su:diva-253369). Reproduction from Eva Andén's collection A 67:6, KvinnSam, Göteborgs universitetsbibliotek. Stockholm, Sixth Conference of the International Woman Suffrage Alliance, 12–17 June 1911. The superimposed signatures were written by women in the image: Märta Tamm, Lydia Mattsson, Beth Hennings, Elin Odencrantz, Karin Pettersson, Alfhild Lamm, Barbro Wästberg, Elin Svanström, Eva Andén, Emmy Helander, Ida Fischer, and Maja Cronquist.
