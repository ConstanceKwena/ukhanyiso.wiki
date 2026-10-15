## Iteration 0: Foundation (Thu 15 to Sun 18 Oct)

Goal: repo, dev flow, plans and fake-data screens, with no core logic yet. Exit gate: hello-world deployed, API contract agreed, rules written, source sheet started.

| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Team Lead | Create the repo and rules (no pushing to main, one reviewer). Set up the task board. Ask organisers the early-coding question. Add programme sessions to calendars. Write the one-page criteria map. Submit the first Progress Update. | Write the input rules list and safe error wording. |
| Nhlanhla | Backend Lead | Create the skeleton that also serves the frontend. Draft the API contract (APS, courses, bursaries, demo login, save progress). Deploy a hello-world with SQLite to the chosen host. | Set up environment variables and make sure everyone can run it locally. |
| Kwena | Security | Set up .gitignore, sample env file, secret scanning and dependency alerts. Turn the SSDLC into a pass/fail checklist and paste in the corrected Security Testing section. Decide how the demo account avoids real learner data. | With Nana, write the APS rules and likelihood-label rules in plain words. |
| Nana | Data | Design the tables. Pick 3 to 4 institutions and 10 to 15 courses. Start the source sheet (APS, subjects, closing date, official link, date checked). | Write the matching rules and the near-miss rule. |
| Thembani | Frontend | Sketch the screens. Create folders and base styling. Build mobile-first screens with fake data matching the contract. | List the bursary and checklist endpoints and the documents each bursary needs. |

## Iteration 1: Preparation (Mon 19 to Thu 22 Oct)

Goal: be ready to plug everything together at kickoff; if organisers confirm early coding is fine, pull the module builds forward into this iteration. Needs from Iteration 0: contract, deployed skeleton, rules, table design. Exit gate: every person can run the app, the UI is complete on fake data, data and test cases are ready. On Thu 22 evening, everyone clones the repo and runs it, and each person re-checks one-fifth of the source sheet against official sites.

| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Frontend | Finish the marks form with validation, results page with likelihood labels, and funding page, all on fake data. Test on a throttled phone. | Write validation and spam-limit test cases. |
| Nhlanhla | Team Lead | Make the 10-slide outline with owners. Storyboard the 90-second video. Prepare roadmap mockups for the Survival Hub and WhatsApp bot. Submit the second Progress Update. | Finish config and deployment so redeploys take minutes. |
| Kwena | Backend Lead | Review pull requests, keep the contract current, pair people on modules. | Write the APS calculator spec and test harness. |
| Nana | Security | Write all security test cases before the code exists (injection, validation, role access, spam). Check every data row has an official source. | Prepare the matching module skeleton and database access. |
| Thembani | Data | Load verified data. Write five hand-calculated test cases (marks, expected APS, expected courses). Collect 5 to 8 bursaries with documents and closing dates. | Prepare the bursary endpoint skeleton. |

## Iteration 2: Hackathon build (Fri 23 to Sat 24 Oct)

Goal: the full journey works on the hosted app and mentors see it. Everyone attends kickoff (Fri 10:00) and the Day 2 war room. Needs from Iteration 1: screens, loaded data, test cases, module skeletons, deployed host. Exit gate: marks to courses to checklist works on the hosted link, with features frozen Sat 21:00.

| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Data | Fix data errors. Finish bursary document lists and "last checked" dates. Write the POPIA consent notice. | Apply validation and rate limiting to every endpoint. |
| Nhlanhla | Frontend | Connect screens to the real API. Add loading and error states. Build the saved-checklist page and demo login. | Redeploy the hosted app daily and keep the demo account working. |
| Kwena | Team Lead | Lead the team in the war room. Track the board and assign findings. Freeze features Sat 21:00. Write the demo script. | Build the APS calculator and likelihood labels. |
| Nana | Backend Lead | Integrate all modules with the database. Review pull requests. | Build matching and near-miss suggestions. |
| Thembani | Security | Run every test on the hosted app. Log findings with owners and retest. Use HELP ME to ask mentors for a security review. | Build the bursary and checklist endpoints. |

## Iteration 3: Test, polish and submit (Sun 25 to Mon 26 Oct)

Goal: submit by Mon 26 Oct 12:00, leaving the afternoon as buffer before the 23:59 deadline. Mentor support ends when the hackathon ends on Sunday at 17:00, so ask last questions before then. Needs from Iteration 2: frozen hosted app, security log, demo script.

| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Security | Final retest. Screenshot the evidence for slide 8. | Confirm validation and rate limiting still hold. |
| Nhlanhla | Data | Re-verify closing dates. Run realistic marks through the hosted app. Confirm the demo account works from a fresh browser. | Final deploy and README. |
| Kwena | Frontend | Polish, final phone check, readability. Capture the screenshots for the deck. | Re-run all five APS tests. |
| Nana | Team Lead | Test with 3 to 5 recent matriculants on Sunday morning. Assemble the PDF deck. Record the 90-second video and put the link on the slides. Finalise the SSDLC and Lean Canvas. Submit Mon by 12:00 and check it appears under Submitted Material. | Fix last matching bugs. |
| Thembani | Backend Lead | Bugs only. Confirm no secrets are in the repo. Check the app runs on a fresh machine. | Fix last bursary and checklist bugs. |
