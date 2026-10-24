## Iteration 0: Foundation (Thu 15 to Sat 17 Oct)

Goal: repo, dev flow, plans and fake-data screens, with no core logic yet. Exit gate: hello-world deployed, API contract agreed, rules written, source sheet started.

| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Team Lead | Create the repo and rules (no pushing to main, one reviewer). Set up the task board. Ask organisers the early-coding question. Add programme sessions to calendars. Write the one-page criteria map. Submit the first Progress Update. | Write the input rules list and safe error wording. |
| Nhlanhla | Backend Lead | Create the skeleton that also serves the frontend. Draft the API contract (APS, courses, bursaries, demo login, save progress). Deploy a hello-world with SQLite to the chosen host. | Set up environment variables and make sure everyone can run it locally. |
| Kwena | Security | Set up .gitignore, sample env file, secret scanning and dependency alerts. Turn the SSDLC into a pass/fail checklist and paste in the corrected Security Testing section. Decide how the demo account avoids real learner data. | With Nana, write the APS rules and likelihood-label rules in plain words. |
| Nana | Data | Design the tables. Pick 3 to 4 institutions and 10 to 15 courses. Start the source sheet (APS, subjects, closing date, official link, date checked). | Write the matching rules and the near-miss rule. |
| Thembani | Frontend | Sketch the screens. Create folders and base styling. Build mobile-first screens with fake data matching the contract. | List the bursary and checklist endpoints and the documents each bursary needs. |

**Status: complete.** Changes since this plan was written: the database is H2, not SQLite (see [[Home]]); the "ask organisers the early-coding question" task is answered (UI and dev set-up only, so core features count as in-window work).
