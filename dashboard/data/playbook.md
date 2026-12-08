# Research playbook

**v70, 2026-12-08.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 25 of 29 on 12-08. First new fit in five nights: Vertex Statistical Programming (posted 12-07, closes 1-15).
Sends last 7 days: 2 (Genentech CP 12-01, Sanofi Cambridge 12-07). Store 12-08: 31 sent, 21 waiting, 2 interviews (Kite final; Dexcom Biostatistician Intern II via YUPRO Placement), 8 rejected.
Tonight's diagnosis: St. Jude Dec 18 needs a mentor-named cover letter; named Selukar. Escalate once 12-15 if unsent.
Next candidates: the 9 undated rows (two vanished tonight), Dec 31 cluster.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost.

## What is working

- `/api/apps` first every run; diff by row `id` and `updated`. 12-08: Sanofi Cambridge ticked 12-07; Dexcom hand row moved to interview with a question in its note. Answer note questions in start.
- `live.py` (curl, Workday cxs for end dates; eightfold `api/apply/v2/jobs/<id>`) on the previous `kenzie.json`: 28/31 live 12-08 (Highmark J288013 403 permission denied = gone; Denali R-1750 404).
- UNC Health in the browser: `jobs.unchealthcare.org/search/jobs?q=grad+student`; same two seats 12-08.
- Browser: St. Jude page, Hackensack Meridian (`jobs.hackensackmeridianhealth.org/search-jobs/intern`; its iCIMS redirects).
- Sweep in background (25+ min, silent). Git Bash: `py -3` (bare `python` fails outside repo), `MSYS_NO_PATHCONV=1`, `PYTHONIOENCODING=utf-8`.

## What is not working

- Undated rows: 2 of 11 came down 12-08 with no date ever shown. Say so in `start`; do not rank them up.
- National boards mined out: 38 boards since 11-29, 0 rows (12-08: Lumanity, Hackensack Meridian, Tandem, Oscar).
- Web search returns old cycles; useful only for vendor checks (YUPRO 12-08).
- Sweep: Regeneron board returned ZERO ROWS 12-08; check the key next run.
- Scratchpad helpers wiped between runs; rebuild live.py, build.py, ledger_upd.py (small).

## Targets

- Kite final (offers mid-December). Dexcom recruiter call (ask req number, employer of record). Dec 11 Sanofi Swiftwater. Dec 17 Genentech CP obesity. Dec 18 St. Jude. Jan 15 Vertex SP. Dec 31 BMS PMx, Henry Ford biostat, Manatt, Kaplan. Jan 5 UNC Health AIP. Jan 14 AZ Statistics. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite and Dexcom outcomes, GSK US summer stats seats (nightly), United Therapeutics (January), Takeda master's seat, Servier (Jan to Feb), Veristat and Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Three warm leads. Kill: no reply from any by Jan 15.
- H12: small or mid biotechs post Q4 to January. Kill: none fitting by Jan 31.
- H12b: big biotechs post a second wave in December (Vertex, BMS 20 seats on 12-07). Kill: no fitting December post elsewhere by Jan 15.
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending; no's inside 2. Dexcom (sent 10-26, call 12-07, 6 weeks) supports. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Weakened: Dexcom biostat seat reached a call. Kill: Kite no.
- H36: sends happen 0 to 7 days before a close date. Kill: an undated row sent within 7 days of tonight's note.
- H38 supported 12-08: Sanofi Cambridge pool sent 12-07, before close. Retire after Dec 11.
- H39: a named mentor in `start` gets St. Jude sent by Dec 18. Kill: unsent at Dec 18.

## Exploration queue (never empty)

1. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
2. UNC Lineberger and Gillings summer roles beyond peopleadmin; UNC Health REX research.
3. Novant, Baylor Scott & White, DCRI: find the real ATS (`bswhealth.wd5` fails).
4. Health plans not yet read: Kaiser national (non-R&E), BCBS Minnesota.
5. NYU Langone, Mount Sinai (Taleo `stgwehealny`), Northwell: research biostat summer seats.

## Notes to self

- Kite leads `start` until she records an outcome; Dexcom shares item 1 until the call is done.
- Board keys: GSK `gsk.wd5` `GSKCareers`; UNC Health `jobs.unchealthcare.org` (browser); UNC-CH `unc.peopleadmin.com/postings/search`; BD `bdx.wd1` `EXTERNAL_CAREER_SITE_USA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Mayo `jobs.mayoclinic.org/search-jobs/<q>`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Denali `dnli.wd1` `Internships`; Emmes `careers.emmes.com/jobs`; Kite `gilead.wd1` `kitepharmacareers`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Dexcom `dexcom.wd1` `Dexcom`; Vertex `vrtx.wd501` `vertex_careers`; Tandem `tandemdiabetes.wd12` `tandemdiabetes`; Lumanity iCIMS `uscareers-lumanity`; Oscar Greenhouse `oscar`; Stryker `stryker.wd1` `StrykerCareers`; GE HealthCare `gehc.wd5` `GEHC_ExternalSite`.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC-CH is public; UNC Health's Unified Quality seat and every other AIP seat name the State as legal employer (Strategy Analytics names NC Health). Decide whether Unified Quality stays.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national boards mined out; replace with one health system or warm-lead employer a night.
- `sweep_boards.py`: add GSK, BD, MGB, Dexcom grad seats, the Workday tenants above, Emmes (iCIMS), SDC and Allucent (Workable).
- `kenzie-done.json` is empty while the store holds 31; does it still matter?
