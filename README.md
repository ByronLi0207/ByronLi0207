Small command-line and browser tools for statistics in quality, regulatory, survey and analytics work.
Each repository has one command to run, its real output in the README, and a worked case on public data.

Start with [countpower](https://github.com/ByronLi0207/countpower) for sampling plans, [warning-letter-workbench](https://github.com/ByronLi0207/warning-letter-workbench) for FDA letters, or [retail-forecast](https://github.com/ByronLi0207/retail-forecast) for weekly orders; each has a web page you can open without installing anything.

**Quality and inspection**

- [countpower](https://github.com/ByronLi0207/countpower): sample sizes and decision rules for count data, including acceptance sampling plans. [Web page](https://byronli0207.github.io/countpower/)
- [lotbound](https://github.com/ByronLi0207/lotbound): plan a stratified inspection and bound how many exceptions could remain after zero findings.
- [gaussian-window](https://github.com/ByronLi0207/gaussian-window): share of parts within inspection limits for a normal process, accurate for very narrow limits. [Web page](https://byronli0207.github.io/gaussian-window/)

**Regulatory**

- [warning-letter-workbench](https://github.com/ByronLi0207/warning-letter-workbench): searchable table of FDA warning letters with the passages behind each citation. [Web page](https://byronli0207.github.io/warning-letter-workbench/)
- [supplement-label-check](https://github.com/ByronLi0207/supplement-label-check): check US and Canadian supplement label text for required elements, offline.

**Experiments and model checks**

- [experiment-workbench](https://github.com/ByronLi0207/experiment-workbench): plan and analyze A/B tests from one row per user, with assignment checks and a report.
- [crosslook](https://github.com/ByronLi0207/crosslook): how peeking at results early changes false positives when two systems are tested on the same cases. [Web page](https://byronli0207.github.io/crosslook/)
- [fdr-cliff](https://github.com/ByronLi0207/fdr-cliff): Benjamini-Hochberg on a p-value CSV, and how often it finds something. [Web page](https://byronli0207.github.io/fdr-cliff/)
- [conformal-batch-audit](https://github.com/ByronLi0207/conformal-batch-audit): check a held-out batch of conformal predictions for too many misses or misses that cluster. [Web page](https://byronli0207.github.io/conformal-batch-audit/)

**Planning and operations**

- [retail-forecast](https://github.com/ByronLi0207/retail-forecast): weekly sales by SKU in, suggested order quantities and a purchase plan out. [Web page](https://byronli0207.github.io/retail-forecast/)
- [ontario-restaurant-seasonality](https://github.com/ByronLi0207/ontario-restaurant-seasonality): split a yearly restaurant sales target into monthly budgets using Ontario's seasonal pattern.
- [gatecurve](https://github.com/ByronLi0207/gatecurve): how much sooner a CI pipeline finishes if chosen jobs get faster, and what limits it next.

**Surveys**

- [civic-survey-reports](https://github.com/ByronLi0207/civic-survey-reports): weighted survey percentages with confidence intervals, and which estimates are too imprecise to report.
- [benchmarkaudit](https://github.com/ByronLi0207/benchmarkaudit): R package to check whether a published total makes regional survey estimates more precise. [Web page](https://byronli0207.github.io/benchmarkaudit/)

**Water and terrain**

- [silltrace](https://github.com/ByronLi0207/silltrace): the water level at which a low area on an elevation grid connects to an inlet. [Web page](https://byronli0207.github.io/silltrace/)
- [record-leverage](https://github.com/ByronLi0207/record-leverage): how much one record year changes a fitted return level for yearly or seasonal peaks. [Web page](https://byronli0207.github.io/record-leverage/)

**Methods**

- [scfrontier](https://github.com/ByronLi0207/scfrontier): how much spillover onto comparison units would erase a synthetic-control estimate. [Web page](https://byronli0207.github.io/scfrontier/)
- [equal-loss](https://github.com/ByronLi0207/equal-loss): two outcome models with equal prediction error can give different effect intervals. [Web page](https://byronli0207.github.io/equal-loss/)
- [angle-budget](https://github.com/ByronLi0207/angle-budget): how much training noise affects linear-regression predictions on a new batch. [Web page](https://byronli0207.github.io/angle-budget/)
- [quadTail](https://github.com/ByronLi0207/quadTail): R package for very small p-values in score and kernel tests. [Web page](https://byronli0207.github.io/quadTail/)

Developed with AI coding assistants under the author's direction.
