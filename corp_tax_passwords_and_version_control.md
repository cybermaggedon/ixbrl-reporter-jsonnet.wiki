# avoiding storing passwords
_about version controlling your Corporation tax connection info without the password being captured_


## The file you configure
_this example connection file is the one for validating your Corporate Tax submission_\
filename:ct-filing-config-TIL.jsonnet
```
/*
contents of  'ct-pw.jsonnet'
{
	"password": "G4nd4lf",
}

*/

local pw = import 'ct-pw.jsonnet';

local submission = 
{
    "company-type": 0,
    "declaration-name": "Jo Smith",
    "declaration-status": "Director",
    "_username is the Government Gateway user ID which looks like a 12 character identity": "EC8...",
    "password": "ThisWillBeReplacedFromFile", // is the password associated with this login
    "username": "012345678911", // is the Government Gateway user ID which looks like a 12 character identity": "EC8...",
    "vendor-id": "1234",
    "software": "ct600",
    "software-version": "1.0.0",
    "_comment": "The following without -TIL becomes a live submission",
    "class": "HMRC-CT-CT600-TIL", // The following without -TIL becomes a live submission
    "gateway-test": "0",  // should be 0, only 1 when url is test-transaction-engine.
    "url": "https://transaction-engine.tax.service.gov.uk/submission", // this is the transaction-engine, not test-transaction-engine
    "title": "Mr",
    "first-name": "Joseph",
    "second-name": "Smith",
    "email": "jo.smith@gmail.com",
    "phone": "447123456789",
    "timestamp": "2026-02-05T00:00:00"
} + pw;


submission
```

## the file containing the password
(not configured)\
called ct-pw.jsonnet
```
{
	"password": "JollyHockeySt1cks",
}
```


## optional version control example: git
if using git version control system\
append to your .gitignore file
```
ct-pw.jsonnet
```


## Makefile 
_extract from_

```
ct-filing-config-TIL.json:    ct-filing-config-TIL.jsonnet    ct-pw.jsonnet
	jsonnet   $<   >   $@
```