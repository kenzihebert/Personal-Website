# Research playbook

**v76, 2026-12-14.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 27 of 34 on 12-14 (flat three nights). Sends last 7 days: 0; last 14: 2. Store unchanged since 12-12: 31 sent, 19 waiting, 3 interviews (Kite final, J&J SDS HireVue in, Dexcom via YUPRO), 9 rejected.
All 4 interviews ever: trials, device, HEOR. Health plans 0 for 3.
Shortlist (H43) day 2: 0 of 5 sent. 12-14 start said movement only, and named Genentech as the one to send if only one goes out.
Next run (12-15): movement only. 12-18 run: if Genentech CP passed unsent, say it once with the cost (a closed $52/hr master's pharmacometrics seat), then watch.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost, St. Jude mentor, short windows, Merck cost, page too long, five-row shortlist.

## What is working

- `/api/apps` first every run; diff by row `updated`. Apply `overrides` (`tick-<id>`) to outcomes before counting (Stryker).
- Liveness: Workday cxs GET `https://<host>/wday/cxs/<tenant>/<site>/job/<path>` gives start/end dates; eightfold `api/apply/v2/jobs/<id>`; Phenom `"status":200` or title count. "No longer available", "survey is closed", "not found" are template strings on Emmes, Medpace, Jefferson REDCap, Daiichi: check title present instead. 34/34 live 12-14.
- Body beats Workday endDate: Vertex CP/PMx shows end 2027-01-20 on Workday but the body says deadline January 15; page keeps Jan 15.
- Browser on a "BLOCKED" landing page, then JS-list its links: found Denali's real ATS 12-14 (`dnli.wd1` site `Internships`). Do the same for Xencor and CHLA.

## What is not working

- Python urllib fails (expired CA cert): use curl in every helper; set PYTHONIOENCODING=utf-8 (Workday titles break cp1252).
- Sweep takes ~18 min and prints nothing until done; start it first in background and watch the output file mtime.
- Web search returns old cycles; one search a run at most.
- Scratchpad helpers wiped between runs; rebuild live.py, wd.py, build.py with curl.
- Xencor careers page renders no job list in the browser either.

## Targets

- Dec 17 Genentech CP obesity. Dec 18 St. Jude. Dec 24 Genentech Perturb-seq. Dec 31 BMS CP&PMx, Henry Ford, Manatt, Kaplan. Jan 2 NYP. Jan 4 St. Jude last review. Jan 5 UNC Health. Jan 14 AZ. Jan 15 Vertex x2. Jan 25 GEMS. Jan 29 SPH fair. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: GSK US summer stats seats, Takeda master's seat, United Therapeutics (January), Servier, Veristat, Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Kill: no reply from any warm lead by Jan 15.
- H12b: big biotechs post a second wave in December. Kill: no fitting post Dec 12 to Jan 15 (12-12, 12-13, 12-14 dry).
- H25: big-pharma master's stats tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending. Kill: no new outcome on a Sep/Oct send by Dec 31.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no.
- H41: private health systems and plans post grad summer seats in December. Kill: none sent by Jan 15.
- H43: a five-row shortlist raises sends. Kill: fewer than 2 of the five sent by Dec 19 (0 of 5 on 12-14).

## Exploration queue (never empty)

1. Other Blues: Regence/Cambia, Excellus (real ATS not yet found; Premera read 12-14, no intern).
2. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
3. UNC Lineberger and Gillings summer roles beyond peopleadmin.
4. Novant, ChristianaCare, Nemours: find the real ATS (guessed Workday tenants 500 on 12-14).
5. Xencor, CHLA: find the real ATS links (Denali done 12-14).

## Notes to self

- `start` item 1: interviews first until outcomes are recorded; then the five.
- Board keys: Denali `dnli.wd1` `Internships`; Premera `premera.wd5` `Premera`; Point32Health `point32health.wd5` `THP`; Sarepta `sarepta.wd5` `sarepta_external`; argenx `argenx.wd3` `External_Careers`; Banner `bannerhealth.wd108` `Careers`; BSW `jobs.bswhealth.com` (Phenom); HCSC `hcsc.wd1` `HCSC_External`; Dana-Farber `danafarber.wd5` `dana-farber`; GSK `gsk.wd5` `GSKCareers`; Regeneron `regeneron.wd1` `Careers`; UNC Health `jobs.unchealthcare.org/search/jobs?q=intern` (browser); NYP `nyp.wd1` `nypcareers`; Northwell (browser); BCBSMA `bcbsma.wd5` `BCBSMA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Fortrea `fortrea.wd1` `Fortrea`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Vertex `vrtx.wd501` `vertex_careers`; BMS `bristolmyerssquibb.wd5` `BMS`.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC Health's own AIP page says it is owned by the State of North Carolina. Decide whether both seats stay.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national pharma boards mined out; replace with one private health system or Blue plan a night.
- `sweep_boards.py`: add GSK, Sanofi, MGB, Emmes, NYP, Northwell, BCBSMA, HCSC, Denali (`dnli.wd1` `Internships`, replaces the BLOCKED row); fix Regeneron (Workday).
