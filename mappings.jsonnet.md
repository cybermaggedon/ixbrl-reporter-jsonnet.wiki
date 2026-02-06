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
Tags that are a single word do not need to be quoted, but ones with a '-' do.  eg
```
salaries: [
"salaries-expense": [
```
