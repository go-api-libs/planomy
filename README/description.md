---
tagline: US retirement and tax figures of a year, in Go
---
A Go client for [Planomy's tax figures](https://planomy.net/data/), the numbers it takes to plan for retirement in the United States: how much may be paid into a retirement plan this year, the tax brackets, what Medicare costs. Each is taken from the agency that published it, and no key is needed.

A year holds the contribution limits of workplace plans, IRAs,
SIMPLE plans, HSAs and health FSAs, the income phase-outs, the federal brackets and standard deduction, payroll tax,
Social Security's determinations, Medicare premiums with their IRMAA tiers, and the ages required minimum distributions
start at. It also holds the state income tax presets of Planomy's planner, which no agency's publication backs.

The API is static JSON files, and needs no key: an index of the years published, and one file per year.
