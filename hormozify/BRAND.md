# BRAND - report settings

Edit the values below once. Audit mode reads this file for every report. Leave a value as `-` to omit it from the report.

| Setting | Value | Notes |
|---|---|---|
| Prepared by | - | Your name or agency name, shown on the cover and footer |
| Website | - | Shown under "Prepared by" |
| Email | - | Shown under "Prepared by" |
| Logo URL | - | Optional. A full https URL or a path relative to the HTML report. Leave `-` for a text-only cover |
| Accent color | #1F4FD8 | Hex color used for headings, bars and highlights |
| Attribution | on | `on`: name the frameworks and cite the books in the Methodology appendix. `off`: describe the principles without naming Hormozi or the books |
| Output folder | audits | Relative to the current working directory |
| Page size | Letter | `Letter` or `A4` for the HTML/PDF version |

If "Prepared by" is `-`, ask the user once for the name to put on the report (or use what they've told you in the conversation), and suggest they fill in this file so you don't have to ask again.
