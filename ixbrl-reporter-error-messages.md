# ixbrl reporter error messages

## piecash._common.GnucashException: Database 'sqlite:///??????.gnucash' does not exist
Probably your gnucash file is in XML format.

Your last gnucash save may not have been the correct format; select Save As and format sqlite3 (not XML).

## KeyError: "Could not find object with {'name': 'Gross Turnover from inside OPW'} in 
or something similar.

The python gnucash reading module, has not found the account you have mentioned in mappings-ct.jsonnet.

