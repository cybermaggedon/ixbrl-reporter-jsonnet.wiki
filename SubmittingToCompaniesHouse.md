# Submitting to Companies House

## Install tool to support submission
_assuming you start in your directory .../my-accounts/_

### Ubuntu
```
cd ..
git clone https://github.com/cybermaggedon/companies-house-filing
```
### Windows
TBA
### Mac
TBA

---
Folder or directory structure looks like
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
```

## Authentication - obtaining 

[Link to how to apply to Companies House for presenter ID and presenter code](https://www.gov.uk/guidance/apply-to-file-with-companies-house-using-software)
* Follow the wizard, (Note that this toolkit does not require a credit account)

An email will arrive with both
  * presenter ID
  * presenter code

## Process

* Assuming you have your _accts.xhtml_ in a directory called _my-accounts/_ and _companies_house_filing/_ is a fellow child directory.
* Assuming you have followed [PrepareCompaniesHouseFile], so have the Makefile and credentials subdirectory.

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

### Verify Communications and Credentials with Companies House
[Verify comms with Companies House](CoHseVerifyComms)

### submitting accounts to Companies House

In the file _my-accounts/credentials/ch-local-credentials.jsonnet_ set the following dates
```
    "made-up-date": "2025-08-31", 
    "date-signed": "2026-03-26",
    "date": "2026-03-26",
```
* made-up-date should be set to the date the accounts were made up to - (the end of the period).
* date-signed set to today or the date the accounts were signed on
* date is today


Once set in a shell, run the following legally binding submission
```
cd my-accounts
make -f Makefile companies-house-submit-accounts
```
The successful submission returns something like
> Submission completed.\
> Submission ID is: S00001

About an hour later, check if the submission has been accepted by calling, replacing the S00001 with the above submission ID.
```
make -f Makefile companies-house-check-submission SUBMISSION_ID=S00001
```
A successful answer looks like
> E0000037417-S00001: ACCEPT

## Tactics
* The password 'authentication' should not be exposed within any version control system.



## Using version
companies-house-filing [v0.3.0](https://github.com/cybermaggedon/companies-house-filing/releases/tag/v0.3.0)