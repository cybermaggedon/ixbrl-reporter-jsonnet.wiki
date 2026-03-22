# Processing Corporation Tax XHTML Submission errors

_See tips at bottom_

##  requires a duration but its context contains an instant.

computation requires a duration eg
	.in_year()

## The item ...  is not dimensionally valid.
The hypercube ...  requires dimension ... BusinessNameDimension but it is not reported.

Add both
```
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("territory", "uk"),
```
eg
```
    accts.library.round("tax-nic-deductions-off-payroll-working-rounded",
	"Off Payroll Working Tax & NIC deductions (Rounded)")
	.in_year()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("territory", "uk")
	.down(),
```

## The item ...  is not dimensionally valid ... does not allow dimension  ...  because it is closed
eg
```
The item '{http://xbrl.frc.org.uk/dpl/2025-01-01}DescriptionActivity' is not dimensionally valid.
The hypercube '{http://xbrl.frc.org.uk/dpl/2025-01-01}DetailedProfitLossHypercube' 
in role 'http://xbrl.frc.org.uk/dpl/roles/Hypercube-DetailedProfitLoss' 
does not allow dimension '{http://www.hmrc.gov.uk/schemas/ct/comp/2024-01-01}BusinessNameDimension' 
because it is closed.
```

In this case, there a set of Dimensions which had been used for two different values.  The solution was to make the unique.  
* One technique is to correctly add an Item1 or Item2 etc.
* Where the duplicate is not needed, it can be removed to fix this error.


##        <Text>Inconsistent duplicate fact values (dpl:DescriptionActivity)</Text>
        <Location>Computations</Location>

In this case, there a set of Dimensions which had been used for two different values.  The solution was to make the unique.  
* One technique is to correctly add an Item1 or Item2 etc.
* Where the duplicate is not needed, it can be removed to fix this error.


# Tips

## viewers
### Arelle shows things by
+ the ixbrl hierachy
+ what has been set

### ixbrl-parse
shows things by Dimension

The HMRC responses often communicate in relation to dimensions, so the ixbrl-parse is especially useful here.


