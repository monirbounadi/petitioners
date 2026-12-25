# What AI has read

Volunteers transcribed the petition. We let AI read only the cells that they had left empty or marked with a question mark. There are 6,037 such cells, and `data/ai_readings.csv` has one line for each: the volunteers' text, the AI's reading, the value we use, and a link to the picture.

## The flags

| Flag | Meaning | First name | Last name | Title | Occupation | Address |
|---:|---|---:|---:|---:|---:|---:|
| 0 | Volunteers, no doubt marked, not read by AI | 348,168 | 348,034 | 295,802 | 80,846 | 336,459 |
| 1 | Volunteers in doubt, then read by AI: same reading | 281 | 338 | 27 | 80 | 310 |
| 2 | Volunteers in doubt, then read by AI: other reading, volunteers' text kept | 708 | 1,009 | 42 | 104 | 572 |
| 3 | Volunteers read a part, then AI completed it | 61 | 21 | 0 | 0 | 0 |
| 4 | AI only, high certainty | 140 | 171 | 47 | 8 | 52 |
| 5 | AI only, medium certainty | 51 | 53 | 14 | 6 | 19 |
| 6 | AI only, low certainty | 56 | 92 | 9 | 5 | 14 |
| 7 | No value on the list: empty, or only a remark (checked by AI) | 441 | 165 | 0 | 0 | 0 |
| 8 | Unreadable, left empty (a weak AI suggestion may stand in ai_readings.csv) | 204 | 165 | 31 | 68 | 112 |
| 9 | Empty in the transcription, not read by AI | 0 | 17 | 54,210 | 269,020 | 12,389 |
| 10 | Volunteers in doubt, AI gave no usable reading, volunteers' text kept | 59 | 65 | 14 | 62 | 271 |
| 11 | Volunteers' text, moved from another column or line by AI | 31 | 70 | 4 | 1 | 2 |

With flags 1, 2 and 10 the value is the volunteers' own. Flag 11 is also their text, but it stood in the wrong column, for example a whole name under first name, or on the line above. With flag 3 they had read some of the letters and AI added the rest. Flags 4, 5 and 6 are AI alone.

## How it was done

1. We downloaded the volunteers' text again on 25 December 2026.
2. Each list states its number of names at the foot. If the data had fewer, AI looked for the women who were missing, and a larger model compared each one with the picture.
3. Two models read each missing name without seeing the other's answer: the Swedish Lion, which is the handwriting model of the National Archives of Sweden, and Claude Sonnet. We ran the Lion on our own computer, the larger model in a version trained further on names in a Swedish census.
4. The Lion alone read names, titles, occupations and addresses with a question mark.
5. Claude Opus read the difficult lines: those where the two readers seemed to have looked at different lines, those that could not be cut out of the picture, and those that neither could read. These have flag 6.
6. For version 1.0.2, Claude Opus read the names with flag 5 or 6 a third time. It saw the line in the picture, but not the earlier readings.

The Lion weighs its reading against how common a name is in Sweden. It was told nothing about who lived where. A reading is therefore not pulled toward a match in the census. No model was trained on the petition or its transcriptions.

## How often is it right?

We took names that volunteers had read with certainty, hid them, and let the AI read the picture. The difficult names are those that volunteers first gave up on and later solved. They are closest to the cells we fill.

| Case | Flag | Difficult names | Ordinary names |
|---|---:|---:|---:|
| Both readers agree | 4 | 43 of 50 (86%) | 86 of 89 (97%) |
| They differ, the second reader is sure | 5 | 8 of 14 (57%), both kinds together | |
| They differ, the second reader is less sure | 6 | 17 of 39 (44%), both kinds together | |
| Volunteers read some of the letters | 3 | 101 of 105 (96%), both kinds together | |

Flags 5 and 6 are where the first two readers disagree, and the third reading was meant for them. We mixed 48 hidden names among the real ones. The third reader was right in 27 of the 30 where it was sure of itself, in 7 of 10 where it was less sure, and in 1 of 7 where it was unsure. If it gave the same name as the second reader, and was not unsure, the name was right in 31 of 35 cases. We used it as follows for 283 names:

- If it gave the name that we already used, and was not unsure, the flag moved up one step: 6 to 5, or 5 to 4.
- If it agreed with the Swedish Lion against our name, or if an enlarged picture settled the matter, we changed the name. This was done for 19 names, which have flag 5 or 6.
- Otherwise the name stands, with its flag.

The columns `reading_third_blind` and `certainty_third_blind` in `data/ai_readings.csv` give its answers. A few names could not be read a third time, since we lack a good picture of the line.

The tests are small. The last one is also too easy, since we chose which letters to hide. In 24 real cells that we compared with the picture, 22 were right. Completions with a model probability below 0.95 were right in only 5 of 16, so we do not use them. They are suggestions with flag 2.

The AI is a poor judge of the volunteers. In 29 cases a volunteer had given a whole name with a question mark and we knew the answer. Where the AI agreed, the name was right in 4 of 5 cases. Where it did not, the volunteers were right in 6 of 22 and the AI in 4 of 22. We therefore keep the volunteers' reading. Treat a name with flag 2 as uncertain.

Titles, occupations and addresses had one reader, not two. In a test of 50 cells of each kind, 35 titles, 29 occupations and 33 addresses were right or nearly right. We use such a reading only if volunteers have the same words on other lists, and it then has flag 6. If volunteers had read a part of the cell, their text stands and the AI's reading is only in `ai_readings.csv`. Of 21 such readings that we compared with the picture, about 13 were right.

Flag 7 means that nothing is written, for example no first name for "Fru Falk". It is also used where volunteers had typed a remark or printed text as a name; `line_note` in `individuals.csv` says so. We compared 30 of these with the picture, and all were right.

## What is still missing

204 first names and 165 last names are on the lists, but nobody can read them. The pencil is faint, the hand is unclear, or the name is crossed out. 53 of the first names are hidden in the binding of the volumes, and for those we give no guess.
