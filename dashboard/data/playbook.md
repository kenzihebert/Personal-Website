# Research playbook

**v75, 2026-12-13 (Sunday review).** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 27 of 34 on 12-13 (same as 12-12). Sends last 7 days: 1. Store 12-13: 31 sent, 19 waiting, 3 interviews (Kite final, J&J SDS HireVue in 12-12, Dexcom via YUPRO), 9 rejected. By month: Sep 5, Oct 13, Nov 11, Dec 2.
All 4 interviews ever: trials, device, HEOR. Health plans 0 for 3.
Diagnosis stands from 12-12 (five-row shortlist). 12-13: 0 of 5 sent, day 1. Next run: report movement only. If Genentech CP passes Dec 17 unsent, say it once with the cost, then watch.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost, St. Jude mentor, short windows, Merck cost, page too long.

## Sunday review (12-13)

- Ranking still right? Yes. Interviews came only from trials, device and HEOR seats; plans 0 for 3. Plans stay but sit below.
- Underused skill: survival analysis and risk prediction (recurrence model, Brier/AUC). St. Jude, Kaplan and BioMarin all name it; details should lead with it.
- Biggest thing between her and an offer: conversion of the 3 live interviews, then send rate. Tonight touched neither beyond reminders; the page cannot do more for interviews.
- Kill: nightly national big-pharma board probing. 12 runs, 1 find (BioMarin came from the sweep). Replace with one private health system or plan a night, max 3 boards.
- Observables that change strategy: (1) Kite offer or no; (2) Genentech CP and St. Jude sent by Dec 18 or not; (3) any reply on a Sep/Oct send by Dec 31.

## What is working

- `/api/apps` first every run; diff by row `updated`. Apply `overrides` (`tick-<id>`) to outcomes before counting (Stryker).
- Liveness: Workday cxs GET `https://<host>/wday/cxs/<tenant>/<site>/job/<path>` gives start/end dates; eightfold `api/apply/v2/jobs/<id>`; Phenom `"status":200`. "No longer available", "survey is closed" are template strings on Emmes, Medpace, Jefferson REDCap: ignore. 34/34 live 12-13.
- Close dates re-read at source every Sunday: St. Jude (browser), GEMS, Ferguson, Manatt (Greenhouse API), Henry Ford REDCap text, StatTrak list (Kaplan, Jefferson, Takeda), UNC AIP page (browser, expand Application Details).

## What is not working

- Python urllib fails (expired CA cert): use curl in every helper.
- Sweep takes ~18 min; start it first in background with a Monitor on file mtime.
- Web search returns old cycles; one search a run at most.
- Scratchpad helpers wiped between runs; rebuild live.py, wd.py, build.py with curl.

## Targets

- Dec 17 Genentech CP obesity. Dec 18 St. Jude. Dec 24 Genentech Perturb-seq. Dec 31 BMS CP&PMx, Henry Ford, Manatt, Kaplan. Jan 2 NYP. Jan 4 St. Jude last review. Jan 5 UNC Health. Jan 14 AZ. Jan 15 Vertex x2. Jan 25 GEMS. Jan 29 SPH fair. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: GSK US summer stats seats, Takeda master's seat, United Therapeutics (January), Servier, Veristat, Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Kill: no reply from any warm lead by Jan 15.
- H12b: big biotechs post a second wave in December. Kill: no fitting post Dec 12 to Jan 15 (12-12, 12-13 dry).
- H25: big-pharma master's stats tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending. Kill: no new outcome on a Sep/Oct send by Dec 31.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no.
- H41: private health systems and plans post grad summer seats in December. Kill: none sent by Jan 15.
- H43: a five-row shortlist raises sends. Kill: fewer than 2 of the five sent by Dec 19.

## Exploration queue (never empty)

1. Other Blues: Premera, Regence, Excellus (real ATS not yet found).
2. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
3. UNC Lineberger and Gillings summer roles beyond peopleadmin.
4. Novant, ChristianaCare, Nemours: find the real ATS.
5. Denali, Xencor, CHLA job lists: find the real ATS links.

## Notes to self

- `start` item 1: interviews first until outcomes are recorded; then the five.
- Board keys: Point32Health `point32health.wd5` `THP`; Sarepta `sarepta.wd5` `sarepta_external`; argenx `argenx.wd3` `External_Careers`; Banner `bannerhealth.wd108` `Careers`; BSW `jobs.bswhealth.com` (Phenom); EMD `careers.emdgroup.com/us/en` (Phenom, mostly Europe); HCSC `hcsc.wd1` `HCSC_External`; Dana-Farber `danafarber.wd5` `dana-farber`; GSK `gsk.wd5` `GSKCareers`; Regeneron `regeneron.wd1` `Careers`; UNC Health `jobs.unchealthcare.org/search/jobs?q=intern` (browser); NYP `nyp.wd1` `nypcareers`; Northwell (browser); BCBSMA `bcbsma.wd5` `BCBSMA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Fortrea `fortrea.wd1` `Fortrea`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Vertex `vrtx.wd501` `vertex_careers`; BMS `bristolmyerssquibb.wd5` `BMS`.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC Health's own AIP page says it is owned by the State of North Carolina. Decide whether both seats stay.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national pharma boards mined out; replace with one private health system or Blue plan a night.
- `sweep_boards.py`: add GSK, Sanofi, MGB, Emmes, NYP, Northwell, BCBSMA, HCSC; fix Regeneron (Workday).
