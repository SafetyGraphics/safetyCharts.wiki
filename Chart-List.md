## Graphic List

*Released*

- Hepatic Safety Explorer  - [Library](https://github.com/SafetyGraphics/hep-explorer), [Configuration](https://github.com/SafetyGraphics/hep-explorer/wiki/Configuration)
- Histogram -  [Library](https://github.com/RhoInc/safety-histogram), [Configuration](https://github.com/https://github.com/RhoInc/safety-histogram/wiki/Configuration)
- Outlier Explorer -  [Library](https://github.com/RhoInc/outlier-explorer), [Configuration](https://github.com/https://github.com/RhoInc/RhoInc/outlier-explorer)
- Shift Plot -  [Library](https://github.com/RhoInc/shift-plot), [Configuration](https://github.com/https://github.com/RhoInc/RhoInc/shift-plot)
- Results Over Time - [Library](https://github.com/RhoInc/results-over-time), [Configuration](https://github.com/https://github.com/RhoInc/RhoInc/results-over-time)
- Paneled Outlier Explorer -  [Library](https://github.com/RhoInc/paneled-outlier-explorer), [Configuration](https://github.com/https://github.com/RhoInc/RhoInc/paneled-outlier-explorer)
- Safety Delta-Delta - [Library](https://github.com/RhoInc/safety-delta-delta)

*In Development* -  Additional graphics are currently being developed or tested for use with [safetyGraphics](https://github.com/SafetyGraphics/safetyGraphics): 

- Volcano Plot - [Library](https://github.com/SafetyGraphics/volcano-plot) 
- Participant Profile - [Library](https://github.com/Novartis/patprofile)
- AE Dot Plot - [Library](https://github.com/RhoInc/aeexplorer)
- AE Timeline - [Library](https://github.com/RhoInc/ae-timelines)

*Idea List* - Finally, we're always looking for new types of interesting visualizations to develop. We've discussed adding the following:  

- Forestly - https://elong0527.github.io/forestly/articles/example.html
- Web Codebook - https://github.com/RhoInc/web-codebook
- Add charts from clinDataReview pacakge (e.g. treemap) - vignette with examples is [here](https://cran.r-project.org/web/packages/clinDataReview/vignettes/clinDataReview-dataVisualization.html)
- Nephrotoxicity Domain
    - Identify subjects with serum creatinine values exceeding ULN (plots of SCr over time).
    - Identify subjects with elevations of serum creatinine >2x baseline, even if the values remain within the normal range.
    - Identify subjects with estimated glomerular filtration rate (eGFR) below a threshold value. Calculate eGFR based on serum creatinine and cystatin C. Display changes over time and compare relative changes in eGFR by creatinine and by cystatin C as an indicator of possible renal transporter inhibition.
    - Display changes in BUN over time with Scr and/or eGFR as an indicator of pre-renal azotemia.
    - Display study drug and concomitant medication administration, an appearance of AEs, relative to renal lab changes.
- QTc Prolongation Domain: Based on the CTSPedia QTc graphic, allow the ability to select a point to drill down to subject details, such as:
    - Changes in QTc (by Fridericia, Bazett, Nomogram, Framingham, Hodges) over time.
    - Display of heart rate relative to QTc (to identify instances when the HR is <60).
    - Display PK data (as available) relative to QTc changes.
- AE Domain
    - Tendril Plot
    - Analysis of Recurrent AEs
    - AE clustering by time
- Anaphylaxis
- Injection site reactions
- Hypersensitivity
- AE clustering by time
- Vital signs
- Bleeding
