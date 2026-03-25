# Install ixbrl-reporter-jsonnet
**ixbrl-reporter-jsonnet** requires **ixbrl-reporter** to be  installed to produce the Corporate Tax file and also the Companies House file\
This example assumes Ubuntu 24.04\
_This only installs the toolkit_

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
git checkout v1.2.2
cd ..
cd ixbrl-reporter
git checkout v1.2.0
```
* Install the ixbrl-reporter into the venv
```
pip install .
```