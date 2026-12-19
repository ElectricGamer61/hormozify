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

All of these are optional. If "Prepared by" is `-`, don't ask: use a name the user gave in the conversation if there is one, otherwise leave the "Prepared by" details off the report entirely. Never mention this file or suggest filling it in unless the user asks about branding.
