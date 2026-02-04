
The aim is to add a page of IR35 calculations.
This will have Earnings and expenses.  These will also be a part of the tax calculation
The page will also have a fixed boolean declaration that IR35 is applicable.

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
The above defines _metadata.tax.off-payroll-working-applicable_ and is used by 
```
		    {
			"id": "off-payroll-working-applicable",
...
			"key": "metadata.tax.off-payroll-working-applicable"
		    },
```
## looking at real-world/real-world/corptax.jsonnet
This analyses an example of a similar page ("research-dev-enhanced-expenditure")

It also analyses an example of a definition in uk-corptax.libsonnet, which is research-dev-enhanced-expenditure
```
local l = import "lib/uk-corptax.libsonnet";
...
// This block defines the report structure.  
local elts = {
...
    // Report elements
    "elements": [
        {

            // Composite: a container for multiple elements
            "element": "composite",
...
            // Elements in composite
            "elements": [
...
               {
                   "element": "research-dev-enhanced-expenditure"
               },
```

## in ixbrl-reporter-jsonnet/lib/uk-corptax.libsonnet

it defines components, for example
```
base + {
    components:: {
...
        "research-dev-enhanced-expenditure"(c)::
            local obj =
                import "uk-corptax/research-dev-enhanced-expenditure.libsonnet";
            obj.element(c),
```

The library needing to be extended is located in ixbrl-reporter-jsonnet/lib/uk-corptax

## Page added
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


//net-turnover-off-payroll-working
// This is the sum of gross-turnover less tax-nic-deductions
// TODO Not sure if this is needed.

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