# Removing a costs line item from the "Detailed Profit-and-Loss" report
_The motivation is removing lines that you never book expenses against from the P&L report/calculation_

using the example real_world/mapping-ct.jsonnet
* comment out the line item you don't want.
* In the example below the line item 'telecoms' has been removed from the P&L report
```
{
...
    compound_inputs +: {
...
        "total-costs": [
            "salaries",
...
            "insurance",
//          "telecoms",
            "travel",
...

```
NB If there is a monetary value associated with the account removed, the 'Total costs' figure reported will no longer include it.

## If your mapping-ct.jsonnet does not contain the account group "total-costs"
_The pattern is to use the file mapping-ct.jsonnet is for overriding the defaults_
* Copy the whole of the text of "total-costs" out of default-mapping.jsonnet in the lib directory into your mapping-ct.jsonnet.



