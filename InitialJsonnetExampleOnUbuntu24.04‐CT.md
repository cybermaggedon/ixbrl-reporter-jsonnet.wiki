# Getting a Corporate Tax example to be produced within Ubuntu 24.04
_This generates one of the example Corporation Tax returns (that includes the P&L)_
## The Procedure
open a bash shell.\
_This procedure expects you to run the ixbrl-reporter python code in a Virtual Environment (venv) and requires jsonnet support._
* Install venv and jsonnet support by:
```
sudo apt install python3-venv
sudo apt install jsonnet
```
* create a top directory to work in
```
mkdir -p ~/dev/accounts-ixbrl; cd ~/dev/accounts-ixbrl
```
* Setup a venv
```
python3 -m venv .venv
```
* Activate this virtual environment:
```
source .venv/bin/activate
```
_This is going to create a sub-directory below the current directory and populate that new sub-directory._
* Download ixbrl-reporter and ixbrl-reporter-jsonnet
```
git clone https://github.com/cybermaggedon/ixbrl-reporter.git
git clone https://github.com/cybermaggedon/ixbrl-reporter-jsonnet.git
```
* checkout known compatible working versions of both projects\
_please ignore warnings about a detached HEAD_
```
cd ixbrl-reporter-jsonnet
git checkout v1.1.0
cd ..
cd ixbrl-reporter
git checkout v1.2.0
```
* Install the ixbrl-reporter into the venv
```
pip install .
```
* generate the configuration (json) and the accounts (ixbrl)\
_the sed command is required as a minor workaround_
```
cd ../ixbrl-reporter-jsonnet
jsonnet example-ct/example-ct.jsonnet -J . -o example-ct.json
sed -i -E 's/(kind.*)(gnucash)/\1piecash/g' example-ct.json
ixbrl-reporter example-ct.json report ixbrl > example-ct.xhtml
```
voila

* to view them in firefox
```
firefox example-ct.xhtml
```
* If you want to leave the virtual environment, you can run: 
```
deactivate
```
## Versions
* Ubuntu 24.04 (Oct 2025)
* Python 3.12.3
* ixbrl-reporter v1.2.0
* ixbrl-reporter-jsonnet v1.1.0