## One-page criteria map

Each of the 7 criteria is scored 0 to 10. Full details are on [Judging-Criteria](Judging-Criteria).

| Criterion | What we show | Evidence for judges | Owner | Status (24 Oct) |
|---|---|---|---|---|
| Product | Working end to end, hosted | Live URL, demo account, pitch video of the full flow | Nhlanhla | Built. Confirm the live URL from a phone; decide always-on hosting |
| Creativity | Source trail, closing-date awareness, near-miss advice, WhatsApp access | Journey slide, source sheet, page-weight figure from dev tools | Thembani | Built. Page-weight figure still to capture |
| Usability | Short guided flow, mobile-first | Screenshots at 360px, notes from 3 to 5 matriculants (Sun morning) | Nana | Built. Learner testing Sunday |
| Sustainability | Revenue streams, cost plan in rand, roadmap | `docs/business-model.md`, Lean Business Canvas, one cost and revenue slide | Lorraine | Drafted (estimates). Team must agree prices, then update the Canvas |
| Impact | Learners with no access to campus information; township and rural focus | Cited statistic with source and year, target-user slide | Lorraine | Statistic needs a verified source |
| Presentation | 10-slide deck, 20s pitch video | PDF deck, video link on slides | Nana | Slides for User Journey, Architecture and Demo details to add; video due Sat 12:00 |
| Intelligence | Target plan, likelihood labels, near-miss suggestions | Demo of each, rules in `docs/matching-rules.md` | Kwena | Built (rule-based) |

## Intelligence (rule-based, no machine learning)

- **Target plan:** smallest mark improvements to reach a course just missed, ranked by effort and closing date (`POST /api/plan`).
- **Likelihood label:** Likely, Possible or Unlikely, based on APS against the requirement.
- **Near-miss suggestions:** what closes the gap, in plain words.
- **Closing-date status:** Open, Closing soon or Closed.

## Open items

- Add the source and year for the Impact statistic (the 800k and 40% figures on the old checklist are unsourced; verify or drop them).
- Confirm learner testing happens Sun 25 Oct morning and record what they said.
- Agree the rand prices in `docs/business-model.md`.

Last updated: 24 Oct 2026
