# Compare()
_If you are thinking about doing something with compare(), this should provide some hints_

### report page
called in this case: off-payroll-working.jsonnet
```
{
    element(c):: {
	"kind": "page",
	"elements": [
	    {
		"kind": "facttable",
		"title": "Off Payroll Working",
		"facts": [
...		    {
			"id": "net-turnover-off-payroll-working-losses",
			"kind": "computation",
			"description": "Net Turnover Off Payroll Working Losses",
			"field": "-",
			"context": "report-period",
			"computation": "net-turnover-off-payroll-working-losses",
			"period-config": "metadata.tax.period"
		    },
		    {
			"id": "net-turnover-off-payroll-working-gains",
			"kind": "computation",
			"description": "Net Turnover Off Payroll Working Gains",
			"field": "-",
			"context": "report-period",
			"computation": "net-turnover-off-payroll-working-gains",
			"period-config": "metadata.tax.period"
		    },

```

### Computations
Example of compare is in this section    
    accts.library.**compare**("net-turnover-off-payroll-working-if-neg",



```
    accts.library.line(	"tax-nic-deductions-off-payroll-working-raw",
	"Off Payroll Working Tax & NIC deductions (raw)"
    )
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),
	
    accts.library.line(	"gross-turnover-off-payroll-working-raw",
	"Gross Turnover from inside OPW engagements (raw)"
    )
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),

    accts.library.sum("net-turnover-off-payroll-working-raw",
	"Net turnover from inside OPW engagements (raw)"
    )
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),


    accts.library.compare("net-turnover-off-payroll-working-if-neg",
	"Net OWP (if negative)")
	.in_year()
        .less(),

    accts.library.compare("net-turnover-off-payroll-working-if-positive",
	"Net OWP (if positive)")
	.in_year()
        .greater(),

    accts.library.sum("net-turnover-off-payroll-working-losses",
	"Net OPW losses")
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),

    accts.library.sum("net-turnover-off-payroll-working-gains",
	"Net OPW gains")
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),
```
* the mapping for a .compare() MUST not be an ARRAY
* the mapping for a .sum() must be an array


### accts-ct.jsonnet
How to emit a page is covered elsewhere

```
	.include_sign_reverse({
...
	    "tax-nic-deductions-off-payroll-working": true,
	    "tax-nic-deductions-off-payroll-working-losses": true,
	    "net-turnover-off-payroll-working-losses": true,
```
### mappings
```
{
    line_inputs +: {
...
	"tax-nic-deductions-off-payroll-working-raw": [
	    "Expenses:Deductions from Gross from inside OPW:Off Payroll Working NI",
	    "Expenses:Deductions from Gross from inside OPW:Off Payroll Working PAYE",
	    "Expenses:Deductions from Gross from inside OPW:Off Payroll Working Net Pay",
	],

	"gross-turnover-off-payroll-working-raw":  [
	    "Revenue:Gross Turnover from inside OPW"
	],
    },
    compound_inputs +: {
...
	"net-turnover-off-payroll-working-raw":  [
	   "gross-turnover-off-payroll-working-raw",
	   "tax-nic-deductions-off-payroll-working-raw",
	],

	// Must not be an array
	"net-turnover-off-payroll-working-if-neg": 
	    "net-turnover-off-payroll-working-raw",

	"net-turnover-off-payroll-working-if-positive": 
	    "net-turnover-off-payroll-working-raw",

	"net-turnover-off-payroll-working-losses": [
	   "net-turnover-off-payroll-working-if-neg",
	],
	"net-turnover-off-payroll-working-gains": [
	   "net-turnover-off-payroll-working-if-positive",
	],

```


