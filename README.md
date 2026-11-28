# IRS Tipped Occupations (2025–2028)

A machine-readable dataset of the 71 occupations that the IRS lists as customarily and regularly receiving tips on or before December 31, 2024. These are the occupations whose tips can count as qualified tips for the temporary federal No Tax on Tips deduction for tax years 2025–2028. The data is available as pretty-printed JSON and CSV for developers, researchers, journalists, and anyone building tax tools.

- **Source:** [IRS — Occupations that customarily and regularly received tips on or before Dec. 31, 2024](https://www.irs.gov/forms-pubs/occupations-that-customarily-and-regularly-received-tips-on-or-before-dec-31-2024)
- **Live searchable lookup:** [keepmypay.app — No Tax on Tips explained](https://keepmypay.app/no-tax-on-tips-explained#occupation)
- **Retrieved:** 2026-11-28

## Files

| File | Description |
| --- | --- |
| `tipped-occupations.json` | All 71 records as a JSON array, pretty-printed with 2-space indentation. |
| `tipped-occupations.csv` | The same 71 records as CSV with the header `code,title,category,description,examples,soc`. Examples are joined with `; `. Fields are quoted when needed. UTF-8 encoded. |

## Fields

| Field | Type | Description |
| --- | --- | --- |
| `code` | string | Treasury Tipped Occupation Code (TTOC). |
| `title` | string | TTOC occupation title. |
| `description` | string | TTOC occupation description. |
| `examples` | array of strings (JSON), string (CSV) | Illustrative examples. In CSV the examples are joined with `; `. |
| `soc` | string | Related Standard Occupational Classification (SOC) code(s) from the 2018 SOC system. Multiple codes are comma-separated. |
| `category` | string | Section heading used on the IRS page. |

## Category counts

| Category | Occupations |
| --- | ---: |
| Beverage and food service | 10 |
| Entertainment and events | 11 |
| Hospitality and guest services | 4 |
| Home services | 9 |
| Personal services | 10 |
| Personal appearance and wellness | 11 |
| Recreation and instruction | 6 |
| Transportation and delivery | 10 |
| **Total** | **71** |

## Notes

- The occupation data (codes, titles, descriptions, examples, and SOC codes) is reproduced from the IRS page. Formatting was normalized: examples are split into arrays in JSON, SOC code lists have no trailing periods, and two category labels use sentence case.
- The IRS list is a work of the U.S. federal government and is in the public domain in the United States. This dataset is released under CC0 1.0.
- This dataset is not tax advice. Tax rules can change; check the IRS source or a qualified tax professional before relying on this data.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — public domain dedication. No rights reserved.
