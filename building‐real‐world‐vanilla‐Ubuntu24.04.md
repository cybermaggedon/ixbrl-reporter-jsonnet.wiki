# Building the Real World example within Ubuntu 24.04
_motivation is to demonstrate that real world will build in situ_

* Follow the instructions found here: [[InitialJsonnetExampleOnUbuntu24.04‐CT]]

continuing in the bash shell


* download gnucash and its python3 bindings, also sqlite3 support
```
sudo apt-get install gnucash python3-gnucash
sudo apt-get install libdbd-sqlite3
```


* leave any venv, so can see global python libraries
```
deactivate
```

* demonstrate without changing the input file that it works.\
_caveat: gnucash support for sqlite needs to have been loaded_
```
cd real-world/create-accounts
./construct-accounts
```
* Use gnucash on the compressed-XML file created, to save it in SQLite format.
```
cd ../..
gnucash real-world/real-world.gnucash
```

Now save as SQLite
* Close any displayed  "Tip of the day"
* click File; Save As
* On the Data Format menu select 'sqlite3'
* select the name of the file 'real-world.gnucash'
* click 'Save As'
* Accept 'yes' to the warning 'Are you sure you want to overwrite it?'
* close GnuCash

* Activate this virtual environment:
```
source ../.venv/bin/activate
```

* build the report of the accounts
```
make -f Makefile.real-world
```

# Potential Issues

## Exception: Database 'sqlite:///real-world/real-world.gnucash' does not exist (please use create_book to create GnuCash books from scratch).

Suggest the created file is not SQLITE.  Have you installed gnucash support for saving as SQLITE?\
As a check: Try running the linux command:
```
file real-world.gnucash
```
should report\
"real-world.gnucash: SQLite 3.x database..."\
not "real-world.gnucash: gzip compressed data..."

## Versions
* Ubuntu 24.04 (Oct 2025)
* Python 3.12.3
* ixbrl-reporter v1.2.0
* ixbrl-reporter-jsonnet v1.2.3