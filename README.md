# internship-scout

A Claude skill that finds new software engineering internships, scores them against your resume, logs them in a Google Sheets tracker, tailors your resume when it helps, and drafts LinkedIn outreach messages for the best matches.

It never applies, sends messages, or connects with anyone. It only finds, logs and drafts. You do the applying and reaching out yourself.

## What it does

1. **Searches** Simplify's Summer 2027 internship list, LinkedIn (last 24 hours), Handshake, and a watchlist of company careers pages you choose.
2. **Vets** each posting: skips closed postings, anything with 200+ LinkedIn applicants, remote roles, roles needing an active clearance or a grad degree, staffing-agency reposts, and duplicates already in your tracker.
3. **Scores** each posting out of 10 on tech match, role fit, requirements, location and competition, then logs the top N.
4. **Tailors your resume** (LaTeX) by reordering skills and projects only. It never adds anything you haven't listed.
5. **Drafts outreach** for postings scoring 8+: finds 2 recently active recruiters or engineers per company and writes a 300-character LinkedIn note for each.
6. **Updates statuses from email** when you ask (rejections, interview invites, assessments) and writes short interview prep notes.

## Requirements

- Claude with the **Google Sheets** connector (and **Gmail** if you want email status updates).
- A browser Claude can use (the built-in browser or Claude in Chrome), signed in to LinkedIn.
- Your resume as a `.tex` file.
- Three Google Sheets (column layouts are listed in `SKILL.md` under "Fixed facts"):
  - a **job tracker**
  - an **outreach messages** sheet
  - a **cold outreach tracker**

## Setup

1. Download this repo and open `internship-scout/SKILL.md`.
2. Fill in every `<...>` placeholder in the **Your profile** and **Fixed facts** sections: your school, graduation date, GPA, stack, projects, resume location and the IDs of your three Google Sheets. (A sheet's ID is the long string in its URL between `/d/` and `/edit`.)
3. Edit the company watchlists (sections 2b and 2b-space) to the companies you care about.
4. Add the skill to Claude:
   - **Claude app:** zip the `internship-scout` folder and upload it as a custom skill.
   - **Claude Code:** copy the `internship-scout` folder into `~/.claude/skills/`.
5. Ask Claude: "run internship-scout for 10" (or "run it").

## Notes

- Scoring weights, skip rules and the outreach message template are all plain text in `SKILL.md`. Change them to fit your search.
- The skill reads LinkedIn's public job pages at a slow pace (about one request every 2.5 seconds). Automated access may conflict with LinkedIn's terms of service, so use it at your own discretion.
- Always double-check a posting and any drafted message before you apply or send.

## License

MIT
