# Research playbook

**v71, 2026-12-09.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 25 of 31 on 12-09. New fits 12-09: NYP graduate program (admin-leaning), Fortrea AIML intern (remote, MS stats).
Sends last 7 days: 1 (Sanofi Cambridge 12-07). Store 12-09 unchanged since 12-08: 31 sent, 21 waiting, 2 interviews (Kite final, Dexcom via YUPRO), 8 rejected.
Tonight's diagnosis: Genentech CP obesity combos (Dec 17) is the cheapest send; reuse the Dec 1 sibling letter. St. Jude mentor letter stays in the week list; escalate St. Jude once 12-15 if unsent.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost, St. Jude mentor.

## What is working

- `/api/apps` first every run; diff by row `id` and `updated`. 12-09: no change.
- `live.py` (curl; Workday cxs for end dates; eightfold `api/apply/v2/jobs/<id>`) on the previous `kenzie.json`: 29/29 live 12-09. Text flags on non-Workday pages are noisy; confirm the title in the body instead.
- `wd.py host tenant site query` (Workday cxs search, paged) for GSK, Sanofi, Regeneron, BMS: fast, reliable.
- Browser: St. Jude, UNC Health (`jobs.unchealthcare.org/search/jobs?q=grad+student`), NYP (`careers.nyp.org`, search box; Phenom), Xencor Dayforce, CHLA.
- Workday reposts change title and posted date under the same req (BMS R1608952 12-07): keep the row id, update title.

## What is not working

- Undated rows: 2 of 11 came down 12-08 with no date ever shown.
- National pharma and CRO boards mined out: 38 boards since 11-29, 0 rows. Hospital systems still yield (NYP 12-09).
- Web search returns old cycles; useful to find a board, never as a source.
- Sweep: Regeneron `phb` handler returns zero rows (site moved to a Next.js front end with a bot check); `regeneron.wd1` `Careers` works. Fix the key in `sweep_boards.py`.
- Scratchpad helpers wiped between runs; rebuild live.py, wd.py, build.py (small).

## Targets

- Kite final (offers mid-December). Dexcom recruiter call. Dec 11 Sanofi Swiftwater. Dec 17 Genentech CP obesity. Dec 18 St. Jude. Dec 31 BMS CP&PMx, Henry Ford biostat, Manatt, Kaplan. Jan 5 UNC Health AIP. Jan 14 AZ Statistics. Jan 15 Vertex SP. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite and Dexcom outcomes, GSK US summer stats seats (nightly), NYP biostatistician graduate internship (ran summer 2026; not posted for 2027), United Therapeutics (January), Takeda master's seat, Servier, Veristat and Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Three warm leads. Kill: no reply from any by Jan 15.
- H12b: big biotechs post a second wave in December (Vertex, BMS). Kill: no fitting December post elsewhere by Jan 15.
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no.
- H36: sends happen 0 to 7 days before a close date. Kill: an undated row sent within 7 days of a note.
- H39: a named mentor gets St. Jude sent by Dec 18. Kill: unsent at Dec 18.
- H40: a sibling application cuts send cost; Genentech CP obesity combos goes out by Dec 17. Kill: unsent at Dec 17.
- H41: large private academic health systems post graduate summer programs in December (NYP 12-09). Kill: no second one by Jan 15.

## Exploration queue (never empty)

1. Mount Sinai, Northwell (re-read), Penn Medicine, Johns Hopkins Health System: December graduate summer programs (H41).
2. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
3. UNC Lineberger and Gillings summer roles beyond peopleadmin.
4. Novant, Baylor Scott & White, DCRI: find the real ATS.
5. Health plans not yet read: Kaiser national (non-R&E), BCBS Minnesota.

## Notes to self

- Kite leads `start` until she records an outcome; Dexcom shares item 1 until the call is done.
- Board keys: GSK `gsk.wd5` `GSKCareers`; Regeneron `regeneron.wd1` `Careers`; UNC Health `jobs.unchealthcare.org` (browser); NYP `careers.nyp.org` (browser, Phenom); UNC-CH `unc.peopleadmin.com/postings/search`; BD `bdx.wd1` `EXTERNAL_CAREER_SITE_USA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Denali `dnli.wd1` `Internships`; Emmes `careers.emmes.com/jobs`; Fortrea `careers.fortrea.com` (Phenom, browser); Kite `gilead.wd1` `kitepharmacareers`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Dexcom `dexcom.wd1` `Dexcom`; Vertex `vrtx.wd501` `vertex_careers`; BMS `bristolmyerssquibb.wd5` `BMS`; GE HealthCare `gehc.wd5` `GEHC_ExternalSite`.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC-CH is public; UNC Health AIP seats mostly name the State as legal employer (Strategy Analytics names NC Health). Decide whether Unified Quality stays.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national pharma boards mined out; replace with one large private health system a night.
- `sweep_boards.py`: fix Regeneron (Workday), add GSK, Sanofi, BD, MGB, Dexcom grad seats, the Workday tenants above, Emmes (iCIMS), NYP (browser).
- `kenzie-done.json` is empty while the store holds 31; does it still matter?
