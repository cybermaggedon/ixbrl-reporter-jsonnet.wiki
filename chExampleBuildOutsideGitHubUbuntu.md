# Building examples/my-accounts in a folder outside the GitHub folder
_building examples/my-accounts remotely, and make the examples/my-accounts files available as a starting point_\
_The motivation is to be able to keep current with the latest GitHub versions of the ixbrl reporter etc without changing or git-stashing your own files_

# Build Companies House and Corporation Tax xhtml files
Page aimed at _Ubuntu 24.04_

* Follow the instructions found here: [[InitialJsonnetExampleOnUbuntu24.04‐CT]]

## The directory structure is going to look like
```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
graph TD;
top[Containing directory]
top-->my-accounts;
top --> ixbrl-reporter;
top --> ixbrl-reporter-jsonnet;
top --> ixbrl-parse;
top --> ct600;
top --> ct600-fill;
my-accounts-->my_accounts;
my-accounts-->credentials;
my-accounts-->real-world;
```
## Populating my-accounts
The intention is to achieve the above directory structure
* make a directory; in the directory above ixbrl-reporter-jsonnet and copy across the example files\
_assuming the current directory is ixbrl-reporter-jsonnet_
```
mkdir ../my-accounts
cp -R examples/my-accounts/* ../my-accounts
cd ../my-accounts
```
### Generate the example real-world.gnucash
following the instructions

* First ensure The gnucash books have the correct set of empty accounts. [The account structure was done December 2023 here](https://github.com/cybermaggedon/ixbrl-reporter-jsonnet/tree/9daa5e1c467aad0d41d84cec72c466533f666942/real-world). Through that link, look for subdirectory create-accounts and the python script within.

* The file the python script generates, _real-world.gnucash_, needs to be moved to the location _my-accounts/real-world/real-world.gnucash_.
* Please populate some dummy figures in the gnucash for years 1st Jan 2022, 1st Jan 2023 and 1st Jan 2024. eg Sales and Insurance, contra'd with any bank account.
* Finally please assure the gnucash has had a _Save As_ 'sqlite3' format.

### Build the ixbrl accounting report
_Please ignore SAWarnings when the xhtml is being built_
```
make -f Makefile  JSONNET_DATA=../ixbrl-reporter-jsonnet accts.xhtml
make -f Makefile  JSONNET_DATA=../ixbrl-reporter-jsonnet corptax.xhtml
```

* view the results
```
firefox accts.xhtml
firefox corptax.xhtml
```




# Advantages
Use git to version control your files independently of the GitHub repo version


## Versions
* Ubuntu 24.04 (Oct 2025)
* Python 3.12.3
* ixbrl-reporter v1.2.1
* ixbrl-reporter-jsonnet v1.2.2