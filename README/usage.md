To install the library, use the following command:

```shell
go get github.com/go-api-libs/2026-tax-figures/pkg/api2026taxfigures
```

The package is named `api2026taxfigures`, as a Go package name cannot start with a digit.

### Example: The years published

```go
package main

import (
	"context"
	"fmt"

	"github.com/go-api-libs/2026-tax-figures/pkg/api2026taxfigures"
)

func main() {
	c, err := api2026taxfigures.NewClient()
	if err != nil {
		panic(err)
	}

	index, err := c.GetIndex(context.Background())
	if err != nil {
		panic(err)
	}

	fmt.Println(index.Latest, index.Years) // 2026 [2026]
}
```

### Example: A year's figures

```go
tax, err := c.GetTaxFigures(ctx, 2026)
if err != nil {
	return err
}

fmt.Println(tax.ContributionLimits.EmployerPlans.ElectiveDeferral) // 24500
fmt.Println(tax.ContributionLimits.IRA.Contribution)               // 7500
fmt.Println(tax.SocialSecurity.WageBase)                           // 184500

for _, b := range tax.Federal.Brackets.Single {
	fmt.Println(b.Min, b.Rate) // 0 0.1, then 12400 0.12, …
}

src := tax.Sources[tax.Federal.Source]
fmt.Println(src.Title, src.URL.String()) // the IRS publication the brackets are from
```

Money amounts are US dollars, and rates are decimal fractions: `0.062` is 6.2%. Every section names its source in
`Source`, a key of `tax.Sources`. A bracket's rate applies to taxable income from its `Min` up to the next bracket's.

A state of `tax.States`, keyed by its code, with `NONE` for a state without income tax, is either one flat rate or
brackets:

```go
switch ca := tax.States["CA"]; {
case ca.FlatStateTax != nil:
	fmt.Println(ca.FlatStateTax.Rate)
case ca.BracketedStateTax != nil:
	fmt.Println(ca.BracketedStateTax.Brackets.MarriedJoint)
}
```

### A year that is not published

The API answers a year it has not published with 404 and an HTML page. The client returns that as an `*api.Error`,
of `github.com/go-api-libs/api`:

```go
_, err := c.GetTaxFigures(ctx, 1999)

var apiErr *api.Error
if errors.As(err, &apiErr) && apiErr.StatusCode() == http.StatusNotFound {
	// the year is not published
}
```
