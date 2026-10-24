
## Iteration 1: Preparation (Sun 18 to Tue 20 Oct)

Goal: be ready to plug everything together at kickoff; if organisers confirm early coding is fine, pull the module builds forward into this iteration. Needs from Iteration 0: contract, deployed skeleton, rules, table design. Exit gate: every person can run the app, the UI is complete on fake data, data and test cases are ready. On Tue 20 evening, everyone clones the repo and runs it, and each person re-checks one-fifth of the source sheet against official sites.

| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Frontend | Finish the marks form with validation, results page with likelihood labels, and funding page, all on fake data. Test on a throttled phone. | Write validation and spam-limit test cases. |
| Nhlanhla | Team Lead | Make the 10-slide outline with owners. Storyboard the 90-second video. Prepare roadmap mockups for the Survival Hub and WhatsApp bot. Submit the second Progress Update. | Finish config and deployment so redeploys take minutes. |
| Kwena | Backend Lead | Review pull requests, keep the contract current, pair people on modules. | Write the APS calculator spec and test harness. |
| Nana | Security | Write all security test cases before the code exists (injection, validation, role access, spam). Check every data row has an official source. | Prepare the matching module skeleton and database access. |
| Thembani | Data | Load verified data. Write five hand-calculated test cases (marks, expected APS, expected courses). Collect 5 to 8 bursaries with documents and closing dates. | Prepare the bursary endpoint skeleton. |

**Status: complete.** Changes since this plan was written: the **90-second storyboard** and the **roadmap mock-ups** are retired. The hackathon requires a 20-second pitch video, and the brief forbids mock-ups, so the Survival Hub stays on one "future" slide only and the WhatsApp bot is real code (`docs/whatsapp-setup.md`). The slide outline became the 10-slide split in [[Team-Roles]].
