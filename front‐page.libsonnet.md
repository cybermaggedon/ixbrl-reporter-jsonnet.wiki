# Example visible line on report

```
		    {
			"id": "off-payroll-working-applicable",
			"description": "Off Payroll Working Applicable",
			"field": "-",
			"context": "report-period",
			"kind": "config-bool",
			"key": "metadata.tax.off-payroll-working-applicable"
		    },
```

# Notes
## ixbrl-reporter-jsonnet/lib/uk-corptax/front-page.libsonnet
* id - The id doesnt have to be unique. It's a lookup into the taxonomy, but I think you can have multiple facts with the same ID.  If the id isn't represented in the taxonomy, a field doesnt get tagged
* field - number from CT600 or "-" for nothing obvious
* kind - config-bool converts 'Yes' to true, or true to true
* Key - eg "metadata.tax.off-payroll-working-applicable" from off-payroll-working-applicable: ct-comp:OffPayrollWorkingApplicable
