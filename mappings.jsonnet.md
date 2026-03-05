# Elements
There are two elements: 
## line_inputs
 maps lines to Gnucash accounts\
Mapping Gnucash "Revenue/Sales" to a tag called main-income.

```
	"main-income": [
	    "Revenue:Sales"
	],
```
Mapping Gnucash "Expenses/Administration and office expenses" to a line on the P&L called office
```
	office: [
	    "Expenses:Administration and office expenses"
	],
```
Declaring a line on the P&L called pensions that will be 0.00
```
	pensions: [
	],
```
Here we are declaring that salaries and salaries-expense both derive from the sum of two Gnucash accounts
```
	salaries: [
	    "Expenses:Payroll Expenses:Salaries and wages",
	    "Expenses:Payroll Expenses:Gifts and Trivial Benefits",
	],

	"salaries-expense": [
	    "Expenses:Payroll Expenses:Salaries and wages",
	    "Expenses:Payroll Expenses:Gifts and Trivial Benefits",
	],
```
## compound_inputs
 maps groups/sums to input computations.\
Looks like any tag mentioned here appears on the **Detailed Profit-and-Loss** page
```
	turnover: [
	    "main-income",
...
	],

	"ct-turnover": [
	    "main-income",
...
	],

	"total-costs": [
	    "salaries",
	    "pensions",
	    "office",
...
	],
	"ct-trading-profits-raw": [
...
	],
```
## Notes
### Tag syntax
Tags that are a single word do not need to be quoted, but ones with a '-' do.  eg
```
salaries: [
"salaries-expense": [
```
### Accumulations
Gnucash accumulates the totals of sub-accounts.  These accumulations are not available to mappings.jsonnet.\
so\
Assets does not contain the figure seen in\
Assets::Current Assets\
If you want to accumulate the sub-accounts of Assets - you have to do this yourself

# How is it used

## lib/default-mapping.jsonnet
A lot of the line items are accumulated in the default mapping.

## lib/frs102/frc102-computations.jsonnet
Various computations reference to the line items and computations

### Gotcha
Two examples
```
lib/frs102/frc102-computations.jsonnet:    accts.line("trade-creditors", "Trade Creditors").at_end(),
lib/frs102/frc102-computations.jsonnet:    accts.sum("provisions-for-liabilities", "Provisions For Liabilities")
```
* trade-creditors is a line from the Gnucash file
* provisions-for-liabilities is the accumulation of lines.  It cannot be directly looked up from the Gnucash file.\
So the following is invalid
```
	"provisions-for-liabilities": [
	    "Liabilities:Current Liabilities:Directors Loan Account",
        ],
```