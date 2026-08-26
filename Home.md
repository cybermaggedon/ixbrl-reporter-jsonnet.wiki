Welcome to the ixbrl-reporter-jsonnet wiki!

# Warranty

This code and documentation comes with no warranty whatsoever.  See the
[LICENSE](../blob/master/LICENSE) file for details.  The contributors to this
document are not accountants, and this is not accounting advice.

It is possible that this code could be useful to you in meeting regulatory
reporting requirements for your business.  It is also possible that the
software could report misleading information which could land you in a lot of
trouble.  Check everything, and if you don't know how to be compliant, ask a
professional.

# Working though an example
_These are procedures relating to specific targets_

## Ubuntu Linux 24.04
* [Simple demonstration of Corporate Tax report](InitialJsonnetExampleOnUbuntu24.04‐CT) - Using a supplied example to produce the example Corporate Tax ixbrl report
* [External Micro Account Example](chExampleBuildOutsideGitHubUbuntu) - Micro entity accounts example (no P&L) build outside the repo
* [External Corporation Tax Example](ct‐eg‐built‐outside‐GitHub‐Ubuntu24.04) - Corporate Tax accounting report example - built outside the repo.
* [Building the supplied Real-World](building‐real‐world‐vanilla‐Ubuntu24.04) - exercising the unchanged real world template

# Producing your own accounts
* See [The Overview of the Process](OverviewOfTheProcess)
* see the page [ixbrl‐reporter-for-UK-filing](ixbrl‐reporter-for-UK-filing) - Provides notes from a user on their recommended route

# Customisations
* [[Corporation Tax - metadata.jsonnet current year handling opportunity]] - make changing the year less error prone
* [[Remove a Profit and Loss cost line from Corporation Tax]] - Reducing clutter from the P&L report
* [[Adding a constant value]] - add a 'True' value declaration to front page
* [[Adding a page]] - add an extra page to a Corporation Tax report
# Issues
* [[ixbrl reporter error messages]]
# Validating the ixbrl tags embedded in the XHTML
* [Dumping out the contained ixbrl tags with ixbrl-dump (part of ixbrl-parse)](https://github.com/cybermaggedon/ixbrl-parse/wiki/xhtml_validation)
# Tricks
* [Avoiding storing your HMRC Corporation Tax submission passwords in version control](https://github.com/cybermaggedon/ixbrl-reporter-jsonnet/wiki/corp_tax_passwords_and_version_control) (eg git or subversion)
# IXBRL
* [Terminology](ixbrlTerms)
# Contributing
* [Contributing procedure](ContributingToCodeBase) - fork, update, test, Pull request