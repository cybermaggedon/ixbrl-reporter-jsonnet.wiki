# Procedure to contribute
_fork, update, test, Pull request_

* Use GitHub to fork \
from GitHub, Drop down 'Fork' and select 'Create a new Fork'
from your own Repositories area
```
git clone ... ixbrl-reporter-jsonnet.git
```
* Download the test harness
```
cd ixbrl-reporter-jsonnet
git clone https://github.com/yugui/jsonnetunit.git
```
* run all the tests (to confirm they pass before you start)
```
./run_tests.sh all
```
* optionally run a sub-set eg integration
```
./run_tests.sh integration
```
* Make changes
* run the tests
* create a pull request
# Notes
* None of the test (2025) require a python environment
