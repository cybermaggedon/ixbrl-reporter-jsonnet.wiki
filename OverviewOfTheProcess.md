# Output
This process will result in
* Production of a Balance Sheet XHTML document for Companies House 
* Profit and Loss XHTML document for HMRC Corporate Tax 
* CT600 PDF document for HMRC Corporate Tax
* Balance Sheet document submitted to Companies House
* Balance Sheet document, Profit & Loss document and CT600 document submitted to HMRC.

# High level steps
* Prepare accounts in _GnuCash_ book-keeping / accounting software tool
* Prepare and produce accounts (Companies House) xhtml file
* Prepare and produce corporation-tax (ct) xhtml file (with IXBRL tagging)
* Submit to Companies House 
* Submit Corporation Tax CT600 

# Prepare accounts in GnuCash book-keeping / accounting software tool
For the purposes of this toolkit, you need to have figures for the end of year submission within the years of interest (this and last).
Whether you prepare the accounts in a different package/paper etc and just transpose the year end or do the whole thing in gnucash is up to your preference.  
This tool will only look at whatever sub-set of the accounts, you configure the tool to look at.  It will ignore the others.  This tool can accumulate (add) up multiple set of accounts, so the hierarchy of accounts within gnucash is more for your convenience than this tool.

Normally gnucash saves file in an XML format.  There is an option to SaveAs _sqlite3_ format.  The format for this tool will need to be sqlite3.  Preparing the accounts in the XML format is harmless, so long as the final file to be read by this toolkit is in the sqlite3 format.

# Prepare and produce accounts (Companies House) xhtml file
* [Prepare and produce accounts (Companies House) xhtml file](PrepareCompaniesHouseFile)

# Prepare and produce corporation-tax (ct) xhtml file
* [Prepare and produce accounts (Corporation Tax) xhtml file](PrepareCorporationTaxFile)

# Submit to Companies House
* [Submit to Companies house](SubmittingToCompaniesHouse)

# Submit Corporation Tax CT600
* [Submitting CT600](https://github.com/cybermaggedon/ixbrl-reporter-jsonnet/wiki/SubmittingCT600)



## Downloads
* GnuCash accounting / bookkeeping tool [GnuCash download page](https://www.gnucash.org/download.phtml)
* Prepare accounts (for Companies House) in a xhtml, using [ixbrl-reporter-jsonnet](https://github.com/cybermaggedon/ixbrl-reporter-jsonnet) and [ixbrl-reporter](https://github.com/cybermaggedon/ixbrl-reporter)
* Prepare corporation-tax xhtml file using [ixbrl-reporter-jsonnet](https://github.com/cybermaggedon/ixbrl-reporter-jsonnet) and [ixbrl-reporter](https://github.com/cybermaggedon/ixbrl-reporter)
* View the xhtml ixbrl tags with [Arelle tool](https://arelle.org/arelle/pub)
* Submit to Companies House using [companies-house-filing](https://github.com/cybermaggedon/companies-house-filing) tool
* Submit Corporation Tax CT600 using [ct600](https://github.com/cybermaggedon/ct600) tool
* [ixbrl-parser](https://github.com/cybermaggedon/ixbrl-parse/wiki) for debugging IXBRL tagging