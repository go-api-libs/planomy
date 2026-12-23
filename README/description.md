A Go client for [Planomy's tax figures](https://planomy.net/data/): the numbers a US retirement plan needs for a tax
year, each taken from the agency that published it. A year holds the contribution limits of workplace plans, IRAs,
SIMPLE plans, HSAs and health FSAs, the income phase-outs, the federal brackets and standard deduction, payroll tax,
Social Security's determinations, Medicare premiums with their IRMAA tiers, and the ages required minimum distributions
start at. It also holds the state income tax presets of Planomy's planner, which no agency's publication backs.

The API is static JSON files, and needs no key: an index of the years published, and one file per year.
