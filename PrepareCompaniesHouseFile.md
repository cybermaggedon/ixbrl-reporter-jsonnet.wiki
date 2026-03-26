# Process Validation
_This section allows you to gain confidence that your installation is working and shows you how to build the boilerplate examples_

## Ubuntu
* [Install ixbrl-reporter and jsonnet extension  Ubuntu](ixbrl‐reporter‐jsonnetInstallUbuntu)

Become familiar with building an example outside the GitHub controlled software
* [Recommended approach to work outside the GitHub controlled files](chExampleBuildOutsideGitHubUbuntu)\
_The above provides a template to start from_

## Mac
TBA
## Windows
TBA

# Process
* _This section assumes you have the infrastructure, and is for building your own_
* _This assumes your workings are in folder external to the downloaded github ixbrl-reporter-jsonnet_
* _assumes your workings are in a folder my-accounts.  It assumes both companies house files and accounts files are within this one directory structure_
* _assumes you have based your my-accounts on the ixbrl-reporter-jsonnet/examples/my-accounts and its dependent files_

Assuming you have a makefile called Makefile and a rule
> accts.xhtml:
```
make -f Makefile  JSONNET_DATA=../ixbrl-reporter-jsonnet  accts.xhtml
```
## Viewing Output
* to view them in firefox
```
firefox accts.xhtml
```


## Assumptions

~/dev/accounts-ixbrl/my-accounts
> contains\
> gnucash file, Makefile

~/dev/accounts-ixbrl/my-accounts/my_accounts 
> contains\
> > accts.jsonnet        comps-ct.jsonnet   mapping-accts.jsonnet  metadata-ct.jsonnet\
> > comps-accts.jsonnet  corptax.jsonnet   logo.jsonnet     mapping-ct.jsonnet\
> > metadata.jsonnet     signature.jsonnet

~/dev/accounts-ixbrl/my-accounts/real-world
> contains\
> real-world.gnucash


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
top --> ixbrl-reporter;
top --> ixbrl-reporter-jsonnet;
my-accounts-->real-world;
my-accounts-->my_accounts;
```

# See Also
* [[Remove-a-Profit-and-Loss-cost-line-from-Corporation-Tax]]
* [[Adding-a-constant-value]]
* [[Adding-a-page]]
* [Adding a note](Note-add-value-lookup) - includes how to reference to variables from the note
