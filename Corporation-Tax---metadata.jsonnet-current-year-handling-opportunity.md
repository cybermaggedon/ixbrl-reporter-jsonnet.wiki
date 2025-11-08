# Alternative ways to handle dates in the Corporation Tax metadata.jsonnet file

## set a variable with the current year in it
_this has the advantage that you only need to edit the date in one place each year_
eg
```
local current_year = 2024;
```

### Tax Calculation Titles "2023   2024"
If you want the Detailed P&L and 'Tax Calculation' page titles to read 2023 2024\
You could format the string as below
```
local current_year = 2024;
...
		# This is one title shown on both P&L and Tax Calc eg "2023"
		"name": "" + (current_year-1), 
```
### Tax Calculation Titles "22/2023    23/2024"
If you want the Detailed P&L and 'Tax Calculation' page titles to read 22/2023 23/2024\
You could format the string as below
```
local current_year = 2024;
...
		# This is one title shown on both P&L and Tax Calc eg "22/2023"
		"name": "" + ((current_year-2)-2000) + "/" + (current_year-1), 
```

### Example In more context
```
local current_year = 2024;
{
...
  "accounting": {
...
	"date": "" + current_year + "-09-01",
	"periods": [
	    {
	      "name": "" + current_year,
	      "start": "" + (current_year-1) + "-09-01",
	      "end": "" + current_year + "-08-31"
	    },
	    {
	       # This is one title shown on both P&L and Tax Calc eg "22/2023"
	       "name": "" + ((current_year-2)-2000) + "/" + (current_year-1), 
	       # This is one title shown on both P&L and Tax Calc eg "2023"
	       //"name": "" + (current_year-1), 
	       "start": "" + (current_year-2) + "-09-01",
	       "end": "" + (current_year-1) + "-08-31"
	    },
```