# Research playbook

**v77, 2026-12-20.** Rewritten every Sunday. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Store 12-20: 31 sent, 0 in 7 days, 1 in 14 days. 18 waiting, 3 interviews, 11 rejected (was 9 on 12-14).
Kite final interview Dec 22 stays start item 1 until an outcome lands.
Open rows: 39 after 12-20 (two added). All interviews ever: trials, device, HEOR. Health plans 0 for 3.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost, St. Jude mentor, short windows, Merck cost, page too long, five-row shortlist.

## What is working

- `kenzie_night.py gather` does the sweep, liveness and digest in ~4 min; judge only what it prints.
- Off-field list still hides fits: 12-20 it held AZ Implementation Science & Policy (epi listed, master's ok) and Amgen Global Development Biosimilars (trial rotation with biostat and data management). Read every grad-level pharma title in it on Sunday.
- Amgen Workday search: POST `amgen.wd1.myworkdayjobs.com/wday/cxs/amgen/Careers/jobs` with `searchText`.
- AZ eightfold: `api/pcsx/search?domain=astrazeneca.com&query=...` (the v2 jobs endpoint says not authorized).
- Body beats Workday endDate (Vertex Jan 15).

## What is not working

- TGen and CHLA careers pages sit behind a bot check in the browser too (12-20). Stop trying both; look for their real ATS hosts instead.
- Xencor careers page: no intern text, no job list (12-14, 12-20).
- Guessed search URLs for UNC Health (`/search-jobs?k=`) and St. Jude (`/jobs/all-jobs.html?q=`) are 404. UNC Health works at `jobs.unchealthcare.org/search/jobs?q=intern`.
- Sweep JSON failures 12-20: Applied Medical, Medpace, Certara. Zero rows: Stanford Health Care, Analysis Group, Exponent, Illumina, ICON, Genmab, Takeda. Genmab shows zero while three Genmab rows are open: check that handler.
- Web search returns old cycles; skip unless a named program needs a date.

## Targets

- Dec 22 Kite final. Dec 29 Mayo Platform. Dec 31 Henry Ford, Manatt, Kaplan. Jan 1 Genentech ECD. Jan 2 NYP. Jan 5 UNC Health x2. Jan 7 AZ (Alexion) stat programming. Jan 14 AZ statistics and AZ implementation science. Jan 15 Vertex x5. Jan 25 GEMS. Jan 29 SPH fair. Jan 31 Ferguson. Feb 15 Jefferson.
- Watch: GSK US summer stats seats, Takeda master's seat, United Therapeutics (January), Servier, Veristat, Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Kill: no reply from any warm lead by Jan 15.
- H12b: big biotechs post a second wave in December. Kill: no fitting post Dec 12 to Jan 15. Alive: AZ and Amgen posted fits Dec 18.
- H25: big-pharma master's stats tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending. Kill: no new outcome on a Sep/Oct send by Dec 31. Two new rejections this week count as outcomes.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no.
- H41: private health systems and plans post grad summer seats in December. Kill: none sent by Jan 15.

## Exploration queue (never empty)

1. Real ATS hosts for TGen and CHLA (browser blocked).
2. Fix sweep handlers for Medpace, Certara, Applied Medical (JSON errors) and Genmab (zero rows).
3. Other Blues: Regence/Cambia, Excellus.
4. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
5. Novant, ChristianaCare, Nemours: find the real ATS.

## Notes to self

- Start item 1: interviews first until outcomes are recorded.
- Board keys: Denali `dnli.wd1` `Internships`; Premera `premera.wd5` `Premera`; Point32Health `point32health.wd5` `THP`; Sarepta `sarepta.wd5` `sarepta_external`; argenx `argenx.wd3` `External_Careers`; Banner `bannerhealth.wd108` `Careers`; HCSC `hcsc.wd1` `HCSC_External`; Dana-Farber `danafarber.wd5` `dana-farber`; GSK `gsk.wd5` `GSKCareers`; Regeneron `regeneron.wd1` `Careers`; NYP `nyp.wd1` `nypcareers`; BCBSMA `bcbsma.wd5` `BCBSMA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Fortrea `fortrea.wd1` `Fortrea`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Vertex `vrtx.wd501` `vertex_careers`; BMS `bristolmyerssquibb.wd5` `BMS`; Amgen `amgen.wd1` `Careers`.
