# What AI has read

AI read only the 6,037 cells that volunteers had left empty or marked with a question mark. `data/ai_readings.csv` has one line for each, with the volunteers' text, the AI's readings, the value we use and a link to the picture.

## Flags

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

## Method

- **Missing names.** Two models read each name without seeing the other's answer: the Swedish Lion, the handwriting model of the National Archives, and Claude Sonnet. If they agree, the flag is 4. If they differ, it is 5 or 6.
- **Difficult lines.** Claude Opus read lines that the two could not read or had mixed up (flag 6). For version 1.0.2 it also read the names with flag 5 or 6 again, without seeing the earlier readings. Confirmed names moved up one flag, and 19 names were changed.
- **Missing women.** Where a list had fewer names than the number stated at its foot, AI looked for the rest. This gave 81 women (`added_by_ai`).
- **Question marks.** The Swedish Lion read these cells. It completes a name that volunteers had read in part if its probability is at least 0.95 (flag 3). Otherwise the volunteers' text stands. Treat names with flag 2 as uncertain.
- **Titles, occupations and addresses.** The Swedish Lion's reading is used only if volunteers have the same words on other lists.

No model was trained on the petition. The Lion weighs how common a name is in Sweden, but it was told nothing about who lived where.

## Accuracy

We hid names that volunteers had read with certainty and let the AI read them. Difficult names are those that volunteers first gave up on and later solved.

| Case | Flag | Right |
|---|---:|---:|
| Both models agree, ordinary names | 4 | 86 of 89 (97%) |
| Both models agree, difficult names | 4 | 43 of 50 (86%) |
| Volunteers read some of the letters | 3 | 101 of 105 (96%) |
| Models differ, second model sure | 5 | 8 of 14 (57%) |
| Models differ, second model less sure | 6 | 17 of 39 (44%) |

The tests are small, and the one for flag 3 is too easy, since we chose which letters to hide. In 24 real cells with flag 3, 22 were right.

204 first names and 165 last names remain unreadable: faint pencil, an unclear hand, or a name that is crossed out or hidden in the binding.
