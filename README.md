# Swedish Women's Suffrage Petitioners, 1913–14

This repository contains transcribed and harmonized data from the nationwide Swedish petition for women's political suffrage and eligibility for office in 1913–14.

In September 1921, Sweden held its first parliamentary election in which women and men could both vote and stand for office. The reform followed a long political campaign led by the National Association for Women's Suffrage in Sweden (NAWS; *Landsföreningen för kvinnans politiska rösträtt*), which coordinated local suffrage associations across the country. In 1913, NAWS launched a mass petition in which Swedish women demanded political suffrage. Through extensive organizing, the association submitted about 350,000 signatures to the Swedish Parliament in 1914, equivalent to roughly 18 percent of women aged 18 or older in Sweden at the time.

The source material was digitized through *I demokratins namn: kvinnorna som krävde rösträtt* on FromThePage, using scanned archival volumes from the [National Archives of Sweden](https://riksarkivet.se/en). The transcriptions come from an ongoing citizen-science project launched in 2022 by Monir Bounadi and Mattias Folkestad, the authors of this harmonized data release, together with [Karl-Magnus Johansson](https://sv.wikipedia.org/wiki/Karl-Magnus_Johansson) at the [National Archives of Sweden](https://riksarkivet.se/en). About 370 contributors have participated to date. This release is based on the first finalized set of completed transcriptions. The [source images and collaborative transcriptions are available here](https://fromthepage.com/riksarkivet/i-demokratins-namn).

Version 0.2 contains 18,733 petition lists and 350,092 petitioners after removing reviewed duplicate scans, blank source pages, and crossed-out or non-person entries.

Version 0.2 revises the occupational coding. See the version history below.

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
  version = {0.2}
}
```

## Data features

- Covers roughly 350,000 signatures, about 18 percent of women aged over 18 in Sweden at the time.
- Provides petition-list and petitioner-level files linked by `image_id`.
- Retains cleaned transcriptions alongside harmonized research variables.
- Includes harmonized counties, historical localities, and coordinates.
- Harmonizes contributions in Swedish kronor (SEK).
- Infers IPUMS-style marital status from titles.
- Classifies occupations using SwedPop HISCO codes inferred from transcribed titles and occupations, with OccCANINE used for occupational strings the rules leave unclassified.

## Data construction

The data were built from a June 17, 2026 export of completed FromThePage transcriptions, with later manual review of selected pages. The construction has four main steps:

1. Combine and clean the FromThePage CSV exports.
2. Preserve all transcribed fields after Unicode normalization and whitespace trimming.
3. Harmonize counties, localities, name counts, contributions, titles, occupations, marital status, and coordinates.
4. Classify occupations with the SwedPop HISCO coding scheme using both transcribed titles and occupations. Occupational strings that the rules leave unclassified are coded with OccCANINE ([Dahl, Johansen and Vedel 2024](https://arxiv.org/abs/2402.13604)) when the model probability is at least 0.95 and the code passed a manual review.

Transcribed titles and occupations were matched to a SwedPop code-list workbook supplied to the authors. The workbook is not redistributed here. The public SwedPop documentation used for coding is included unchanged in `documentation/hisco/`.

Key measurement notes:

- The petition was intended for women only, and only women aged 18 or older were eligible to sign.
- `entry_id` identifies a petitioner entry in this release. It is not a cross-list person identifier: a woman could sign more than one list, even though canvassers tried to remove duplicate signatures.
- `name_count` is a reviewed list-level count and need not equal the number of petitioner entries in `individuals.csv`.
- Coordinates refer to the locality heading on the petition list, not to individual street addresses.
- Blank individual contribution fields are coded as zero. Ambiguous, crossed-out, or non-currency contribution entries are left missing.
- Some petition lists record öre amounts in the kronor field. These are retained as transcribed and flagged in `contribution_kronor_field_interpreted_as_ore`; a small number of other source-reviewed contribution cases are flagged in `contribution_source`.
- `total_contribution_sek` uses the transcribed list total when available; otherwise it uses the sum of individual contributions when that sum is positive.
- HISCO code `99999` denotes an unclear occupation following SwedPop. Code `-1` denotes no recorded current occupation.
- Students and apprentices (for example seminary or nursing students) and former occupations marked "f.d." are not current occupations and receive code `-1`.
- `hisco_method` records whether the HISCO code comes from the rule-based SwedPop mapping (`rules`) or from OccCANINE (`occcanine`). `hisco_occcanine_code` and `hisco_occcanine_prob` give the OccCANINE prediction for comparison.

## Getting started

Download the repository and use the two CSV files in `data/`:

| File | Unit of observation | Observations |
|---|---|---:|
| `data/lists.csv` | Petition list | 18,733 |
| `data/individuals.csv` | Petitioner | 350,092 |

The files merge many-to-one using `image_id`.

Important variables in `lists.csv` include:

- `image_id`: petition-list identifier and merge key.
- `source_url`: link to the source image and transcription.
- `county`, `place`: harmonized county and locality.
- `name_count`: harmonized list-level count of names.
- `total_contribution_sek`: harmonized list contribution in SEK.
- `total_contribution_source`: source of the harmonized list contribution.
- `place_latitude`, `place_longitude`: locality coordinates.

Important variables in `individuals.csv` include:

- `entry_id`: petitioner-entry identifier in this release.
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
individuals = pd.read_csv("data/individuals.csv")

data = individuals.merge(lists, on="image_id", how="left", validate="many_to_one")
```

</details>

<details>
<summary>R</summary>

```r
lists <- read.csv("data/lists.csv", fileEncoding = "UTF-8")
individuals <- read.csv("data/individuals.csv", fileEncoding = "UTF-8")

data <- merge(individuals, lists, by = "image_id", all.x = TRUE, sort = FALSE)
```

</details>

<details>
<summary>Stata</summary>

```stata
import delimited "data/lists.csv", clear varnames(1) encoding("utf-8")
isid image_id
tempfile lists
save `lists'

import delimited "data/individuals.csv", clear varnames(1) encoding("utf-8")
isid entry_id
merge m:1 image_id using `lists', keep(master match) nogen
```

</details>

## License

The data are released under the CC0 1.0 Universal public-domain dedication. Scientific citation is appreciated.

The bundled SwedPop PDF is third-party documentation included unchanged for reproducibility. It remains attributable to SwedPop/CEDAR and its named author.

## Image credits

Image source: [Folkestad, Mattias. *Power and Politics: Essays in Applied Microeconomics*. Doctoral thesis, Stockholm University, 2026](https://urn.kb.se/resolve?urn=urn:nbn:se:su:diva-253369).

The reproduction is from Eva Andén's collection A 67:6, KvinnSam, Göteborgs universitetsbibliotek. It shows Stockholm during the Sixth Conference of the International Woman Suffrage Alliance, 12–17 June 1911. The superimposed signatures are from the 1913–14 mass petition and were written by women in the image: Märta Tamm, Lydia Mattsson, Beth Hennings, Elin Odencrantz, Karin Pettersson, Alfhild Lamm, Barbro Wästberg, Elin Svanström, Eva Andén, Emmy Helander, Ida Fischer, and Maja Cronquist.

## Version history

### Version 0.2

Revised occupational coding in `individuals.csv`. `lists.csv` is unchanged.

- Gymnastikdirektör is coded as a gymnastics teacher (13290) instead of a catering manager (149 entries).
- Seminarieadjunkt is coded as a teacher (13200) instead of a minister of religion (6 entries).
- Students and apprentices, wives' titles ("-hustru") and former occupations ("f.d.") receive `-1` (321 entries).
- OccCANINE codes 136 entries that the rules left unclassified.
- New variables `hisco_method`, `hisco_occcanine_code` and `hisco_occcanine_prob`.
- Rows are sorted by `image_id` and `row_number`.

In total, 612 entries change HISCO code. Entries coded as teachers (HISCO 13xxx) increase from 9,434 to 9,599.

### Version 0.1

Initial public release from the June 17, 2026 FromThePage export.
