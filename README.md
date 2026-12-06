# ASEAN AI Governance Atlas (archived snapshot, 2021–2025)

An interactive map of AI readiness, milestones, incidents and hazards across the eleven ASEAN member states.

**This is an archived snapshot.** It shows data gathered in 2026 about 2021 to 2025, and is **not updated**. For current, source-linked
records of AI incidents, government responses and policies, use the
[ASEAN AI Governance and Safety Tracker](https://aibenar.dev/ASEAN-AI-Governance-Tracker/), which is updated weekly.

Live page: https://aibenar.dev/ASEAN-AI-Governance-Atlas/

## Where the data comes from
| Part | Source | As of |
| --- | --- | --- |
| Readiness score and global rank | Oxford Insights, Government AI Readiness Index 2025 (January 2026 edition) | January 2026 |
| Milestones, incidents and hazards | Short summaries gathered by the research sprint team, mainly from the OECD AI Incidents Monitor (AIM) and the ASEAN Secretariat | 2026 |
| Borders and coastlines | Natural Earth (public domain), 1:50 million | — |

The data is inside `index.html` (the `DATA` object). It is **separate from the tracker's data** (`tracker-data.json`), so counts can differ.

## Updating it
Because it is archived, it is not updated as the tracker is. If you ever correct it:
1. Change the entries in the `DATA` object in `index.html`.
2. Change the archive date in the "Archived snapshot" note near the top, and say what changed.
3. Keep the note that it is not updated weekly, unless it is rebuilt to read the tracker's own `tracker-data.json`.

**A possible future version:** read the tracker's `tracker-data.json` directly, so there is one source of truth. Then it could become a view
inside the tracker's own map, rather than a separate page.

## Origin and credits
This atlas began during a research sprint on AI governance in Southeast Asia at LSE IDEAS, and was developed with contributions from the
research sprint team. It is an independent project, not produced or endorsed by LSE IDEAS or the London School of Economics.
Interactive atlas by Suhaimi Zainal Shah, with assistance from Claude AI (Anthropic).

An earlier version was published on itch.io; this page replaces it. Consider adding a note on the itch.io page pointing here.

## Privacy
One page, with everything inside it: no cookies. Visits are counted anonymously with GoatCounter, and not at all if the browser sends Do Not
Track or Global Privacy Control. Its content security policy allows GoatCounter's two addresses (`gc.zgo.at` for the counting script,
`suhaimizs.goatcounter.com` for the count) and nothing else from other websites.

## Files
| File | What it is |
| --- | --- |
| `index.html` | The whole atlas: page, styles, data and map |
| `.nojekyll` | Tells GitHub Pages to publish the file as it is |

## Licence
The atlas code is licensed under the MIT licence — see `LICENSE`. The compiled dataset in `index.html` is licensed under a Creative Commons Attribution 4.0 International Licence (CC BY 4.0) — see `DATA-LICENSE.md`. The underlying source data remains subject to its owners' terms; see "Where the data comes from" above.
