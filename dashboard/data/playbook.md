# Research playbook

**v66, 2026-12-04.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 29 of 32 on 12-04 (30 of 31 on 12-03). First new fits in 7 runs tonight (3).
Sends last 7 days: 1; last 14: 5. Store: 30 sent, 21 waiting, 1 interview (Kite 12-04), 8 rejected.
Two unsent rows came down early tonight (J&J GMA, a month early; Northwestern IS, 4 weeks early). That was the diagnosis.
Next diagnosis: Kite outcome once recorded. If Emmes/Cigna unsent by Dec 11, escalate once with the cost, then drop.
Do not reuse: self-dating, BMS batch, early-sends-convert, fast-no slow-yes, master's-plus-date, PMx bundle, Genentech pair, holiday pause, deadline sends, AG-no/Kite prep, early pulls.

## Last Sunday review (11-29)

Ranking right; keep CDM, HEOR, RWE high. Underused: R Shiny/Tableau, survival analysis. Next review Sun 12-06.

## What is working (last confirmed 2026-12-04)

- `/api/apps` first every run; diff by row `id`. Byte-identical 12-03 to 12-04.
- `wdall.sh` (12 tenants) nightly; diff new paths, filter US intern/summer. 12-04 caught Genentech CP obesity combo (130711).
- `live.py` on the previous `kenzie.json`: caught 2 early pulls on 12-04. For a Workday 403, confirm with a `wd.py` title search before dropping.
- Warm-lead boards: UNC Health in the browser (`jobs.unchealthcare.org`, type `intern` in the box; the `keywords=` URL is ignored; curl gets 403). Found 2 AIP seats.
- Browser: St. Jude internships page, Xencor Dayforce, CHLA (`chla.org/careers` box).
- Sweep in background (25+ min, silent). Workday detail from Git Bash: prefix `MSYS_NO_PATHCONV=1`.

## What is not working

- Page volume without sends: 32 rows, most undated. Add only real fits.
- National big-pharma boards are mined out: 23 boards since 11-29, 0 rows. Health systems and warm-lead employers produced tonight's rows.
- Weekday errors (11-27). Compute every weekday with Python.

## Targets

- Dec 4 Kite interview. Dec 5 Genentech CP oncology. Dec 11 Sanofi pools (+ Emmes, Cigna). Dec 17 Genentech CP obesity combo. Dec 18 St. Jude. Dec 31 BMS PMx, Henry Ford biostat, Manatt, Kaplan. Jan 5 UNC Health AIP. Jan 14 AZ Statistics. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite outcome, GSK US summer stats seats (nightly, warm lead), United Therapeutics (January), Takeda master's seat, Emmes term, Servier (Jan to Feb), Veristat and Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar), Medidata (March), Penumbra (Feb).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Now three warm leads (Sanofi, GSK, UNC). Kill: no reply from any by Jan 15.
- H12: small or mid biotechs post Q4 to January. Kill: none fitting by Jan 31.
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending; no's inside 2. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H30: a named contact on a public list gets a reply. Kill: no use of the AZ contact by Jan 14.
- H33: grouping same-skill rows gets them sent. Kill: Genentech CP Dec 5 unsent at close.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kite decides. Kill: Kite no and a biostat-seat interview first.
- H36: sends happen 0 to 2 days before a close date. Kill: an undated row sent within 7 days of tonight's note.
- H23: a vanished Workday seat can be reposted. Kill: no repost by Dec 15.
- H37 (new): Workday and health-system reqs come down before their stated date. Kill: no further early pull among dated rows by Dec 31.

## Exploration queue (never empty)

1. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
2. UNC Lineberger and Gillings summer roles beyond peopleadmin; UNC Health REX research.
3. Premier Inc. and IQVIA US RWE interns.
4. Health plans not yet read: Kaiser national (non-R&E), Oscar (Jan), BCBS Minnesota.
5. Other health-system summer administrative programs with master's analytics seats (Duke Health, Atrium, Novant, Sutter; check ownership first).

## Notes to self

- Kite leads `start` until she records an outcome.
- Board keys: GSK `gsk.wd5` `GSKCareers` (nightly); UNC Health `jobs.unchealthcare.org` (browser), AIP page `uncmedicalcenter.org/uncmc/careers/search-jobs/administrative-internship-program/` (browser); UNC-Chapel Hill `unc.peopleadmin.com/postings/search`; BD `bdx.wd1` `EXTERNAL_CAREER_SITE_USA`; Mass General Brigham `massgeneralbrigham.wd1` `MGBExternal`; Mayo `jobs.mayoclinic.org/search-jobs/<q>`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Denali `dnli.wd1` `Internships`; Emmes `careers.emmes.com/jobs`; Highmark `highmarkhealth.wd1` `highmark`; Humana `humana.wd5` `Humana_External_Career_Site`; Kite `gilead.wd1` `kitepharmacareers`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`.
- Helpers: copy the newest kenzie scratchpad (build*.py, finish*.py, wdall.sh); `py -3`; LF, indent 2.

## Proposed core changes

- UNC (step 2b, added 12-03) conflicts with rule 3: UNC-Chapel Hill is public and UNC Health is state-owned. Tonight's two seats are employed by NC Health, a private subsidiary, so they were listed. Confirm whether UNC-Chapel Hill (public) seats should be listed too.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA now closed).
- Step 3.4: national big-pharma boards are mined out; replace with one health system or warm-lead employer a night.
- `sweep_boards.py`: add GSK, BD, Mass General Brigham, the Workday tenants above, Emmes (iCIMS), SDC and Allucent (Workable).
- `kenzie-done.json` is empty while the store holds 30; does it still matter?
