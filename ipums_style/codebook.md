# Codebook: petition1913

One line per signature on the Swedish women's suffrage petition of 1913–14. 350,200 lines, 45 variables. Version 1.0.4.

Names follow IPUMS where IPUMS has the same variable. The file is not made or endorsed by IPUMS. All codes are labelled in the Stata file.

## Variables

| Variable | Type | Filled | Meaning |
|---|---|---:|---|
| YEAR | number | 350,200 | Year of the petition |
| SERIAL | number | 350,200 | List: last three digits of the volume, then four digits for the image |
| PERNUM | number | 350,200 | Signature within the list. SERIAL and PERNUM identify a line |
| LINENUM | number | 350,200 | Line on the list, from the top |
| IMAGEID | text | 350,200 | `image_id` in lists.csv |
| ENTRYID | text | 350,200 | `entry_id` in individuals.csv |
| NUMPREC | number | 350,200 | Names on the list |
| NAMECNT | number | 350,200 | Number of names stated on the list, reviewed |
| COUNTY | number | 350,200 | County in the heading of the list |
| PLACE | text | 349,347 | Place in the heading of the list, harmonized |
| PLACELAT | number | 349,963 | Latitude of that place |
| PLACELON | number | 349,963 | Longitude of that place |
| NAMEFRST | text | 349,477 | First name |
| NAMELAST | text | 349,793 | Last name |
| TITLE | text | 295,917 | Title as written |
| TITLESTD | text | 296,027 | Title, harmonized |
| MARST | number | 350,200 | Marital status, from the title or an occupation that states it |
| OCCSTR | text | 81,061 | Occupation as written |
| OCCSTD | text | 79,101 | Occupation, harmonized |
| OCCHISCO | number | 350,200 | Occupation in HISCO. -1 no occupation, 99999 unclear, empty if no code was found |
| ADDRESS | text | 337,661 | Address as written |
| LAT | number | 339,834 | Latitude of the address (WGS 84) |
| LON | number | 339,834 | Longitude of the address (WGS 84) |
| GEOPREC | number | 350,200 | What the point stands for |
| GEOBASIS | number | 350,200 | What the point is based on |
| PARISH14 | text | 339,741 | Parish of 1914 |
| PARCODE | text | 339,741 | Its code in the National Archives |
| PARFROM | number | 350,200 | How the parish was found |
| COUNTRY | text | 339,837 | Country of the address, today |
| AREA | number | 350,200 | Whether only an area is known. The point is then a best guess |
| AREACODE | text | 114,939 | Its code in data/areas_1914.geojson |
| AGE | number | 648 | Age in years, where written |
| BIRTHYR | number | 5,325 | Year of birth, where written |
| CONTRIB | number | 350,188 | Contribution in Swedish kronor. An empty cell counts as 0 |
| CROSSED | number | 350,200 | The name is crossed out (0/1) |
| LINENOTE | text | 19 | Why a line holds no woman of her own, or that her name takes two lines |
| QNAMEFRST | number | 350,200 | Source of the first name |
| QNAMELAST | number | 350,200 | Source of the last name |
| QTITLE | number | 350,200 | Source of the title |
| QOCC | number | 350,200 | Source of the occupation |
| QADDRESS | number | 350,200 | Source of the address |
| QROW | number | 350,200 | Whole line read by AI (0/1) |
| QCODES | number | 350,200 | TITLESTD, MARST, OCCSTD or OCCHISCO rest on an AI reading (0/1) |
| AINAME | number | 350,200 | First or last name is from AI, wholly or in part (0/1) |
| AIUSED | number | 350,200 | Any value is from AI, wholly or in part (0/1) |

## Codes

The Q variables for names, title, occupation and address use the flags in [ai_readings.md](../documentation/ai_readings.md). `AINAME == 0` keeps names that come from volunteers only.

| Variable | Code | Label | Lines |
|---|---:|---|---:|
| MARST | 1 | Single/never married | 111,857 |
| MARST | 2 | Married/in union | 181,765 |
| MARST | 3 | Separated/divorced/spouse absent | 0 |
| MARST | 4 | Widowed | 3,918 |
| MARST | 9 | Unknown/missing | 52,660 |
| GEOPREC | 1 | House number | 60,045 |
| GEOPREC | 2 | Street, but not the exact house | 46,960 |
| GEOPREC | 3 | Village, farm or other named place | 178,773 |
| GEOPREC | 4 | Parish | 16,810 |
| GEOPREC | 5 | Town: street or block not found | 24,141 |
| GEOPREC | 6 | Place of the list, no address written | 13,105 |
| GEOPREC | 9 | Not located | 10,366 |
| GEOBASIS | 1 | Address | 224,538 |
| GEOBASIS | 2 | Address, same place as the heading of the list | 102,191 |
| GEOBASIS | 3 | Heading of the list | 13,105 |
| GEOBASIS | 9 | Not located | 10,366 |
| PARFROM | 1 | Map of parishes | 235,749 |
| PARFROM | 2 | Census of 1910 | 103,992 |
| PARFROM | 9 | Not located | 10,459 |
| AREA | 0 | No, the point is the address or as near as we know | 224,895 |
| AREA | 1 | Parish of 1914 | 97,960 |
| AREA | 2 | Town of 1914 with several parishes | 16,979 |
| AREA | 9 | Not located | 10,366 |
| QROW | 1 | Yes | 81 |
| QCODES | 1 | Yes | 79 |
| AINAME | 1 | Yes | 521 |
| AIUSED | 1 | Yes | 542 |
| CROSSED | 1 | Yes | 77 |

## COUNTY

Codes of Statistics Sweden before 1997. 2 is the City of Stockholm.

| Code | Label | Lines |
|---:|---|---:|
| 1 | Stockholms län | 13,073 |
| 2 | Stockholms överståthållarskap | 50,484 |
| 3 | Uppsala län | 7,836 |
| 4 | Södermanlands län | 10,837 |
| 5 | Östergötlands län | 12,925 |
| 6 | Jönköpings län | 15,954 |
| 7 | Kronobergs län | 5,219 |
| 8 | Kalmar län | 5,806 |
| 9 | Gotlands län | 1,238 |
| 10 | Blekinge län | 10,135 |
| 11 | Kristianstads län | 9,779 |
| 12 | Malmöhus län | 39,245 |
| 13 | Hallands län | 4,513 |
| 14 | Göteborgs och Bohus län | 32,538 |
| 15 | Älvsborgs län | 12,017 |
| 16 | Skaraborgs län | 7,956 |
| 17 | Värmlands län | 22,444 |
| 18 | Örebro län | 16,601 |
| 19 | Västmanlands län | 9,615 |
| 20 | Kopparbergs län | 13,548 |
| 21 | Gävleborgs län | 18,671 |
| 22 | Västernorrlands län | 11,319 |
| 23 | Jämtlands län | 6,878 |
| 24 | Västerbottens län | 3,885 |
| 25 | Norrbottens län | 7,427 |
| 90 | Stockholms stad och län | 204 |
| 97 | England | 30 |
| 98 | Tyskland | 23 |
