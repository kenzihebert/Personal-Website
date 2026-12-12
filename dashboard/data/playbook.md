# Research playbook

**v74, 2026-12-12.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 27 of 34 on 12-12 (27 of 36 on 12-11). Merck QP2 and Fortrea AIML died unsent overnight. The page is too long: that is the failure.
Sends last 7 days: 1. Store 12-12: 31 sent, 20 waiting, 3 interviews (Kite final, J&J SDS video, Dexcom via YUPRO), 8 rejected. By month: Sep 5, Oct 13, Nov 11, Dec 2.
All 4 interviews ever: trials, device, HEOR. Health plans 0 for 3.
Diagnosis 12-12: five-row shortlist (BioMarin, Genentech CP obesity, St. Jude, AZ stats, Vertex SP). Next run: report movement on the five, no new diagnosis unless the store changed.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost, St. Jude mentor, short windows, Merck cost.

## What is working

- `/api/apps` first every run; diff by row `id` and `updated`.
- Liveness on previous `kenzie.json`: Workday cxs end dates (caught NYP Jan 2), eightfold `api/apply/v2/jobs/<id>`, Phenom pages: read `"jobDetail":{"status":200` and the Workday `applyUrl`; "has been filled" text is template noise. Closed Workday req = cxs 403; filled Phenom = HTTP 410. 34/36 live 12-12.
- `wd.py host tenant site query` via curl; "intern" also matches "Internal", so filter titles. Sort by Posted Today/Yesterday.
- Phenom boards: `search-results?keywords=intern` HTML holds title + jobSeqNo; job page holds `applyUrl` (Workday).
- Git Bash: `MSYS_NO_PATHCONV=1`, `PYTHONIOENCODING=utf-8`.

## What is not working

- Undated rows die fast: Kaiser 1 day, Fortrea 3 days.
- Genentech's 12-10 and 12-11 batches: PhD, ML or lab, one genomics exception.
- Web search returns old cycles.
- Sweep takes 15+ minutes, prints nothing until done; start it first in the background and wait for its own completion notice.
- Scratchpad helpers wiped between runs; rebuild live.py, wd.py, wdjob.py, build.py.

## Targets

- Interviews: J&J SDS video (prep via Mueller), Kite final (mid-Dec), Dexcom recruiter call. Dec 17 Genentech CP obesity. Dec 18 St. Jude. Dec 24 Genentech Perturb-seq. Dec 31 BMS CP&PMx, Henry Ford, Manatt, Kaplan. Jan 2 NYP. Jan 5 UNC Health. Jan 14 AZ. Jan 15 Vertex x2. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: GSK US summer stats seats (nightly), Takeda master's seat, United Therapeutics (January), Servier, Veristat, Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Test now: Mueller before the J&J video. Kill: no reply from any warm lead by Jan 15.
- H12b: big biotechs post a second wave in December. Supported 12-08 to 12-11 (Vertex x2, BMS, Merck, Genentech, BioMarin batch). Kill: no fitting post Dec 12 to Jan 15.
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending. Supported: J&J SDS (sent 10-14, interview 12-10, 8 weeks). Kill: no new outcome on a Sep/Oct send by Dec 31.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no.
- H39: a named mentor gets St. Jude sent by Dec 18. Kill: unsent at Dec 18.
- H41: large private health systems and plans post graduate summer seats in December. 3 found (NYP, Northwell, BCBSMA). Kill: none sent by Jan 15.
- H42: December clinical pharmacology seats take MS students. Merck half of the kill met 12-12. Kill: no send from the family by Dec 31.
- H43: a five-row shortlist raises sends. Kill: fewer than 2 of the five sent by Dec 19.

## Exploration queue (never empty)

1. Other Blues: Premera, Regence, Excellus (guessed Workday keys empty), Point32Health `point32health.wd5` `THP` (not yet read).
2. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
3. UNC Lineberger and Gillings summer roles beyond peopleadmin.
4. Novant, ChristianaCare (Phenom returned nothing to a script), Nemours: find the real ATS.
5. Denali, Xencor, CHLA job lists: find the real ATS links (landing pages only 12-12).

## Notes to self

- `start` item 1: interviews first (J&J, Kite, Dexcom) until outcomes are recorded.
- Open now order: the five first, then fit, then date.
- Board keys: HCSC `hcsc.wd1` `HCSC_External`; Dana-Farber `danafarber.wd5` `dana-farber`; GuideWell Oracle `fa-etum-saasfaprod1` `CX_1`; GSK `gsk.wd5` `GSKCareers`; Regeneron `regeneron.wd1` `Careers`; UNC Health `jobs.unchealthcare.org/search/jobs?q=intern` (browser); NYP `careers.nyp.org` (Phenom, applies on `nyp.wd1` `nypcareers`); Northwell `jobs.northwell.edu/job-search-results/?keyword=intern` (browser); BCBSMA `careers.bluecrossma.org` (Phenom), `bcbsma.wd5` `BCBSMA`; Intermountain `imh.wd108` `IntermountainCareers`; Hopkins, Penn, Sinai (see v72); BD `bdx.wd1`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Emmes `careers.emmes.com/jobs`; Fortrea `fortrea.wd1` `Fortrea`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Vertex `vrtx.wd501` `vertex_careers`; BMS `bristolmyerssquibb.wd5` `BMS`.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC-CH is public; UNC Health AIP seats mostly name the State as legal employer. Decide whether Unified Quality stays.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national pharma boards mined out; replace with one large private health system or Blue plan a night.
- `sweep_boards.py`: fix Regeneron (Workday), add GSK, Sanofi, MGB, Emmes, NYP, Northwell, BCBSMA, HCSC.
