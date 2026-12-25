# Codebook: petition1913

One line per signature on the Swedish women's suffrage petition of 1913-14. 350,200 lines, 45 variables. Version 1.0.4, December 2026.

The names of the variables follow IPUMS where IPUMS has the same variable (SERIAL, PERNUM, NAMEFRST, NAMELAST, MARST, OCCHISCO, AGE, BIRTHYR). The file is not made or endorsed by IPUMS.

**What AI has touched.** Each Q variable says where the value beside it comes from. `AINAME == 0` gives names read by people only. Codes 1 and 2 mean that a person read the name, marked doubt, and that AI read it afterwards; the value is still the person's.

| Variable | Type | Filled | Meaning |
|---|---|---:|---|
| YEAR | number | 350,200 | Year of the petition (signatures were collected in 1913 and 1914) |
| SERIAL | number | 350,200 | List number: last three digits of the archive volume, then four digits for the image |
| PERNUM | number | 350,200 | Number of the signature within the list; SERIAL and PERNUM together identify a line |
| LINENUM | number | 350,200 | Place of the line on the list, from the top |
| IMAGEID | text | 350,200 | Image of the list, links to lists.csv |
| ENTRYID | text | 350,200 | Signature, links to individuals.csv; the same as in versions 0.1 and 0.2 |
| NUMPREC | number | 350,200 | Signatures with a name on the list |
| NAMECNT | number | 350,200 | Number of names stated at the foot of the list ('Antal namn'), reviewed |
| COUNTY | number | 350,200 | County (län) in the heading of the list, numbers as used by Statistics Sweden before 1997; 2 is the City of Stockholm |
| PLACE | text | 349,347 | Place in the heading of the list, harmonized |
| PLACELAT | number | 349,963 | Latitude of the place in the heading |
| PLACELON | number | 349,963 | Longitude of the place in the heading |
| NAMEFRST | text | 349,477 | First name |
| NAMELAST | text | 349,793 | Last name |
| TITLE | text | 295,917 | Title as written (Fru, Fröken ...) |
| TITLESTD | text | 296,027 | Title, harmonized |
| MARST | number | 350,200 | Marital status inferred from the title, or from an occupation that states it, codes as in IPUMS International |
| OCCSTR | text | 81,061 | Occupation as written |
| OCCSTD | text | 79,101 | Occupation, harmonized |
| OCCHISCO | number | 350,200 | Occupation in HISCO, as coded by SwedPop; -1 no occupation recorded, 99999 unclear; empty if no code was found |
| ADDRESS | text | 337,661 | Address as written |
| LAT | number | 339,834 | Latitude of the address (WGS 84), open geocoding, licence ODbL |
| LON | number | 339,834 | Longitude of the address (WGS 84), open geocoding, licence ODbL |
| GEOPREC | number | 350,200 | What the point stands for |
| GEOBASIS | number | 350,200 | What the point is based on |
| PARISH14 | text | 339,741 | Parish of 1914 in which the point lies |
| PARCODE | text | 339,741 | Code of the parish of 1914 in the National Archives of Sweden |
| PARFROM | number | 350,200 | How the parish of 1914 was found |
| COUNTRY | text | 339,837 | Country of the address, today; empty if she could not be located |
| AREA | number | 350,200 | Whether the address is known only as an area; the point is then a best guess in it |
| AREACODE | text | 114,939 | Code of the area in data/areas_1914.geojson; empty if the address is a point |
| AGE | number | 648 | Age in years, where written |
| BIRTHYR | number | 5,325 | Year of birth, where written |
| CONTRIB | number | 350,188 | Contribution in Swedish kronor; an empty cell on the list counts as 0 |
| CROSSED | number | 350,200 | The name is crossed out on the list |
| LINENOTE | text | 19 | Why a line holds no woman of her own, or that her name takes two lines |
| QNAMEFRST | number | 350,200 | Where the first name comes from |
| QNAMELAST | number | 350,200 | Where the last name comes from |
| QTITLE | number | 350,200 | Where the title comes from |
| QOCC | number | 350,200 | Where the occupation comes from |
| QADDRESS | number | 350,200 | Where the address comes from |
| QROW | number | 350,200 | Whole line read by AI: the woman is on the list but volunteers did not transcribe her |
| QCODES | number | 350,200 | TITLESTD, MARST, OCCSTD and OCCHISCO rest on a title or occupation read by AI |
| AINAME | number | 350,200 | First or last name is from AI, wholly or in part (Q flag 3 to 6) |
| AIUSED | number | 350,200 | Any value on the line is from AI, wholly or in part |

## COUNTY

County (län) in the heading of the list, numbers as used by Statistics Sweden before 1997; 2 is the City of Stockholm.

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

## MARST

Marital status inferred from the title, or from an occupation that states it, codes as in IPUMS International.

| Code | Label | Lines |
|---:|---|---:|
| 1 | Single/never married | 111,857 |
| 2 | Married/in union | 181,765 |
| 3 | Separated/divorced/spouse absent | 0 |
| 4 | Widowed | 3,918 |
| 9 | Unknown/missing | 52,660 |

## GEOPREC

What the point stands for.

| Code | Label | Lines |
|---:|---|---:|
| 1 | House number | 60,045 |
| 2 | Street, but not the exact house | 46,960 |
| 3 | Village, farm or other named place | 178,773 |
| 4 | Parish | 16,810 |
| 5 | Town: street or block not found | 24,141 |
| 6 | Place in the heading of the list, because no address was written | 13,105 |
| 9 | Not located | 10,366 |

## GEOBASIS

What the point is based on.

| Code | Label | Lines |
|---:|---|---:|
| 1 | Address | 224,538 |
| 2 | Address, which is the same place as the heading of the list | 102,191 |
| 3 | Heading of the list | 13,105 |
| 9 | Not located | 10,366 |

## PARFROM

How the parish of 1914 was found.

| Code | Label | Lines |
|---:|---|---:|
| 1 | The map of parishes: the parish around the point | 235,749 |
| 2 | The census of 1910: the parish where most women with addresses nearby are recorded | 103,992 |
| 9 | Not located | 10,459 |

## AREA

Whether the address is known only as an area; the point is then a best guess in it.

| Code | Label | Lines |
|---:|---|---:|
| 0 | No, the point is the address or as near as we know | 224,895 |
| 1 | The parish of 1914 | 97,960 |
| 2 | The town of 1914, which has several parishes | 16,979 |
| 9 | Not located | 10,366 |

## CROSSED

The name is crossed out on the list.

| Code | Label | Lines |
|---:|---|---:|
| 0 | No | 350,123 |
| 1 | Yes | 77 |

## QNAMEFRST

Where the first name comes from.

| Code | Label | Lines |
|---:|---|---:|
| 0 | Volunteers, no doubt marked, not read by AI | 348,168 |
| 1 | Volunteers in doubt, then read by AI: same reading | 281 |
| 2 | Volunteers in doubt, then read by AI: other reading, volunteers' text kept | 708 |
| 3 | Volunteers read a part, then AI completed it | 61 |
| 4 | AI only, high certainty | 140 |
| 5 | AI only, medium certainty | 51 |
| 6 | AI only, low certainty | 56 |
| 7 | No value on the list: empty, or only a remark (checked by AI) | 441 |
| 8 | Unreadable, left empty (a weak AI suggestion may stand in ai_readings.csv) | 204 |
| 9 | Empty in the transcription, not read by AI | 0 |
| 10 | Volunteers in doubt, AI gave no usable reading, volunteers' text kept | 59 |
| 11 | Volunteers' text, moved from another column or line by AI | 31 |

## QNAMELAST

Where the last name comes from.

| Code | Label | Lines |
|---:|---|---:|
| 0 | Volunteers, no doubt marked, not read by AI | 348,034 |
| 1 | Volunteers in doubt, then read by AI: same reading | 338 |
| 2 | Volunteers in doubt, then read by AI: other reading, volunteers' text kept | 1,009 |
| 3 | Volunteers read a part, then AI completed it | 21 |
| 4 | AI only, high certainty | 171 |
| 5 | AI only, medium certainty | 53 |
| 6 | AI only, low certainty | 92 |
| 7 | No value on the list: empty, or only a remark (checked by AI) | 165 |
| 8 | Unreadable, left empty (a weak AI suggestion may stand in ai_readings.csv) | 165 |
| 9 | Empty in the transcription, not read by AI | 17 |
| 10 | Volunteers in doubt, AI gave no usable reading, volunteers' text kept | 65 |
| 11 | Volunteers' text, moved from another column or line by AI | 70 |

## QTITLE

Where the title comes from.

| Code | Label | Lines |
|---:|---|---:|
| 0 | Volunteers, no doubt marked, not read by AI | 295,802 |
| 1 | Volunteers in doubt, then read by AI: same reading | 27 |
| 2 | Volunteers in doubt, then read by AI: other reading, volunteers' text kept | 42 |
| 3 | Volunteers read a part, then AI completed it | 0 |
| 4 | AI only, high certainty | 47 |
| 5 | AI only, medium certainty | 14 |
| 6 | AI only, low certainty | 9 |
| 7 | No value on the list: empty, or only a remark (checked by AI) | 0 |
| 8 | Unreadable, left empty (a weak AI suggestion may stand in ai_readings.csv) | 31 |
| 9 | Empty in the transcription, not read by AI | 54,210 |
| 10 | Volunteers in doubt, AI gave no usable reading, volunteers' text kept | 14 |
| 11 | Volunteers' text, moved from another column or line by AI | 4 |

## QOCC

Where the occupation comes from.

| Code | Label | Lines |
|---:|---|---:|
| 0 | Volunteers, no doubt marked, not read by AI | 80,846 |
| 1 | Volunteers in doubt, then read by AI: same reading | 80 |
| 2 | Volunteers in doubt, then read by AI: other reading, volunteers' text kept | 104 |
| 3 | Volunteers read a part, then AI completed it | 0 |
| 4 | AI only, high certainty | 8 |
| 5 | AI only, medium certainty | 6 |
| 6 | AI only, low certainty | 5 |
| 7 | No value on the list: empty, or only a remark (checked by AI) | 0 |
| 8 | Unreadable, left empty (a weak AI suggestion may stand in ai_readings.csv) | 68 |
| 9 | Empty in the transcription, not read by AI | 269,020 |
| 10 | Volunteers in doubt, AI gave no usable reading, volunteers' text kept | 62 |
| 11 | Volunteers' text, moved from another column or line by AI | 1 |

## QADDRESS

Where the address comes from.

| Code | Label | Lines |
|---:|---|---:|
| 0 | Volunteers, no doubt marked, not read by AI | 336,459 |
| 1 | Volunteers in doubt, then read by AI: same reading | 310 |
| 2 | Volunteers in doubt, then read by AI: other reading, volunteers' text kept | 572 |
| 3 | Volunteers read a part, then AI completed it | 0 |
| 4 | AI only, high certainty | 52 |
| 5 | AI only, medium certainty | 19 |
| 6 | AI only, low certainty | 14 |
| 7 | No value on the list: empty, or only a remark (checked by AI) | 0 |
| 8 | Unreadable, left empty (a weak AI suggestion may stand in ai_readings.csv) | 112 |
| 9 | Empty in the transcription, not read by AI | 12,389 |
| 10 | Volunteers in doubt, AI gave no usable reading, volunteers' text kept | 271 |
| 11 | Volunteers' text, moved from another column or line by AI | 2 |

## QROW

Whole line read by AI: the woman is on the list but volunteers did not transcribe her.

| Code | Label | Lines |
|---:|---|---:|
| 0 | No | 350,119 |
| 1 | Yes | 81 |

## QCODES

TITLESTD, MARST, OCCSTD and OCCHISCO rest on a title or occupation read by AI.

| Code | Label | Lines |
|---:|---|---:|
| 0 | No | 350,121 |
| 1 | Yes | 79 |

## AINAME

First or last name is from AI, wholly or in part (Q flag 3 to 6).

| Code | Label | Lines |
|---:|---|---:|
| 0 | No | 349,679 |
| 1 | Yes | 521 |

## AIUSED

Any value on the line is from AI, wholly or in part.

| Code | Label | Lines |
|---:|---|---:|
| 0 | No | 349,658 |
| 1 | Yes | 542 |

## OCCHISCO

376 codes; all are labelled in the Stata file. The 25 most common:

| Code | Label | Lines |
|---:|---|---:|
| -1 | Not an occupation | 275,349 |
| 79510 | Hand and Machine Sewer, General | 10,214 |
| 13000 | Teacher, Level and Subject Unknown | 7,631 |
| 22430 | Housekeeper (Private Service) | 4,427 |
| 54020 | House Servant | 3,904 |
| 99999 | Unclear | 3,649 |
| 45130 | Retail Trade Salesperson | 3,590 |
| 41030 | Working Proprietor (Retail Trade) | 3,137 |
| 39310 | Office Clerk, General | 2,768 |
| 99930 | Factory Worker | 2,718 |
| 54030 | Personal Maid, Valet | 2,226 |
| 38020 | Telephone Switchboard Operator | 1,868 |
| 7110 | Professional Nurse, General | 1,814 |
| 99900 | Worker, No Further Information | 1,719 |
| 56065 | Presser (Hand or Machine) | 1,540 |
| 61110 | General Farmer | 1,434 |
| 33135 | Cashier, Office or Cash Desk | 1,160 |
| 79320 | Milliner, General | 1,093 |
| 77610 | Baker, General | 1,081 |
| 13320 | First-Level Education Teacher | 1,009 |
| 53100 | Cook, Specialisation Unknown | 1,008 |
| 7310 | Professional Midwife | 793 |
| 55220 | Charworker | 753 |
| 75400 | Weaver, Specialisation Unknown | 752 |
| 75500 | Knitter, Specialisation Unknown | 747 |
