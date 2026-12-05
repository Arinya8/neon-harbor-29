# Household Energy Spike Monitor

> **Udbhav'26** (Coding Club, IIT Guwahati, hosted on Ovuge) - AI/ML track. Submissions close Dec 6, 2026, 11:59 PM IST (repo + brief + demo video).
> This repo starts as README + datasets; the build happens here. Framing and dataset links come from the private workspace [Arinya8/udbhav-2026](https://github.com/Arinya8/udbhav-2026) (`ai-ml/ps10-household-energy-spike-monitor`), collected Dec 4.


**Track:** AI/ML  
**Official PDF:** [docs/Problem Statements for Udbhav-2026 hackathon.pdf](https://github.com/Arinya8/udbhav-2026/blob/main/docs/Problem%20Statements%20for%20Udbhav-2026%20hackathon.pdf)  

## Brief (official PDF)

plot actual vs expected usage, flag intervals past adjustable threshold; baseline plus second method, time-ordered held-out evaluation, report injected spikes caught and false alarms.  

## Problem framing (F = PDF fact, A = assumption)

HOUSEHOLD ENERGY SPIKE MONITOR  
Actors: energy analyst (F).  
Trigger: need to find unusually high appliance use (F).  
Current workflow: scanning readings by hand (F).  
Failure mechanism: normal usage varies by time of day/week, so a fixed cut-off gives false alarms or misses spikes (A).  
Frequency: every reading interval (A).  
Consequence: wasted bill, missed faults (A).  
Constraints: plot actual vs expected, adjustable threshold, backend expected-usage with a simple baseline plus a second method, score each interval using only past information, time-ordered held-out comparison (F).  
Symptom: alerts that are wrong. Root cause: no good expectation of normal usage and look-ahead leakage (A).  
Problem statement: "Flag intervals where measured exceeds expected by a threshold, using only prior data, and show which of two expectation methods catches more injected spikes with fewer false alarms on a later held-out window."  
Evidence: injected-spike catch rate and false-alarm rate per method and threshold, time-ordered split proof.  
Out of scope: appliance identification, forecasting bills, hardware, alerts to phones.  

Notes: X values are placeholders for her to set. Sources are the PDF (https://drive.google.com/file/d/1KSz2iJh9B-eVADjNWPNYslTXn9ceOZfI/view?usp=drivesdk&authuser=justamazingblogs%40gmail.com). Assumptions are mine, not in the PDF.  

## Datasets (links verified Dec 4, ~12:40 AM IST)

PS2 Household energy  
- UCI Individual Household Electric Power Consumption: 2M+ minute readings over ~4 years, 126.8 MB (page), CC BY 4.0 (recall). Best fit, has sub-metering per appliance group. https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption
- London Smart Meters, half-hourly for thousands of households: https://data.london.gov.uk/dataset/smartmeter-energy-use-data-in-london-households
- BDG2 Building Data Genome 2: ~53.6M measurements (page): https://github.com/buds-lab/building-data-genome-project-2
- UK-DALE / REFIT appliance-level (Jack Kelly): https://jack-kelly.com/data/ . UCI ElectricityLoadDiagrams (370 clients, 15-min): https://archive.ics.uci.edu/dataset/321/electricityloaddiagrams20112014

Caveat: I did not download the data files, only checked the pages open. Licence lines need a final look before the repo/brief cites them. Udbhav brief says to cite sources, I'd list these in the README.  

## Alternative datasets (links verified Dec 4, ~12:44 AM IST)

Household energy:  
- REDD (appliance-level, real homes) https://redd.pl/ (may ask to register)
- Pecan Street Dataport (appliance-level, free for academics, registration) https://dataport.pecanstreet.org/
- PJM hourly energy consumption (regional, hourly, 10+ years, not household) https://www.kaggle.com/datasets/robikscube/hourly-energy-consumption
- OpenEI building load submission https://data.openei.org/submissions/4520
Honest note: UCI household power (sent earlier) is still best for a two-day build, others need registration.  

## Phase-2 feature ideas (not in the PDF; keep core PDF requirements intact)

Energy spike  
- Third method (seasonal/time-of-day model or isolation forest) and a ranking table
- Spike explanations (which hour/appliance group, compared with typical)
- Alert history, severity levels, and cost of wasted energy
- Auto-threshold from a target false-alarm rate

Caveat: ideas, not from the PDF. Phase 2 should not break the PDF's core requirements (judges read the code and brief).  

