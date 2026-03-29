


## CT600 Tool Installation
Assuming under a directory _accounts-ixbrl_ or something similar where ixbrl-reporter/ is also a subdirectory as is my-accounts/\
See [CT600 wiki](https://github.com/cybermaggedon/ct600-fill/wiki)

## Dependencies
* [ixbrl-parse](https://github.com/cybermaggedon/ixbrl-parse)

## Running
Run in the ct600 directory.

Assuming your data is in a different directory eg ../my-accounts.  

Assuming ixbrl-parse is in ../ixbrl-parse



```
cd ct600
export PYTHONPATH=../ixbrl-parse//:$PYTHONPATH
pip install number-parser rdflib aiohttp 
python -m ct600 --computations ../my-accounts/accts-ct.xhtml --output-form-values > ../my-accounts/form-values.yaml
```

## Verification of the CT600 form entries
Viewing the populated CT600 pdf is effectively done using the viewer [ct600-fill](https://github.com/cybermaggedon/ct600-fill/wiki)\
Assuming that the CT600.pdf in ct600-fill is the latest from [HMRC page with the CT600 form (2026)](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3) and it has been downloaded 

Assuming spec.json has been copied from ct600-fill to  ../my-accounts/ and any tweaks to improve readability added.


Note spec.json is used to map CT600 entries to xy coords in the pdf.  
The Y values are from the bottom of the page.  
If they are annoyingly out, tweak them manually using spec.json.  Subtracting 1 or 2 is often enough.

# Trial Submission
_using the makefile outlined below_\
``` make ct-trial ```\
or\
``` ct-trial-formatted ```

# Live Submission
_assuming the Makefile in examples/my-accounts is being used_
```
make corporation-tax-submission
```
Expect to see messages along with
> Submission was successful.

# Build Error messages
## ModuleNotFoundError: No module named 'ixbrl_parse' 
[Install cybermaggedon's ixbrl_parse](https://github.com/cybermaggedon/ixbrl-parse/wiki/Install_Ubuntu_Linux)

# upload response error messages
## <Text>Parsing Error : Element ' ... GatewayTest' has a value which does not match the fixed value defined in the DTD/Schema.</Text>
The test message url is pointing to live submission server. config file should have\
```
    "url": "https://transaction-engine.tax.service.gov.uk/submission",\
    "test-flag": "0",
```

## <Text>Authentication Failure. The supplied user credentials failed validation for the requested service.</Text>
Ensure the following are correct for HMRC Corporation Tax login.  Try a manual login to check.
```
    "username": "123456789123", // is the Government Gateway user ID which looks like a 12 character identity": "EC8...",
    "password" : "TBA", // is the password associated with this login
    "url": "https://transaction-engine.tax.service.gov.uk/submission",
    "class": "HMRC-CT-CT600-TIL", // The following without -TIL becomes a live submission
```

# XML errors
_Its not always obvious about whether the CT600 is at fault or the XHTML_\
The error messages don't seem to be about the XHTML, until the CT600 is correct.\
Cut and paste the XML into response.xml
```xmllint --format response.xml```

Or do something like (unix)\
_assumes you have xmllint installed_
```
make ct-trial|grep '<' | xmllint --format  -
```


## cvc-minExclusive-valid: Value '0.00' is not facet-valid with respect to minExclusive '0.0' for type 'null'.
in your form-values.yaml, the referenced 0.0 entries need changing to a blank value (delete the 0.0 or 0.00).

Tip: Use ct600-fill tool to see hierarchy - Chapter and section.

## CompanyTaxCalculation Error
```
       <Location>/hd:GovTalkMessage[1]/hd:Body[1]/ct:IRenvelope[1]/ct:CompanyTaxReturn[1]/ct:CompanyTaxCalculation[1]/ct:CorporationTaxChargeable[1]/ct:FinancialYearOne[1]/ct:Details[1]</Location>
        <Application>
          <Messages xmlns="http://www.govtalk.gov.uk/validation/messages/1">
            <DeveloperMessage>cvc-complex-type.2.4.b: The content of element 'ct:Details' is not complete. One of '{"http://www.govtalk.gov.uk/taxation/CT/5":Tax}' is expected.</DeveloperMessage>
          </Messages>
```
The above message is actually complaining about the contents of the table in the section called _Tax Calculation_ in the CT600.\
In 2025 this was box 330 and 380 on the CT600.

# Corporation Tax XHTML Errors
These are [rejections issued by the HMRC servce](CorpTaxXHTMLSubmissionErrors)


# Resources
Google [Corporation Tax online service validation rules](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://assets.publishing.service.gov.uk/media/6627a971838212a903a7e617/CT-online-valid-rules-v1.17a.odt&ved=2ahUKEwjY8-GK_pyTAxUPUEEAHTBbM5gQFnoECA0QAQ&usg=AOvVaw13ucGwwAZnAqzwq3tYJ5CU)

# Makefile rules
```
JSONNET=../ixbrl-reporter-jsonnet
CT_SRC=$(wildcard my_accounts/*ct.jsonnet) my_accounts/off-payroll-working.jsonnet
CH_SRC=$(wildcard my_accounts/*ch.jsonnet) my_accounts/logo.jsonnet my_accounts/signature.jsonnet my_accounts/local-notes.libsonnet

accts-ct.xhtml: ${CT_SRC}
accts-ch.xhtml: ${CH_SRC}



ct-trial: accts-ct.xhtml ct-filing-config-TIL.json
	cd ../ct600 && export PYTHONPATH=../ixbrl-parse//:$$PYTHONPATH && python -m ct600 --config ../my-accounts/ct-filing-config-TIL.json --accounts ../my-accounts/accts-ch.xhtml --computations ../my-accounts/accts-ct.xhtml --form-values  ../my-accounts/form-values.yaml --submit


TMPF=/tmp/ct-trial.log
ct-trial-formatted: accts-ct.xhtml ct-filing-config-TIL.json   accts-ch.xhtml   ct600-fill
	cd ../ct600 && export PYTHONPATH=../ixbrl-parse//:$$PYTHONPATH && python -m ct600 --config ../my-accounts/ct-filing-config-TIL.json --accounts ../my-accounts/accts-ch.xhtml --computations ../my-accounts/accts-ct.xhtml --form-values  ../my-accounts/form-values.yaml --submit  > ${TMPF}
	# report if successful, or show the errors
	grep "was successful." ${TMPF} || ( grep  '<'  ${TMPF} | xmllint --format - )


ct600-fill:
	cd ../ct600-fill && export PYTHONPATH=../ixbrl-parse//:$$PYTHONPATH && python ct600_fill --ct600 ${CT600_TEMPLATE}  --spec ${CT600_SPEC} --input ../my-accounts/form-values.yaml --output ../output.pdf



# Create the Corporate Tax Credentials json file, used by ct600
# WARNING: ct-filing-config-TIL.json should not be version controlled, neither should credentials/ct-pw.jsonnet
# both contain a password
ct-filing-config-TIL.json:   credentials/ct-filing-config-TIL.jsonnet   credentials/ct-local-credentials.jsonnet   credentials/ct-pw.jsonnet
	jsonnet $<   > $@


# Create the Corporate Tax Credentials json file, used by ct600
# WARNING: ct-filing-config-live.json should not be version controlled, neither should credentials/ct-pw.jsonnet
# both contain a password
ct-filing-config-live.json:   credentials/ct-filing-config-live.jsonnet   credentials/ct-local-credentials.jsonnet   credentials/ct-pw.jsonnet
	jsonnet $<   > $@


# Create the Corporate Tax Credentials json file, used by ct600
# WARNING: ch-filing-config.json should not be version controlled, neither should credentials/ch-pw.jsonnet
# both contain a password
ch-filing-config.json: credentials/ch-filing-config.jsonnet    credentials/ch-local-credentials.jsonnet   credentials/ch-pw.jsonnet
	jsonnet $<   > $@




%.xhtml: %.json
	cp $< tmp_$<
	ixbrl-reporter $< report ixbrl > $@

%.json: ${TEMPLATE}/%.jsonnet
	jsonnet $< -J ${JSONNET}  > $@


```


# Assumptions
* You are running in a python Virtual Environment (venv)
* The tool _xmllint_ has been installed
* Your building your login credentials into ch-filing-config.json from a subdirectory called credentials

## Reference
[HMRC page with the CT600 form 2025](https://www.gov.uk/government/publications/corporation-tax-company-tax-return-ct600-2015-version-3)


# Versions used
* ixbrl-parse 0.10.1
* ct600 1.4.3

