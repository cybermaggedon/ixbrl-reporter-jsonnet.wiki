# Corporate Tax example built outside GitHub copy - Ubuntu 24.04
_The motivation is to be able to download the latest GitHub version without changing or git-stashing your own files_

* Follow the instructions found here: [[InitialJsonnetExampleOnUbuntu24.04‐CT]]

continuing in the bash shell
* make a directory; in the directory above ixbrl-reporter-jsonnet and copy across the example files\
_assuming the current directory is ixbrl-reporter-jsonnet_
```
mkdir ../example-ct
cp -R example-ct example2.gnucash ../example-ct  # -R means recursive copy
cd ../example-ct
```
* populate the Makefile (paste the following into a file called Makefile.example-ct)
```
TEMPLATE=example-ct
INPUTS=$(wildcard ${TEMPLATE}/*)
JSONNET=../ixbrl-reporter-jsonnet

all: ${TEMPLATE}.xhtml

FORCE:

%.xhtml: %.json FORCE
	sed -i -E 's/(kind.*)(gnucash)/\1piecash/g' $<
	ixbrl-reporter $< report ixbrl > $@

${TEMPLATE}.json: ${INPUTS}
	jsonnet ${TEMPLATE}/${TEMPLATE}.jsonnet -J  ${JSONNET}  -o $@


clean: FORCE
	- rm ${TEMPLATE}.xhtml ${TEMPLATE}.json

rebuild: clean ${TEMPLATE}.xhtml
```
* Build the ixbrl accounting report
```
make -f Makefile.example-ct
```
* Optionally force a rebuild
```
make -f Makefile.example-ct rebuild
```

* view the result
```
 firefox example-ct.xhtml
```




# Advantages
Use git to version control your files independently of the GitHub repo version

# Limitations
The makefile is only relevant to Linux due to dependency on _sed_ tool for search and replace

## Versions
* Ubuntu 24.04 (Oct 2025)
* Python 3.12.3
* ixbrl-reporter v1.2.0
* ixbrl-reporter-jsonnet v1.1.0