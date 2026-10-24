## Iteration 2: Hackathon build (Wed 21 to Fri 23 Oct)

Goal: the full journey works on the hosted app and mentors see it. Everyone attends kickoff (Fri 10:00) and the Day 2 war room. Needs from Iteration 1: screens, loaded data, test cases, module skeletons, deployed host. Exit gate: marks to courses to checklist works on the hosted link, with features frozen Sat 21:00.

| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Data | Fix data errors. Finish bursary document lists and "last checked" dates. Write the POPIA consent notice. | Apply validation and rate limiting to every endpoint. |
| Nhlanhla | Frontend | Connect screens to the real API. Add loading and error states. Build the saved-checklist page and demo login. | Redeploy the hosted app daily and keep the demo account working. |
| Kwena | Team Lead | Lead the team in the war room. Track the board and assign findings. Freeze features Sat 21:00. Write the demo script. | Build the APS calculator and likelihood labels. |
| Nana | Backend Lead | Integrate all modules with the database. Review pull requests. | Build matching and near-miss suggestions. |
| Thembani | Security | Run every test on the hosted app. Log findings with owners and retest. Use HELP ME to ask mentors for a security review. | Build the bursary and checklist endpoints. |

**Status: complete.** Added during the build: target plan (`/api/plan`), WhatsApp bot, `/healthz` health check, business figures (`docs/business-model.md`). Likelihood labels are Likely, Possible and Unlikely (not Safe, Possible, Stretch).
