# Research playbook

**v72, 2026-12-10.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 28 of 34 on 12-10 (25 of 31 on 12-09). New fits 12-10: Merck QP2 (closes 12-12), Vertex CP/PMx (Jan 15), Kaiser Clinical Consulting Master's (no term stated).
Sends last 7 days: 1 (Sanofi Cambridge 12-07). Store unchanged since 12-08: 31 sent, 21 waiting, 2 interviews (Kite final, Dexcom via YUPRO), 8 rejected.
Tonight's diagnosis: December seats close fast (Merck up 3 days); send Merck by 12-12 on the Dec 1 clinical pharmacology letter.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost, St. Jude mentor, short windows.

## What is working

- `/api/apps` first every run; diff by row `id` and `updated`. 12-10: no change.
- `live.py` (curl; Workday cxs end dates; eightfold `api/apply/v2/jobs/<id>`; greenhouse boards-api) on the previous `kenzie.json`: 31/31 live 12-10.
- `wd.py host tenant site query` via curl (Python urllib fails on an expired cert chain) for GSK, Sanofi, Regeneron, BMS, Genentech, Vertex, Amgen: sort by "Posted Today/Yesterday" to spot new reqs fast.
- Git Bash mangles `/job/...` args: set `MSYS_NO_PATHCONV=1` and `PYTHONIOENCODING=utf-8`.
- Sweep's new-row diff still finds the real fits (3 tonight, all from it); read every master's-eligible body.
- Browser: St. Jude, UNC Health, Mount Sinai, Hopkins, Penn.

## What is not working

- Undated rows: 2 of 11 came down 12-08 with no date shown.
- National pharma and CRO boards mined out; hospital systems mostly dry too (Sinai, Hopkins, Penn 12-10; NYP 12-09 was admin-leaning).
- Web search returns old cycles; only for finding a board.
- Sweep: Regeneron `phb` handler returns zero rows; use `regeneron.wd1` `Careers`.
- Sweep takes 12 minutes; start it first, in the background.
- Scratchpad helpers wiped between runs; rebuild live.py, wd.py, wdjob.py, build.py (small).

## Targets

- Kite final (offers mid-December). Dexcom recruiter call. Dec 11 Sanofi Swiftwater. Dec 12 Merck QP2. Dec 17 Genentech CP obesity. Dec 18 St. Jude. Dec 31 BMS CP&PMx, Henry Ford biostat, Manatt, Kaplan. Jan 5 UNC Health AIP. Jan 14 AZ Statistics. Jan 15 Vertex SP and CP. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite and Dexcom outcomes, GSK US summer stats seats (nightly), Kaiser Master's Intern term, United Therapeutics (January), Takeda master's seat, Servier, Veristat and Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Kill: no reply from any warm lead by Jan 15.
- H12b: big biotechs post a second wave in December. Supported 12-08 to 12-10 (Vertex x2, BMS, Merck). Kill: no fitting post Dec 11 to Jan 15.
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no.
- H39: a named mentor gets St. Jude sent by Dec 18. Kill: unsent at Dec 18.
- H40: sibling letter gets Genentech CP obesity sent by Dec 17. Kill: unsent at Dec 17.
- H41: large private health systems post graduate summer programs in December. 1 of 6 read (NYP). Kill: no second by Jan 15.
- H42: December clinical pharmacology seats take MS students (Merck, Vertex, BMS, Genentech). Kill: Merck unsent at 12-12 and no send from the family by Dec 31.

## Exploration queue (never empty)

1. Northwell (re-read), Cleveland Clinic research (non-admin), Intermountain research: December graduate programs (H41).
2. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
3. UNC Lineberger and Gillings summer roles beyond peopleadmin.
4. Novant, Baylor Scott & White, DCRI: find the real ATS.
5. Health plans not yet read: BCBS Minnesota, Kaiser national (non-R&E) beyond Pasadena.

## Notes to self

- Kite leads `start` until she records an outcome; Dexcom shares item 1 until the call is done.
- `start` needs three items; 12-09 shipped two.
- Board keys: GSK `gsk.wd5` `GSKCareers`; Regeneron `regeneron.wd1` `Careers`; UNC Health `jobs.unchealthcare.org` (browser); NYP `careers.nyp.org` (Phenom); Hopkins `jobs.hopkinsmedicine.org/jobs/?search_term=intern`; Penn Medicine `careers.pennmedicine.org/search/jobs?q=intern`; Mount Sinai `careers.mountsinai.org/jobs?keywords=intern`; UNC-CH `unc.peopleadmin.com`; BD `bdx.wd1` `EXTERNAL_CAREER_SITE_USA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Veristat `veristat.wd503`; Emmes `careers.emmes.com/jobs`; Fortrea (Phenom); Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Vertex `vrtx.wd501` `vertex_careers`; BMS `bristolmyerssquibb.wd5` `BMS`.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC-CH is public; UNC Health AIP seats mostly name the State as legal employer. Decide whether Unified Quality stays.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national boards mined out; replace with one large private health system a night.
- `sweep_boards.py`: fix Regeneron (Workday), add GSK, Sanofi, BD, MGB, Emmes, NYP, Hopkins, Penn, Sinai.
- `kenzie-done.json` is empty while the store holds 31; does it still matter?
