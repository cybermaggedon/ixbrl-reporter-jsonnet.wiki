# Process Validation
_This section allows you to gain confidence that your installation is working and shows you how to build the boilerplate examples_

## Install the real-world example
Follow the Companies house procedure
* [Page on how to prepare the Companies House xhtml file](PrepareCompaniesHouseFile)

# Process
* _This section assumes you have the infrastructure, and is for building your own_

* _assumes your workings are in a folder my-accounts.  It assumes the corporate tax files are in a sub-directory called my_accounts_
* _assumes you have based your my-accounts on the ixbrl-reporter-jsonnet/examples/my-accounts and its dependent files_

Assuming you have a makefile called Makefile and a rule
> corptax.xhtml:
```
make -f Makefile  JSONNET_DATA=../ixbrl-reporter-jsonnet  corptax.xhtml
```
## Viewing Output
* to view them in firefox
```
firefox corptax.xhtml
```

## Assumptions

~/dev/accounts-ixbrl/my-accounts
> contains\
> Makefile

~/dev/accounts-ixbrl/my-accounts/my_accounts 
> contains\
>   corptax.jsonnet   comps-ct.jsonnet    mapping-ct.jsonnet   \
>   accts-ct.jsonnet          metadata-ct.jsonnet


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
