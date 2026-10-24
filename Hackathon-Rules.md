## What changed: the real hackathon rules

Source: the hackathon page on Sonke (team page and dashboard). Submit by Mon 26 Oct, 23:59, with the hackathon itself running Fri 23 to Sun 25 Oct.

- **Pitch video:** a **20-second Hustle Pitch** (sell the app), uploaded on the platform by **Sat 24 Oct 12:00**. The update feed says 13:30; treat 12:00 as the deadline. If the Programme tab also asks for a longer demo video, keep the 90-second outline on [[Submission-Checklist]].
- **Deck:** a PDF of 10 slides at most, covering features, screenshots, a demo account for judges, security, the user journey and architecture. The platform requires these: **User Journey Story, Technical Architecture, demo account details (link and login)**.
- **Hosting:** web apps must be on a live platform. We use Render (runs Java). The HTML/CSS/JS is served from the same Java app, so only one thing is hosted. The free plan sleeps when idle; use the always-on plan or an uptime monitor before judging.
- **No static sites or mock-ups:** the app must receive and process data. The APS API, target plan and WhatsApp bot do this. The demo login lets learners save checklist progress, and doubles as the judges' demo account (synthetic data only).
- **Existing apps:** at least one feature must be built **during** the hackathon, and organisers must be told through the team-page updates. Organisers said early work was meant to be UI and dev set-up, so our in-window features are the **target plan** and the **WhatsApp bot**. Post this on the team page.
- **Code:** do not upload code. Give the link to the Git repo (public or shared with judges).
- **Updates:** post a team-page update before midnight each day.
- **Mentors:** available Fri to Sun only. Use the NEED HELP button or the exact phrase HELP ME.
- **Programme sessions:** every team member must attend all of them (kickoff Fri 10:00, war rooms on Day 2). Check the Programme tab.
- **WhatsApp bot:** it only counts with evidence of data ownership and a clear commercialisation plan. Evidence: our own source-checked course data (the source sheet), marks never stored, and the revenue streams in `docs/business-model.md`. The bot is built, but with Meta's test number only added recipients can chat with it; say this honestly and show a recording.
