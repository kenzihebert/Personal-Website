# Research playbook

**v63, 2026-12-01.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only. Trials, devices, health analytics; genomics last. No location limit (11-10).

## Governing metric

Rows unsent 7+ runs: 27 of 32 on 12-01 (27/33 11-30, 26 11-29). Flat only because a row vanished.
Sends last 7 days: 0; last 14: 5. Store byte-identical since 11-23: 29 sent, 21 waiting, 2 interviews, 6 rejected.
11-30 and 12-01 were watch nights. 10 unsent rows close inside 30 days as of 12-01. Next diagnosis Sat Dec 5 at the earliest, after Kite. If no send by Dec 6, the 12-07 item is the Dec 18 / Dec 31 cluster with figures.
Do not reuse: self-dating, BMS batch, early-sends-convert, fast-no slow-yes, master's-plus-date, pharmacometrics bundle, Genentech pair (11-27/28), holiday pause (11-29).

## Last Sunday review (11-29), carried

- Ranking right. Both interviews came from CDM (Kite) and HEOR consulting (AG); none yet from a big-pharma biostat seat. Keep CDM, HEOR, RWE high.
- Underused: R Shiny/Tableau dashboards, survival analysis. Name them in CDM, health-analytics, Kaplan `detail` lines.
- Biggest lever: converting Kite. National probes cut to one a night.
- Strategy-changers: Kite outcome (~Dec 18), StatTrak 2027 list, any Sep/Oct reply by Dec 15.

## What is working (last confirmed 2026-12-01)

- `/api/apps` first every run; read `note` (interview times live there). `cmp` against last run's copy.
- `wd.py host tenant site "q"` nightly for 12 tenants via `wdall.sh`; diff against last run's `wdall.txt`. Kite times out sometimes: retry once.
- `live.py` on the previous `kenzie.json`: 32/33 on 12-01 (BMS R1608944 gone; confirm 403s in the browser); diff against last `live.txt`.
- Browser for St. Jude (curl gets 490 bytes), Xencor Dayforce (wait 3 s), CHLA.
- Sweep in background (25+ min, silent). Never copy old `sweep.log` forward; wait for the task notice (12-01 misread). Write scripts meanwhile with the Write tool. fetch_posting_text to scratch `pt/`, copy non-stubs only.

## What is not working

- Page volume without sends: 32 rows, 8 quiet days. Do not add rows that are not real fits.
- National boards dry: Merck, GSK, Pfizer, Everest, PSI, Servier (11-29), Cleveland Clinic, Fortrea (11-30), United Therapeutics (12-01) added 0.
- Stale queue items: StatTrak 2027 was already read 11-23 (ledger `stattrak-2027-list`, answered). Grep `searches` before trusting the queue.
- Weekday errors (11-27). Compute every weekday with Python before writing it.

## Targets

- Dec 2 and 5 Genentech CP. Dec 4 Kite interview. Dec 11 Sanofi pools. Dec 18 St. Jude. Dec 31 BMS PMx x2, Henry Ford biostat, Manatt, Northwestern IS, Kaplan. Jan 8 J&J Market Access. Jan 14 AZ Statistics. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite and AG outcomes, United Therapeutics Workday (January), Takeda master's seat, Emmes term, Kite grad, Corcept, Servier (Jan to Feb), Veristat and Wake Forest BERD (Jan to Feb), Kaiser R&E (Feb to Mar), Penumbra (Feb).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Kill: no Sanofi response by Dec 11.
- H12: small or mid biotechs post Q4 to January. Kill: none fitting by Jan 31.
- H23: a vanished Workday seat can be reposted. Kill: no repost by Dec 15 (recheck 12-05).
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending; no's inside 2. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H30: a named contact on a public list gets a reply. Kill: no use of the AZ contact by Jan 14.
- H33: grouping same-skill rows gets them sent. Kill: Genentech CP Dec 2 unsent at close.
- H34: interview weeks stop sends. Kill: a send logged Nov 28 to Dec 4.
- H35: CDM and HEOR seats convert to interviews better than big-pharma biostat seats. Kill: a biostat-seat interview before any new CDM/HEOR one.

## Exploration queue (never empty)

1. CompBioJobs and similar trackers only for non-genomics MS seats (StatTrak 2027 is done).
2. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
3. Recheck vanished req ids (due 12-05).
4. Astellas: astellas.wd1 Astellas, Astellas_External, Astellas_Careers, External, AstellasCareers all 422. Read its careers page in the browser to get the real host.
5. Medpace US biostatistics; Statistics Collaborative own careers page; Premier Inc. and IQVIA US RWE interns.

## Notes to self

- Interviews lead `start` item 2: Kite Fri Dec 4 5:30 pm, then AG, until she records an outcome.
- Grep the ledger (`searches` by id; `postings` by URL) before any search.
- Board keys (new 11-29): Merck `msd.wd5` `SearchJobs`; GSK `gsk.wd5` `GSKCareers`; Pfizer `pfizer.wd1` `PfizerCareers`; Servier `jobs.servier.com/search/?q=intern&locale=en_US` (SuccessFactors). Earlier: Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Quanticate Workable `quanticate`; Denali `dnli.wd1` `Internships`; Emmes iCIMS `careers.emmes.com/jobs`; Highmark `highmarkhealth.wd1` `highmark`; Humana `humana.wd5` `Humana_External_Career_Site`; Parexel `parexel.wd1` `Parexel_External_Careers`; Dexcom `dexcom.wd1` `Dexcom`; Lilly `lilly.wd115` `CMP`; Kite `gilead.wd1` `kitepharmacareers`; BMS `bristolmyerssquibb.wd5` `BMS`; Sanofi `sanofi.wd3` `SanofiCareers`; Regeneron `regeneron.wd1` `Careers`; Genentech `roche.wd3` `ROG-A2O-GENE`.
- Helpers: latest scratchpad with build*.py; copy forward. `py -3`; LF, indent 2.

## Proposed core changes

- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist).
- Step 3.4 (three national boards a night) has gone 15 boards with 0 fits; propose one a night until January.
- `sweep_boards.py`: add the Workday tenants above, Emmes (iCIMS), Servier.
- `fetch_posting_text.py`: never overwrite an existing body with a stub.
- `kenzie-done.json` is empty while the store holds 29; decide whether the hand file still matters.
