---
name: "internship-scout"
description: "Scan Simplify, a company watchlist, LinkedIn and Handshake for new SWE internships, score each against the user's resume, log them in a Google Sheets job tracker as In Progress, tailor the resume where it helps, and draft LinkedIn outreach."
---

# Internship scout

Run when the user asks ("/internship-scout 10", "find me 8 internships", "run it"). The number is how many postings to add; default 10.

This skill finds and logs postings, drafts outreach messages and interview prep. NEVER click Apply/Submit, create accounts, enter passwords, send connection requests, or message anyone. The user applies and reaches out themselves.

## Your profile (fill this in before first use)
Edit every `<...>` placeholder in this section and in "Fixed facts" below. The rest of the skill refers back to these values.
- Name (for resume file names): `<First_Last>`
- School and degree: `<University>`, `<B.S. Computer Science>`, graduating `<Month Year>`
- Available from: `<date>`; GPA: `<x.xx>`
- Work authorization / clearance: `<e.g. US citizen, no sponsorship needed; willing to get a clearance>`
- Other experience worth matching (optional): `<e.g. a year of retail, so "retail experience preferred" counts as met>`
- Strongest stack: `<e.g. Java, Spring Boot, PostgreSQL, JUnit, AWS, Docker>`; also: `<secondary languages/frameworks>`
- Projects to cite in prep notes: `<Project A>`, `<Project B>`, `<TA/job experience>`
- School's LinkedIn school ID (for alumni search): `<id>` (find it in the URL of a LinkedIn people search filtered by your school)
- Outreach intro line: `I'm a <school abbreviation> CS student`

## Fixed facts
- Tracker: Google Sheet `<tracker name>`, id `<TRACKER_SHEET_ID>`, tab `Sheet1`, headers in row 2, data from row 3. Columns: A Company Name, B Job Link, C Job Title, D Date Applied, E Deadline, F Type of Job, G Salary, H Contact, I Location, J Application Status, K Interview Date, L Notes, M Tag.
- Status dropdown (J) is strict. Exact values: `Not Started ` `In Progress` `Reaching Out` `Applied` `Interview Scheduled` `Interviewed` `Accepted ` `Rejected ` `No Reply` `Heard Back` `Remove` (some have a trailing space). New rows use `In Progress`. Type of Job (F) is strict: use `Internship`. Empty rows below the data may already hold `Internship` and `In Progress` defaults; treat a row as empty when column A is empty.
- Outreach Messages sheet: id `<OUTREACH_SHEET_ID>`, tab `Sheet1`. Columns: A Company, B Name, C Role, D Link, E Most recent activity, F Message, G character count (write the formula `=LEN(F<row>)`), H sent checkbox (write `false`), I Notes.
- Cold Outreach Tracker: id `<COLD_OUTREACH_SHEET_ID>`, tab `Sheet1`, headers in row 1. Columns A-F mirror Outreach Messages A-F (A Company, B Name, C Role, D Link, E Most recent activity, F Message). Every contact goes in both sheets.
- Resume source: `<path or project doc holding your resume .tex>` (LaTeX, e.g. the Jake Gutierrez template, one page).
- Candidate: see "Your profile" above.
- Location is not a preference: any on-site or hybrid US location is fine, California included. Only remote and non-US postings are skipped.
- Skip any posting with 200 or more applicants on LinkedIn.
- Skip these companies: Palantir, TikTok, ByteDance, Amway, and staffing/aggregator reposts (Jobright, Dice, Lensa, Actalent, Insight Global, TEKsystems, Robert Half, Revature, Futurepillar and similar).
- LinkedIn rate limit: pace LinkedIn requests (about 2.5 seconds apart), batch lookups, and never hammer search pages. Prefer the guest endpoints below over the logged-in UI.

## 0. Setup checks (silent unless something is missing)
- Google Sheets connector must be enabled in this chat. If not, tell the user to turn it on and stop before writing.
- Browser: use the built-in browser (read its skill first). Request site access with scope "site" when asked (linkedin.com, app.joinhandshake.com, and each careers or ATS site). If LinkedIn or Handshake shows a login page, skip that site, say so in the final reply, and continue. If no browser is reachable at all, say so and stop.
- WebFetch is blocked for most careers and ATS sites; use the browser for those.

## 1. Read the tracker
Read `Sheet1!A1:M` in full. Build a dedupe set from company + job title (lowercase, trimmed, punctuation stripped), from LinkedIn and Handshake job IDs in column B, and from company-site URLs in column B. Note the first row whose column A is empty; new rows go there. Never overwrite a row that has a company name.

## 1b. Re-check open rows are still live
For every row with status `In Progress`, check its posting is still accepting applications:
- LinkedIn: guest endpoint `https://www.linkedin.com/jobs-guest/jobs/api/jobPosting/<id>` does not say "No longer accepting applications".
- Handshake: the job page still shows an Apply button and the "Apply by" date has not passed.
- Company-site links: the page still shows the posting.
If a posting is closed, suspended or past its deadline, prepend `POSTING CLOSED (<date checked>) - tag Remove if you didn't apply. | ` to that row's Notes. Do not change its status and do not delete it. List closed ones in the report.

## 2. Gather one candidate pool from every source
Collect candidates from ALL four sources before vetting anything. No source gets first claim on the slots; ranking happens in step 4.

Filters every time: internship, Summer 2027, US, on-site or hybrid only. NO remote. Software roles only.

### 2a. Simplify (cheap, catches company-site postings early)
- Clone or pull `https://github.com/SimplifyJobs/Summer2027-Internships` into `/tmp/simp` and read `.github/scripts/listings.json`.
- Keep entries with `active` true, `is_visible` true, `category` = `Software`, `date_posted` (unix seconds) within the last 7 days.
- Drop entries whose locations are all non-US (UK, Canada, Europe, etc.) or all remote; drop titles saying co-op, new grad, placement, or Master's/PhD.
- Record company, title, locations, the `url` (company/ATS link), and the date posted. Tag the source as Simplify.
- Simplify does not track many defense/government contractors, so 2b is still required.

### 2b. Company watchlist (sites Simplify misses)
Check each careers site for new Summer 2027 software internships:
- MITRE: careers.mitre.org
- HII / Newport News: careers.huntingtoningalls.com and jobs.hii-tsd.com
- Deltek: careers.deltek.com
- Esri: esri.com/careers
- Hubbell: careers.hubbell.com
- EchoStar: jobs.echostar.com
- Michaels: careers.michaels.com/internships
- Cognizant: careers.cognizant.com
- J.B. Hunt: careers.jbhunt.com
- Paylocity: paylocity.com/company/careers
- ModMed: Greenhouse board `modernizingmedicineinc`
- RouteOne: LinkedIn company jobs
- Liebherr: careers.liebherr.com
- Walmart: careers.walmart.com - Summer 2027 SWE and QA internships; check every run and log them when they open.
Don't add companies Simplify already covers. Lockheed Martin and BAE are not on the watchlist.

### 2b-space. Space and defense software watchlist (check every run)
Edit this list to the companies you care most about. This example targets space and defense software; check these careers pages directly every run, even when Simplify also covers the company, because Simplify misses some of their requisitions. On each site, search for "intern" and keep Summer 2027 software, flight software, ground systems, satellite/mission software, simulation and SDET/QA roles.
- CACI: careers.caci.com
- MTSI: careers.mtsi-va.com
- Redwire: careers.rdw.com
- The Aerospace Corporation: aerospace.org/careers
- Sierra Space: sierraspace.com/careers
- Kratos: kratosdefense.com/careers
- L3Harris (Space & Airborne Systems): careers.l3harris.com
- a.i. solutions (NASA flight dynamics/ground software): ai-solutions.com/careers
- Omitron: omitron.com/careers
- KBR (government/space solutions): careers.kbr.com
- SAIC: jobs.saic.com
- Peraton: careers.peraton.com
- Parsons: parsons.com/careers
- ASRC Federal: asrcfederal.com/careers
- Leidos: careers.leidos.com
- Northrop Grumman (Space Systems): careers.northropgrumman.com
- General Dynamics Mission Systems (space and ground systems): gdmissionsystems.com/careers
- Blue Origin, Rocket Lab, Firefly Aerospace, York Space Systems, True Anomaly, Slingshot Aerospace, Millennium Space Systems, Intuitive Machines, Axiom Space, Voyager Technologies, Vantor (formerly Maxar): each company's careers page
If a listed URL has moved, find the current careers page with WebSearch and use that. Skip postings that need an active clearance to start, as everywhere else. In the tracker note, add `[space]` after the source tag (e.g. `[via CACI site, space]`), and list space finds on their own line in the report, including any vetted ones that didn't make the top N.

### 2c. LinkedIn (freshest postings)
Use the guest search endpoint from a linkedin.com tab: `https://www.linkedin.com/jobs-guest/jobs/api/seeMoreJobPostings/search?keywords=<kw>&location=<loc>&f_TPR=r86400&f_JT=I&f_WT=1%2C3`. Parse cards with regex (DOMParser does not work there): job ID from `data-entity-urn="urn:li:jobPosting:<id>"`, title from `<h3>`, company from `<h4>`, location from `job-search-card__location`.
- Search nationwide (`location=United States`). Keywords: "software engineer intern", "software developer intern", "java intern".
- If the pool is still short of N after vetting, widen to the past week (`f_TPR=r604800`).

### 2d. Handshake
Job search, Internship type, sorted newest, posted in the last day.

### 2e. Merge
Merge all candidates and drop exact duplicates across sources (same company + similar title + same location). When a role appears in several sources, keep the company-site link and note every source it came from. Drop anything in the tracker dedupe set.

## 3. Vet every candidate in the pool
Read the full description. For LinkedIn postings, use `https://www.linkedin.com/jobs-guest/jobs/api/jobPosting/<id>` (applicant count is in `num-applicants`). For Simplify and watchlist postings, read the company page in the browser (Ashby boards expose `https://jobs.ashbyhq.com/api/non-user-graphql` with operation `ApiJobPosting`), then look the role up in the LinkedIn guest search to get its applicant count. If it is not on LinkedIn yet, mark it "Early - not on LinkedIn".

Skip it if any of these hold:
- Already in the tracker (dedupe set).
- 200 or more applicants on LinkedIn.
- Not live: closed, suspended, "No longer accepting applications", or past its apply-by date.
- A ghost or duplicate: same title at the same company and location already in the tracker under another ID, or a staffing-agency repost of another company's job.
- Graduation window excludes the user's graduation date, or it is not a Summer 2027 role (year-round, part-time, "start ASAP", or Spring/Fall/Winter co-ops unless the user asked). If the term simply isn't stated, keep it and say "term not stated" in the note.
- Requires being local already ("must be local to X"), an active clearance the user does not hold, a Master's/PhD program, or a minimum GPA above the user's GPA (a preferred GPA above it is not a skip; it lowers the score).
- Remote, or not a software role (HR, hardware-only, sales, pure IT ops, integration-platform admin, etc.).
If the description will not load, keep it only if the title is clearly SWE, and write "requirements not checked" in the note.

## 4. Score (out of 10) and pick the top N
- Tech match, 0-4: Java/Spring/backend/SQL central = 4; any OOP language or general SWE = 3; mainly JS/TS/React web = 2.5; mainly Python/data or C/C++/embedded = 2; stack the user has not used = 1.
- Role fit, 0-2: SWE/backend/full-stack = 2; SDET/DevOps/data engineering = 1.5; cyber/systems/IT = 1.
- Requirements, 0-2: meets all required and preferred = 2; misses a preferred item (e.g. 3.5 GPA preferred), term not stated, or requirements unclear = 1.
- Location, 0-1: any on-site or hybrid US location = 1 (location is not a preference).
- Competition, 0-1: posted within 24h or fewer than 50 applicants = 1; fewer than 100 = 0.5; otherwise 0. Early (not on LinkedIn yet) = 0.5 unless posted within 24h. Reposts get no freshness credit; use the applicant count.
Round to the nearest 0.5. Rank the whole vetted pool by score, breaking ties toward space/defense software companies (2b-space), then freshness, and log the top N regardless of which source each came from.

## 5. Tailor the resume (only when it helps)
Tailor only when the posting emphasizes something the base resume puts low (e.g. TypeScript/React for a web role, JUnit/testing for SDET, Python for a data role, C/systems for an embedded role). Otherwise use the base resume.
Allowed: reorder the Skills lists, reorder bullets within a project, reorder the two projects. Not allowed: adding skills, experience, tools, or numbers the user has not stated; rewording claims.
Steps: copy the .tex, edit, compile with `pdflatex -interaction=nonstopmode`, confirm `pdfinfo` says 1 page, render a preview with pdftoppm and look at it. Name it `<First_Last>_Resume_<Company>.pdf` (add a short role word if the same company appears twice). Send all tailored PDFs with SendUserFile (display: attach) in one call.

## 6. Write to the tracker
Write each row with `update_values` to an explicit range starting at the first empty row. Values:
- A company; B clean posting link (`https://www.linkedin.com/jobs/view/<id>/`, the Handshake job URL, or the company/ATS URL for Simplify and watchlist finds); C exact job title; D blank; E deadline if the posting lists one; F `Internship`; G pay as listed (e.g. `$30/Hour`) or `idk`; H blank; I `City, ST`; J `In Progress`; K blank; M blank.
- L note, in this form:
  `Score 8.5/10 - [via <source(s)>] <one-line why: stack, location, freshness, applicants, any catch>. Resume: updated (<what moved>) - download <First_Last>_Resume_<Company>.pdf from Claude chat` or `Resume: use base resume`. Add `Early - not on LinkedIn`, `term not stated`, or `requirements not checked` when they apply.
Re-read the written range and confirm every cell landed before reporting.

## 7. Outreach (new postings scoring 8 or higher, or when the user asks)
For each qualifying company, find 2 people:
1. Search LinkedIn people with current company = that company (get the company ID from `/company/<slug>/`), first with school = the user's school ID, then without it. Look for both recruiters/talent acquisition and software engineers. Content search (`/search/results/content/?keywords=...&datePosted="past-month"`) is a fast way to find people at the company who posted recently.
2. Prefer people whose headline shows a current software, engineering or recruiting role; skip headlines that say Prev/Former/Ex-, intern, incoming, student, or contractor at another firm. Contacts must be US-based and at the company more than a few weeks.
3. Activity is required: the person must have posted, commented, reacted or reposted within the past month (flag ~1 month as borderline). Check `/in/<id>/recent-activity/all/`; if it says "Nothing to see for now" but Comments or Reactions tabs exist, check those tabs too. A reaction or repost shows the original post's age, so only count it when that post is itself within the month. LinkedIn Premium alone is not enough; it is only a bonus on top of recent activity. An alum of the user's school is a plus.
4. If nobody qualifies after about 8 checks, fall back to people who studied CS and flag them as fallback in Notes; if still nobody, say so in the report.
5. Message (max 300 characters), in this format: `Hi <first name>, your profile really stuck out to me. I'm a <school abbreviation> CS student applying to <specific role>, and I noticed <something specific from their profile or recent post>. Would you be open to a 10-15 min chat sometime for some questions?` Use "who applied to" instead of "applying to" once the user has applied. Plain and specific; no asking for a referral in the first message. Recruiters: tell the user to apply first, then send. Engineers: fine to send before applying.
6. Write each contact to Outreach Messages (A-I, with `=LEN(F<row>)` in G and `false` in H) and to the Cold Outreach Tracker (A-F), at the first empty row of each. Re-read and confirm every message is 300 characters or fewer.
Drafts only. Never connect, follow, react or send anything.
If a company's tracker rows are all removed or rejected later, remove its outreach rows only when the user asks.

## 8. Interview prep (when a company moves the user forward)
When the user asks to scan email, or an email turns up during a run, and it shows a next step (online assessment, HireVue, coding challenge, recruiter screen, interview invite):
1. Update that tracker row: status `Heard Back` (or `Interview Scheduled` if a time is set, with the date in K), and prepend `UPDATE <date>: <what was sent, deadline/time>. | ` to Notes.
2. Write short prep notes in the reply: what the stage is and its format/length if the email says; the deadline; 4-6 topics to review drawn from the posting's required stack and the user's matching projects (from "Your profile"); 2-3 questions the user could ask. Offer to turn it into a fuller prep doc.
Never reply to the email or start the assessment for the user.

## 9. Report
One short table: company, role, location, score, applicants (or "early"), resume version. Then one line each for: how many vetted postings came from each source and how many were left over, postings found closed in step 1b, outreach rows added (or companies with no active contacts), any interview prep written, and anything skipped for a reason the user would want to know (site not signed in, fewer postings found than asked). No step-by-step recap.
