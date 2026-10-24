## Iteration 3: Test, polish and submit (Sat 24 to Mon 26 Oct)

Goal: submit by **Sun 25 Oct 12:00**, leaving the afternoon as buffer. Hard stop **Mon 26 Oct 12:00**; the platform deadline is Mon 26 Oct 23:59. Mentor support ends when the hackathon ends on Sunday at 17:00, so ask last questions before then (use the exact phrase HELP ME). Needs from Iteration 2: frozen hosted app, security log, demo script. **Features frozen Sat 24 Oct 21:00.**

### Fixed dates
| When | What |
| --- | --- |
| Sat 24 Oct 12:00 | 20-second Hustle Pitch video uploaded on the platform (the update feed says 13:30; treat 12:00 as the deadline) |
| Every day before midnight | Team-page update: what changed today |
| Sat 24 Oct 21:00 | Feature freeze, bugs only |
| Sun 25 Oct 12:00 | Target submission |
| Sun 25 Oct 17:00 | Hackathon ends, mentor support ends |
| Mon 26 Oct 23:59 | Platform deadline |

### Tasks
| Person | Main role | Main tasks | Backend module task |
| --- | --- | --- | --- |
| Lorraine | Security | Final retest on the hosted app. Screenshot the evidence for slide 8. Close or fill in finding F-02. | Confirm validation and rate limiting still hold on `/api/match`, `/api/plan` and the WhatsApp webhook (an unsigned request must get 401). |
| Nhlanhla | Data | Re-verify closing dates (UJ closing time, UP and TUT APS method). Run realistic marks through the hosted app. Confirm the demo account works from a fresh browser. | Final deploy and README. Set the WhatsApp environment variables on the host. |
| Kwena | Frontend | Polish, final phone check, readability of results and the target plan. Capture the screenshots for the deck. | Re-run all five APS tests and `mvn clean test`; quote one test count everywhere. |
| Nana | Team Lead | Test with 3 to 5 recent matriculants on Sunday morning and record what they said. Assemble the PDF deck (must include User Journey, Architecture, Demo details, business figures). Record the **20-second pitch video** and put the link on the slides. Finalise the SSDLC and Lean Canvas. Post the daily team-page updates. Submit by Sun 12:00 and check it appears under Submitted Material. | Fix last matching bugs. |
| Thembani | Backend Lead | Bugs only. Confirm no secrets are in the repo (WhatsApp token, app secret, verify token). Check the app runs on a fresh machine. Set up an uptime monitor on `/healthz`. | Fix last bursary and checklist bugs. Decide on the always-on hosting plan. |

Exit gate: the live link works on a phone from a cold start, the demo login works from a fresh browser, the deck has every required slide, the video link works, and the [[Submission-Checklist]] is fully ticked before Sun 12:00.
