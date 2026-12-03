# Research playbook

**v65, 2026-12-03.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only. Trials, devices, health analytics; genomics last. No location limit (11-10).

## Governing metric

Rows unsent 7+ runs: 30 of 31 on 12-03 (28 on 12-02). No new fit in 6 runs (since 11-27).
Sends last 7 days: 1; last 14: 5. Store: 30 sent, 21 waiting, 1 interview (Kite), 8 rejected (AG no 12-02 after 11-19 interview).
9 unsent rows close inside 30 days. Next diagnosis after Kite (Sat Dec 5 earliest). If Emmes/Cigna unsent by Dec 11, escalate once with the cost, then drop.
Do not reuse: self-dating, BMS batch, early-sends-convert, fast-no slow-yes, master's-plus-date, pharmacometrics bundle, Genentech pair, holiday pause, deadline-driven sends (12-02), AG-no/Kite prep (12-03).

## Last Sunday review (11-29), carried

- Ranking right. Interviews came from CDM (Kite) and HEOR consulting (AG). Keep CDM, HEOR, RWE high.
- Underused: R Shiny/Tableau dashboards, survival analysis. Name them in CDM, health-analytics, Kaplan, St. Jude lines.
- Biggest lever: converting Kite (Dec 4). National probes one a night.
- Strategy-changers: Kite outcome (~Dec 18), any Sep/Oct reply by Dec 15 (AG no on 12-02 counts: replies are arriving).

## What is working (last confirmed 2026-12-03)

- `/api/apps` first every run; diff by row `id`, not by key or url (url is blank on hand rows). 12-03 caught AG rejected.
- `wdall.sh` (12 tenants) nightly; filter new paths to US intern/co-op/summer before reading.
- `live.py` on the previous `kenzie.json`: 31/31 on 12-03.
- Browser: St. Jude (`professional-development/internships/biostatistics.html`), Xencor Dayforce (JS `Req#` list), CHLA (`/careers/jobs?search=intern&sort=relevance`; typing in the box doubles the word).
- Sweep in background (25+ min, silent). fetch_posting_text to scratch `pt/`, copy files >1.5 KB.
- Workday detail from Git Bash: prefix `MSYS_NO_PATHCONV=1` or `/job/...` gets rewritten and curl returns 000.

## What is not working

- Page volume without sends: 31 rows, 16 undated. Do not add rows that are not real fits.
- National boards dry: 20 boards since 11-29 added 0 rows (12-03: SDC 0 openings, Medidata none, Allucent none, Blue Cross NC to `later` only).
- Grep `searches` and the store before trusting a find (12-03: Pfizer stats resurfaced, already sent).
- Weekday errors (11-27). Compute every weekday with Python before writing it.

## Targets

- Dec 4 Kite interview. Dec 5 Genentech CP oncology. Dec 11 Sanofi pools (+ Emmes, Cigna). Dec 18 St. Jude. Dec 31 BMS PMx, Henry Ford biostat, Manatt, Northwestern IS, Kaplan. Jan 8 J&J Market Access. Jan 14 AZ Statistics. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite outcome, United Therapeutics (January), Takeda master's seat, Emmes term, Kite grad, Corcept, Servier (Jan to Feb), Veristat and Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar), Medidata (March last cycle), Penumbra (Feb).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Kill: no Sanofi response by Dec 11.
- H12: small or mid biotechs post Q4 to January. Kill: none fitting by Jan 31.
- H23: a vanished Workday seat can be reposted. Kill: no repost by Dec 15 (recheck 12-05).
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending; no's inside 2. AG no at 8 weeks, 2 after interview. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H30: a named contact on a public list gets a reply. Kill: no use of the AZ contact by Jan 14.
- H33: grouping same-skill rows gets them sent. 1 of 2 Genentech sent. Kill: Genentech CP Dec 5 unsent at close.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. AG no weakens it; Kite decides. Kill: Kite no and a biostat-seat interview first.
- H36: sends happen 0 to 2 days before a close date; undated rows stall. Kill: an undated row sent with no date within 7 days of it.

## Exploration queue (never empty)

1. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
2. Recheck vanished req ids (due 12-05).
3. Premier Inc. and IQVIA US RWE interns; TriNetX, Veradigm (RWE data firms, not yet read).
4. Health plans not yet read: Kaiser national (non-R&E), Oscar (Jan), BCBS Minnesota (Eagan enterprise data intern last cycle).
5. Non-genomics MS seat trackers (CompBioJobs-type).

## Notes to self

- Kite leads `start` until she records an outcome; AG is closed (rejected 12-02).
- Board keys: Astellas `astellascareers.jobs/jobs/?q=intern`; Mayo `jobs.mayoclinic.org/search-jobs/<q>` (browser). Merck `msd.wd5` `SearchJobs`; GSK `gsk.wd5` `GSKCareers`; Pfizer `pfizer.wd1` `PfizerCareers`; Servier `jobs.servier.com/search/?q=intern`; Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Denali `dnli.wd1` `Internships`; Emmes iCIMS `careers.emmes.com/jobs`; Highmark `highmarkhealth.wd1` `highmark`; Humana `humana.wd5` `Humana_External_Career_Site`; Kite `gilead.wd1` `kitepharmacareers`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`. Workable API (POST `/api/v3/accounts/<slug>/jobs`): `statistics-and-data-corporation-sdc`, `allucent`. Medidata `medidata.com/en/careers/job-search/`. Blue Cross NC `bluecrossnc.com/careers/student-positions`.
- Helpers: copy the newest kenzie scratchpad (has build*.py, finish*.py, wdall.sh); `py -3`; LF, indent 2.

## Proposed core changes

- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist).
- Step 3.4 (three national boards a night): 20 boards, 0 fits since 11-29; propose one a night until January.
- `sweep_boards.py`: add the Workday tenants above, Emmes (iCIMS), Servier, Astellas, SDC and Allucent (Workable).
- `kenzie-done.json` is empty while the store holds 30; decide whether the hand file still matters.
