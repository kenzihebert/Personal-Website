# Research playbook

**v68, 2026-12-06.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 28 of 31 on 12-06 (Genentech CP onc closed unsent 12-05). No new fit tonight.
Sends last 7 days: 1; last 14: 3. Store unchanged: 30 sent, 21 waiting, 1 interview (Kite final), 8 rejected.
Tonight's diagnosis: two Sanofi closes Dec 11 where she has a mentor; send the Cambridge pool, then tell the contact.
Next: Kite outcome. If Emmes/Cigna unsent by Dec 11, escalate once with the cost, then drop.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool.

## Sunday review (12-06)

- Ranking right; keep CDM, HEOR, RWE, pharmacometrics high (Kite CDM, H35).
- Underused: survival analysis (St. Jude, Kaplan), R Shiny/Tableau (Highmark, Denali). Say so in details.
- Biggest gap: no offer yet; Kite final round is the closest. Tonight touched it (Kite leads start).
- Kill: nightly 3 national big-pharma boards (31 since 11-29, 0 rows). Replace with one health system or warm-lead employer.
- Strategy-changers: Kite offer; a Takeda or GSK master's seat; any warm-lead reply.
- Next review Sun 12-13.

## What is working (last confirmed 2026-12-06)

- `/api/apps` first every run; diff by row `id`. 12-06: no change.
- `wdall.sh` (12 tenants) nightly; diff new paths. Last fit 12-04 (Genentech CP obesity combo). Amgen can time out: rerun alone.
- `live.py` on the previous `kenzie.json`: 31/32 live on 12-06 (Genentech onc 403 after its date).
- UNC Health in the browser (`jobs.unchealthcare.org/search/jobs`, type `grad student`, Return). Read new AIP seats' Legal Employer line.
- Browser: St. Jude page, Xencor Dayforce, CHLA (`chla.org/careers` box).
- Sweep in background (25+ min, silent). Git Bash Workday calls: `MSYS_NO_PATHCONV=1`.

## What is not working

- Page volume without sends: 31 rows, most undated. Add only real fits.
- National boards mined out: 31 boards since 11-29, 0 rows (12-06: GE HealthCare, Intermountain, Thermo Fisher/PPD).
- Web search returns old cycles (Stryker RWE Virtual absent from Workday 12-06).

## Targets

- Kite final round (next week). Dec 11 Sanofi pools (+ Emmes, Cigna). Dec 17 Genentech CP obesity combo. Dec 18 St. Jude. Dec 31 BMS PMx, Henry Ford biostat, Manatt, Kaplan. Jan 5 UNC Health AIP. Jan 14 AZ Statistics. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite outcome, GSK US summer stats seats (nightly), United Therapeutics (January), Takeda master's seat, Servier (Jan to Feb), Veristat and Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar), Medidata (March), Penumbra (Feb).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Three warm leads. Kill: no reply from any by Jan 15.
- H12: small or mid biotechs post Q4 to January. Kill: none fitting by Jan 31.
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending; no's inside 2. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no and a biostat-seat interview first.
- H36: sends happen 0 to 2 days before a close date. Kill: an undated row sent within 7 days of tonight's note.
- H37: Workday and health-system reqs come down before their stated date. Kill: no further early pull by Dec 31.
- H38: naming a warm contact gets a pool row sent. Kill: Sanofi Cambridge pool unsent at Dec 11 close.

## Exploration queue (never empty)

1. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
2. UNC Lineberger and Gillings summer roles beyond peopleadmin; UNC Health REX research.
3. Novant, Baylor Scott & White, DCRI: find the real ATS (`bswhealth.wd5` fails).
4. Health plans not yet read: Kaiser national (non-R&E), Oscar (Jan), BCBS Minnesota.
5. HEOR consultancies: Trinity Life Sciences, Avalere, Cencora (PhD last check).

## Notes to self

- Kite leads `start` until she records an outcome.
- Board keys: GSK `gsk.wd5` `GSKCareers`; UNC Health `jobs.unchealthcare.org` (browser); UNC-CH `unc.peopleadmin.com/postings/search`; BD `bdx.wd1` `EXTERNAL_CAREER_SITE_USA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Mayo `jobs.mayoclinic.org/search-jobs/<q>`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Denali `dnli.wd1` `Internships`; Emmes `careers.emmes.com/jobs`; Highmark `highmarkhealth.wd1` `highmark`; Humana `humana.wd5` `Humana_External_Career_Site`; Kite `gilead.wd1` `kitepharmacareers`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Stryker `stryker.wd1` `StrykerCareers`; GE HealthCare `gehc.wd5` `GEHC_ExternalSite`; Intermountain `imh.wd108` `IntermountainCareers`; Thermo Fisher/PPD `thermofisher.wd5` `ThermoFisherCareers`.
- Helpers: copy the newest kenzie scratchpad (build*.py, finish*.py, log*.py, wdall.sh); `py -3`; LF, indent 2.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC-CH is public; UNC Health AIP seats show Legal Employer STATE (Dermatology posting 12-06). The two listed seats need the same check. Decide whether UNC Health rows stay.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national boards mined out; replace with one health system or warm-lead employer a night.
- `sweep_boards.py`: add GSK, BD, MGB, the Workday tenants above, Emmes (iCIMS), SDC and Allucent (Workable).
- `kenzie-done.json` is empty while the store holds 30; does it still matter?
