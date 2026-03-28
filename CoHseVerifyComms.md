
## Initial test - get company info
_This is harmless, and tests your credentials and access_

Assure the file ch-filing-config.json contains...

Of the three dates in the file, **made-up-date** has to be set to today's date.\
The other dates don't seem to matter
```
    "made-up-date": "2026-02-04",
```
Check the following are set
```
    "test-flag": "0",
    "package-reference": "4047",
```



"presenter-id" is ?\
"Your Companies House personal code" - **is used where**?

**Tip:** The file _state.json_ is important as its contains a counter.  It should be stored safely with your config and preserved as the counter gets updated.

## Command to Run
_Assume in a Python Virtual environment (venv)_
```
python -m ch_filing  -c ../my-accounts/ch-filing-config.json --state ../my-accounts/state.json  --get-company-data
```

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
