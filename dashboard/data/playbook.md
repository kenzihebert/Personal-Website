# Research playbook

**v64, 2026-12-02.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only. Trials, devices, health analytics; genomics last. No location limit (11-10).

## Governing metric

Rows unsent 7+ runs: 28 of 31 on 12-02 (27/32 12-01). Up because two 11-25 rows aged in; one row left by a send.
Sends last 7 days: 1 (Genentech CP obesity, 12-01, one day before close); last 14: 6. Store: 30 sent, 21 waiting, 2 interviews, 7 rejected (Amgen grad DS 12-01).
9 unsent rows close inside 30 days. Next diagnosis Sat Dec 5 earliest (after Kite). If Emmes/Cigna unsent by Dec 11, escalate once with the cost (16 undated rows), then drop.
Do not reuse: self-dating, BMS batch, early-sends-convert, fast-no slow-yes, master's-plus-date, pharmacometrics bundle, Genentech pair, holiday pause, deadline-driven sends (12-02).

## Last Sunday review (11-29), carried

- Ranking right. Interviews came from CDM (Kite) and HEOR consulting (AG). Keep CDM, HEOR, RWE high.
- Underused: R Shiny/Tableau dashboards, survival analysis. Name them in CDM, health-analytics, Kaplan, St. Jude lines.
- Biggest lever: converting Kite. National probes one a night.
- Strategy-changers: Kite outcome (~Dec 18), any Sep/Oct reply by Dec 15.

## What is working (last confirmed 2026-12-02)

- `/api/apps` first every run; `cmp` against last run's copy (copy apps.json from the prior scratchpad first). 12-02 caught a send and a rejection.
- `wdall.sh` (12 tenants) nightly; diff by job path, not full line ("Posted N Days Ago" changes daily).
- `live.py` on the previous `kenzie.json`: 32/32 on 12-02.
- Browser: St. Jude (curl 404s on old path; use professional-development/internships/biostatistics.html), Xencor Dayforce (wait 3 s, JS list titles), CHLA (type in the search box; /careers/jobs?search=intern).
- Sweep in background (25+ min, silent). Wait for the task notice. fetch_posting_text to scratch `pt/`, copy files >1.5 KB.

## What is not working

- Page volume without sends: 31 rows, 16 undated. Do not add rows that are not real fits.
- National boards dry: Merck, GSK, Pfizer, Everest, PSI, Servier, Cleveland Clinic, Fortrea, United Therapeutics, Mayo, Medpace (12-02) added 0.
- Grep `searches` before trusting the queue (12-01 StatTrak lesson).
- Weekday errors (11-27). Compute every weekday with Python before writing it.

## Targets

- Dec 4 Kite interview. Dec 5 Genentech CP oncology. Dec 11 Sanofi pools (+ Emmes, Cigna by the 12-02 change). Dec 18 St. Jude. Dec 31 BMS PMx, Henry Ford biostat, Manatt, Northwestern IS, Kaplan. Jan 8 J&J Market Access. Jan 14 AZ Statistics. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite and AG outcomes, United Therapeutics (January), Takeda master's seat, Emmes term, Kite grad, Corcept, Servier (Jan to Feb), Veristat and Wake Forest BERD (Jan to Feb), Kaiser R&E (Feb to Mar), Penumbra (Feb).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Kill: no Sanofi response by Dec 11.
- H12: small or mid biotechs post Q4 to January. Kill: none fitting by Jan 31.
- H23: a vanished Workday seat can be reposted. Kill: no repost by Dec 15 (recheck 12-05).
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending; no's inside 2. Amgen grad DS no came at 9 weeks (weakens it). Kill: no new outcome on a Sep/Oct send by Dec 15.
- H30: a named contact on a public list gets a reply. Kill: no use of the AZ contact by Jan 14.
- H33: grouping same-skill rows gets them sent. 1 of 2 Genentech sent. Kill: Genentech CP Dec 5 unsent at close.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: a biostat-seat interview before any new CDM/HEOR one.
- H36 (new): sends happen 0 to 2 days before a close date; undated rows stall. Kill: an undated row sent with no date within 7 days of it.
- H34 killed 12-02: a send landed in interview week.

## Exploration queue (never empty)

1. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
2. Recheck vanished req ids (due 12-05).
3. Statistics Collaborative own careers page; Premier Inc. and IQVIA US RWE interns.
4. Health plans not yet read: Kaiser national (non-R&E), Centene analytics (sent once), Molina, Oscar.
5. CompBioJobs-type trackers for non-genomics MS seats.

## Notes to self

- Interviews lead `start` item 2: Kite Fri Dec 4 5:30 pm, then AG, until she records an outcome.
- Board keys: Astellas `astellascareers.jobs/jobs/?q=intern` (DirectEmployers; also `myjobs.adp.com/astellas/cx`), no Workday; Mayo `jobs.mayoclinic.org/search-jobs/<q>` (browser; curl empty). Merck `msd.wd5` `SearchJobs`; GSK `gsk.wd5` `GSKCareers`; Pfizer `pfizer.wd1` `PfizerCareers`; Servier `jobs.servier.com/search/?q=intern`; Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Quanticate Workable; Denali `dnli.wd1` `Internships`; Emmes iCIMS `careers.emmes.com/jobs`; Highmark `highmarkhealth.wd1` `highmark`; Humana `humana.wd5` `Humana_External_Career_Site`; Parexel `parexel.wd1` `Parexel_External_Careers`; Dexcom `dexcom.wd1` `Dexcom`; Lilly `lilly.wd115` `CMP`; Kite `gilead.wd1` `kitepharmacareers`; BMS `bristolmyerssquibb.wd5` `BMS`; Sanofi `sanofi.wd3` `SanofiCareers`; Regeneron `regeneron.wd1` `Careers`; Genentech `roche.wd3` `ROG-A2O-GENE`.
- Helpers: latest scratchpad with build*.py; copy forward. `py -3`; LF, indent 2.

## Proposed core changes

- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist).
- Step 3.4 (three national boards a night): 17 boards, 0 fits since 11-29; propose one a night until January.
- `sweep_boards.py`: add the Workday tenants above, Emmes (iCIMS), Servier, Astellas.
- `kenzie-done.json` is empty while the store holds 30; decide whether the hand file still matters.
