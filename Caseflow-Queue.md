# About Queue
Caseflow Queue is a workflow management tool that will allow BVA employees process legacy and AMA appeals at the Board. 

To do:
- Backwards compatibility with VACOLS

## [Definitions and term-usage](https://github.com/department-of-veterans-affairs/caseflow/wiki/Queue-data-dictionary)

## Features
It contains the following high level features:
- [Queue table](https://github.com/department-of-veterans-affairs/caseflow/wiki/Table): Allowing users to view their work (cases with tasks assigned to them) in a table form
- [Case details](https://github.com/department-of-veterans-affairs/caseflow/wiki/Case-details): Allowing users to view data about the appeal and Veteran
- [Task tree]: Allowing users to assign tasks to teams and individuals at the Board

## User groups
- [VSOs](https://github.com/department-of-veterans-affairs/caseflow/wiki/VSOs)
- [VLJ Support Staff](https://github.com/department-of-veterans-affairs/caseflow/wiki/VLJ-Support)

## Calculations and complexities
- Quality Review
  - [Github issue](https://github.com/department-of-veterans-affairs/caseflow/issues/6407#issuecomment-408878849) with history
  - QR_SELECTION_PROBABILITY = 0.04
    - Probability that a given case should be selected for Quality Review (p)
    - We want the number of cases selected in a given month (X) to equal or exceed the target (x), as any excess selected cases will be ignored. The target during the pilot is 34 cases.
    - We want the probability that X is less than x (P(X<x)) to be less than 0.000833, an event that would happen once per century.
    - In December 2017, the Board wrote 5,549 decisions. Taking 1/4 of that figure, reflecting that Caseflow is piloted with 1/4 of the Board's judges, we have a number of trials (n) equal to 1,387.
    - When n = 1,387, x = 34, and p = 0.04, we find that P(X<x) = 0.000464, which is less than our maximum probability 0.000833.
    - This probability should be 0.032 when Caseflow expands to include all judges.
    - When n = 5,549, x = 136, and p = 0.032, we find that P(X<x) = 0.00043, which is less than our maximum probability 0.000833.
    - An easy way to avoid doing the math is to use this calculator: https://stattrek.com/online-calculator/binomial.aspx
