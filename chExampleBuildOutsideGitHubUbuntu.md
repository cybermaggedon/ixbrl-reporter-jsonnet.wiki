# Companies House example built outside GitHub copy - Ubuntu 24.04
_The motivation is to be able to download the latest GitHub version without changing or git-stashing your own files_

* Follow the instructions found here: [[InitialJsonnetExampleOnUbuntu24.04‐CT]]

continuing in the bash shell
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
```
The intention is to achieve the above directory structure
* make a directory; in the directory above ixbrl-reporter-jsonnet and copy across the example files\
_assuming the current directory is ixbrl-reporter-jsonnet_
```
mkdir ../example-accts
cp -R   example-accts   example2.gnucash  Makefile.example-accts  ../example-accts  # -R means recursive copy
cd ../example-accts
```
* Build the ixbrl accounting report
```
make -f Makefile.example-accts  JSONNET_DATA=../ixbrl-reporter-jsonnet
```

* view the result
```
 firefox example-accts.xhtml
```




# Advantages
Use git to version control your files independently of the GitHub repo version


## Versions
* Ubuntu 24.04 (Oct 2025)
* Python 3.12.3
* ixbrl-reporter v1.2.0
* ixbrl-reporter-jsonnet v1.2.2