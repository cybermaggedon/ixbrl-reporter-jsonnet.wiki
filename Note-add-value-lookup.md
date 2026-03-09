# Add an expanding field to a note
_I want to add fixed value to a note that appears in a report and have the fixed value declared in my meta data_

In the report I want to see the line:\
Computer equipment - 18% on reducing balance.

The following is an extract from a note declaration.\
**depreciation-percentage** is
referenced in the cut down example below ( and declared in the metadata file )

```
{
    element(c)::
    {
	with_id(id):: self + { id: id },
	kind: "page",
	elements: [
            {
		// HTML element
		"kind": "html",
		"root": 
                {
                    "tag": "div",
                    "content": [

			// Standard page header
		    	local obj = import "lib/frs102/header.libsonnet";
			obj.element(
			    c,
			    // This is the heading
			    "Notes to the accounts",
			    "expand:For the year ended ~[period-end]"
			),
...
			{
			    "tag": "div",
			    "content": [
				{
		    		    "tag": "p",
				    "content": "expand:Computer equipment 	- ~[metadata.accounting.depreciation-percentage]% on reducing balance" +
				    "."
				}
```

In the metadata file the end of the accounting associative-array was modified to add "depreciation-percentage"
```
{
...
    },
    "accounting": {
...
        "directors-report-signing-officer": "director1",
        "depreciation-percentage": 18,
    }
}
```
