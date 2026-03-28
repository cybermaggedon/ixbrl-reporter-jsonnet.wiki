
## Initial test - get company info
_This is harmless, and tests your credentials and access_

* Assuming you have your _accts.xhtml_ in a directory called _my-accounts/_ and _companies_house_filing/_ is a fellow child directory.
* Assuming you have followed [PrepareCompaniesHouseFile], so have the Makefile and credentials subdirectory.
* Assuming your python virtual environment (venv) is in the Containing directory.

Folder or directory structure assumed to look like
```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
graph TD;
top[Containing directory]
top-->my-accounts;
top-->companies-house-filing;
top --> ixbrl-reporter;
top --> ixbrl-reporter-jsonnet;
my-accounts-->my_accounts;
my-accounts-->credentials;
my-accounts-->real-world;
```


In the file _my-accounts/credentials/ch-local-credentials.jsonnet_ set the following dates to today
```
    "made-up-date": "2026-03-26", // For initial test the made-up-date should all be today
    "date-signed": "2026-03-26",
    "date": "2026-03-26",
```
in a shell, run the following
```
cd my-accounts
make -f Makefile ch-trial
```

**Tip:** The file _state.json_ is important as its contains a counter.  It should be stored safely with your config and preserved as the counter gets updated.


# Errors
## python: not found
If you are using a python venv (virtual environment) - have you started it?
``` source .venv/bin/activate ```
## Exception: Authorisation Failure

Check your configuration to ensure the company number, and authentication code are correct.\
The above is pretty self explanatory, though on a positive note: it did mean the python ran, and a connection was attempted.

With the single sign-on change it was necessary to rerequest credentials.  This may be an annual task,  On the companies house website.\
Find text like the following
> **Using software to file with Companies House**\
> You’ll need to [apply to file with Companies House using software](https://www.gov.uk/guidance/apply-to-file-with-companies-house-using-software). We’ll create your presenter account and give you a presenter ID and code.

This [link](https://www.gov.uk/government/organisations/companies-house/about/about-our-services) was good in 2026

## Exception: Invalid testmode selected. You must use a test efiling presenter account and set the test mode.
The above does indicate that authorisation succeeded.

Set
```
    "test-flag": "0",
```
## Exception: Request date must be today's date or before 30/06/2016

Set the made-up-date to today
```
    "made-up-date": "2026-02-04",
```

## Exception: no such child: {http://www.govtalk.gov.uk/CM/envelope}Thoroughfare
_Comms and credentials have been successfully proven_

Given that this is a return field, the comms has been proven, so submission attempt can proceed.
