
The aim is to add a page of IR35 calculations.
> This will have Earnings and expenses.  These will also be a part of the tax calculation\
> The page will also have a fixed boolean declaration that IR35 is applicable.

## Where to set fixed values

in metadata-ct.jsonnet
```
{
...
    "tax": {
...
	"off-payroll-working-applicable": true,
    }
}
```
The above defines _metadata.tax.off-payroll-working-applicable_ and is used later on, on the new page, by
```
		    {
			"id": "off-payroll-working-applicable",
...
			"key": "metadata.tax.off-payroll-working-applicable"
		    },
```
## in corptax.jsonnet

### Define where the new page is added on the report
```
// This block defines the report structure.  This structure describes an
...
local elts = {
...
    "elements": [
	{
...
	    // Elements in composite
	    "elements": [
...
		{
		    "element": "tax-chargeable"
		},
		// New page added after tax chargeable
		{
		    "element": "off-payroll-working"
		},
...
	    ]
	}
    ]
};
```

### Import the new local page
```
local l = import "lib/uk-corptax.libsonnet";
...
// Accounts object
local accts = {
...
    metadata: import "metadata-ct.jsonnet",

    // This overrides the standard library object loaded at the start
    // with local customisation
    library:: l + {

        // This adds a new element kind to the report, 'off-payroll-working'
        // which is loaded from a local file
        components +: {
            "off-payroll-working"(c)::
                local obj = import "off-payroll-working.jsonnet";
                obj.element(c),
        },
...
	accounts +: import "mapping-ct.jsonnet",
    },
```


## Define the file off-payroll-working.jsonnet 
_A local file which defines the contents of the page_
```
{
    element(c):: {
	"kind": "page",
	"elements": [
	    {
		"kind": "facttable",
		"title": "Off Payroll Working",
		"facts": [

		    {
			"id": "off-payroll-working-applicable",
			"description": "Off Payroll Working Applicable",
			"field": "-",
			"context": "report-period",
			"kind": "config-bool",
			"key": "metadata.tax.off-payroll-working-applicable"
		    },


		    //gross-turnover-off-payroll-working",
		    {
			"id": "gross-turnover-off-payroll-working",
			"kind": "computation",
			"description": "Gross Turnover Off Payroll Working",
			"field": "-",
			"context": "report-period",
			"computation": "gross-turnover-off-payroll-working",
			"period-config": "metadata.tax.period"
		    },

		    //tax-nic-deductions-off-payroll-working
		    //PAYE and employee NI deductions
		    {
			"id": "tax-nic-deductions-off-payroll-working",
			"kind": "computation",
			"description": "Tax & NIC Deductions Off Payroll Working",
			"field": "-",
			"context": "report-period",
			"computation": "tax-nic-deductions-off-payroll-working",
			"period-config": "metadata.tax.period"
		    },



		    //net-turnover-off-payroll-working
		    // This is the sum of gross-turnover less tax-nic-deductions
		    {
			"id": "net-turnover-off-payroll-working",
			"kind": "computation",
			"description": "Net Turnover Off Payroll Working",
			"field": "-",
			"context": "report-period",
			"computation": "net-turnover-off-payroll-working",
			"period-config": "metadata.tax.period"
		    },

        ]
      }
    ]
  }
}
```

## Results
 adding an off-payroll-.... copy of the above successfully allowed a page to be defined.

## field value references
[2025 CT600 reference](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3)