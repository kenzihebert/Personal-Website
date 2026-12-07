# Research playbook

**v69, 2026-12-07.** Rewritten every run. Hard cap 6 KB.

## Who this is for

MS Biostatistics, Michigan, May 2028. Summer 2027 internship with a return offer. Master's only.
Private sector only (UNC exception, see core changes). Trials, devices, health analytics; genomics last. No location limit.

## Governing metric

Rows unsent 7+ runs: 28 of 31 on 12-07. No new fit three nights running.
Sends last 7 days: 1; last 14: 1 (lowest two-week count yet). Store unchanged since 12-04: 30 sent, 21 waiting, 1 interview (Kite final), 8 rejected.
Tonight: escalated the Sanofi pools (Dec 11) once with the cost. Do not raise Sanofi again; watch.
Next diagnosis candidates: the Dec 17/18 pair (Genentech CP obesity, St. Jude) or the 17 undated rows.
Do not reuse: self-dating, BMS batch, early sends, fast-no, PMx bundle, Genentech pair, holiday pause, deadline sends, early pulls, interview-slows-sends, warm-lead pool, Sanofi cost.

## What is working (last confirmed 2026-12-07)

- `/api/apps` first every run; diff by row `id`. 12-07: no change since 12-04.
- `live.py` (curl, Workday cxs for end dates) on the previous `kenzie.json`: 31/31 live 12-07; UNC Health answers 403, read in the browser.
- UNC Health in the browser: `jobs.unchealthcare.org/search/jobs?q=grad+student` (the `keywords=` param does not filter). Read each seat's Legal Employer: Strategy Analytics NCHEALTH, Unified Quality STATE, all other AIP seats STATE.
- Browser: St. Jude page, Xencor Dayforce, CHLA (`chla.org/careers/jobs?search=intern`), Novo Nordisk (`careers.novonordisk.com/search/?q=intern&locationsearch=united+states`).
- Sweep in background (25+ min, silent). Python urllib fails Workday TLS here: use curl. Git Bash: `MSYS_NO_PATHCONV=1`, `PYTHONIOENCODING=utf-8`.

## What is not working

- Page volume without sends: 31 rows, 17 undated, 28 older than a week.
- National boards mined out: 34 boards since 11-29, 0 rows (12-07: McKesson, Houston Methodist, Advarra).
- Web search returns old cycles.
- Helper scripts in the scratchpad get wiped between runs; rebuild live.py, wd.py, build.py each night (small).

## Targets

- Kite final round (this week, offers mid-December). Dec 11 Sanofi pools (+ Emmes, Cigna undated). Dec 17 Genentech CP obesity. Dec 18 St. Jude. Dec 31 BMS PMx, Henry Ford biostat, Manatt, Kaplan. Jan 5 UNC Health AIP. Jan 14 AZ Statistics. Jan 25 GEMS. Jan 31 Ferguson. Feb 15 Jefferson. Feb 28 Takeda.
- Watch: Kite outcome, GSK US summer stats seats (nightly), United Therapeutics (January), Takeda master's seat, Servier (Jan to Feb), Veristat and Wake Forest BERD (Jan to Feb), Blue Cross NC (Feb), Kaiser R&E (Feb to Mar), Medidata (March), Penumbra (Feb).

## Hypotheses

- H3: CRO US stats interns post after November. Kill: none beyond Emmes by Jan 31.
- H4: a peer inside a target team beats recruiters. Three warm leads. Kill: no reply from any by Jan 15.
- H12: small or mid biotechs post Q4 to January. Kill: none fitting by Jan 31.
- H25: big-pharma master's statistics tracks post in winter. Kill: no Takeda master's seat by Jan 31.
- H28: replies arrive 5 to 8 weeks after sending; no's inside 2. Kill: no new outcome on a Sep/Oct send by Dec 15.
- H35: CDM and HEOR seats convert better than big-pharma biostat seats. Kill: Kite no and a biostat-seat interview first.
- H36: sends happen 0 to 2 days before a close date. Kill: an undated row sent within 7 days of tonight's note.
- H38: naming a warm contact gets a pool row sent. Kill: Sanofi Cambridge pool unsent at Dec 11 close.

## Exploration queue (never empty)

1. Michigan SPH alumni at Amgen, Gilead, Edwards biostatistics (named lead for H4).
2. UNC Lineberger and Gillings summer roles beyond peopleadmin; UNC Health REX research.
3. Novant, Baylor Scott & White, DCRI: find the real ATS (`bswhealth.wd5` fails).
4. Health plans not yet read: Kaiser national (non-R&E), Oscar (Jan), BCBS Minnesota.
5. Trial-tech and IRB firms: Clario, WCG (ATS not found 12-07).

## Notes to self

- Kite leads `start` until she records an outcome.
- Board keys: GSK `gsk.wd5` `GSKCareers`; UNC Health `jobs.unchealthcare.org` (browser); UNC-CH `unc.peopleadmin.com/postings/search`; BD `bdx.wd1` `EXTERNAL_CAREER_SITE_USA`; MGB `massgeneralbrigham.wd1` `MGBExternal`; Mayo `jobs.mayoclinic.org/search-jobs/<q>`; Merck `msd.wd5` `SearchJobs`; Pfizer `pfizer.wd1` `PfizerCareers`; Veristat `veristat.wd503` `Veristatcareers`; Advocate `aah.wd115` `External`; Denali `dnli.wd1` `Internships`; Emmes `careers.emmes.com/jobs`; Highmark `highmarkhealth.wd1` `highmark`; Humana `humana.wd5` `Humana_External_Career_Site`; Kite `gilead.wd1` `kitepharmacareers`; Sanofi `sanofi.wd3` `SanofiCareers`; Genentech `roche.wd3` `ROG-A2O-GENE`; Stryker `stryker.wd1` `StrykerCareers`; GE HealthCare `gehc.wd5` `GEHC_ExternalSite`; Intermountain `imh.wd108` `IntermountainCareers`; Thermo Fisher/PPD `thermofisher.wd5` `ThermoFisherCareers`; McKesson `mckesson.wd3` `External_Careers`; Houston Methodist `houstonmethodist.wd12` `GTI`; Advarra UltiPro `ADV1023AVR`; Avalere Health Lever `avalerehealth`.

## Proposed core changes

- UNC (step 2b) conflicts with rule 3: UNC-CH is public; UNC Health's Unified Quality seat and every other AIP seat name the State as legal employer (Strategy Analytics names NC Health). Decide whether Unified Quality stays.
- Standing dates in the task file are stale (Gilead/Kite Oct 16, Henry Ford CEPC Oct 16, AG Generalist, J&J GMA closed).
- Step 3.4: national boards mined out; replace with one health system or warm-lead employer a night.
- `sweep_boards.py`: add GSK, BD, MGB, the Workday tenants above, Emmes (iCIMS), SDC and Allucent (Workable).
- `kenzie-done.json` is empty while the store holds 30; does it still matter?
