# ixbrl reporter error messages

## piecash._common.GnucashException: Database 'sqlite:///??????.gnucash' does not exist
Probably your gnucash file is in XML format.

Your last gnucash save may not have been the correct format; select Save As and format sqlite3 (not XML).

## KeyError: "Could not find object with {'name': 'Gross Turnover from inside OPW'} in 
or something similar.

The python gnucash reading module, has not found the account you have mentioned in mappings-ct.jsonnet.


## RUNTIME ERROR: Dependency error A

Error reported was...
```
RUNTIME ERROR: Dependency error A
	../ixbrl-reporter-jsonnet/lib/computations.libsonnet:(50:8)-(56:41)	function <anonymous>
...
	../ixbrl-reporter-jsonnet/lib/base.libsonnet:(165:13)-(171:7)	object <anonymous>
	During manifestation
```
In mappings-ct.jsonnet a new *line_input* had been added...
```
    line_inputs +: {
...
	// added for Off Pay Roll reporting
	"tax-nic-deductions-off-payroll-working": [
	    "Expenses:Taxes:Off Payroll Working NI",
	    "Expenses:Taxes:Off Payroll Working PAYE",
	],
    },

    compound_inputs +: {
...
	"total-costs": [
...
	    "tax-nic-deductions-off-payroll-working",
	],

    },
```
Solution:
add a calculation to comps-ct.jsonnet
```
    accts.library.line(
	"tax-nic-deductions-off-payroll-working",
	"Off Payroll Working Tax & NIC deductions"
    )
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),
	
```


## RUNTIME ERROR: field does not exist: line
my_accounts/comps-ch.jsonnet:**8**:5-15	thunk <v>\
The **8** above gives the line with the issue

For example: The following was causing the issue
```
    accts.line("loans-from-directors", "Loans from directors").at_end(),
```
### Bad comp lookup
Could have been that in comps the following was needed
```
    accts.library.line("loans-from-directors", "Loans from directors").at_end(),
```
### Incompatible comp
Could be you have ``` accts.library.line(...) ``` when you should have ``` accts.library.sum(...) ```\
This problem occurs when the name is in compound_inputs section
