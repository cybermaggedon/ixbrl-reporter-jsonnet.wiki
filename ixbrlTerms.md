# IXBRL Terminology

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Anonymous dimension</summary>

The only technical innovation in the DPL taxonomies is the introduction of an ‘anonymous’ dimension,
the ‘Detailed analysis’ dimension. Aside from the ‘Total items’ default tag, this contains the tags ‘Item1’ through to ‘Item 40’. The dimension may be used with any line item tag in the DPL taxonomies. It allows users to tag individual data items for which no specific tag exists in the DPL taxonomy.

<a href="https://assets.publishing.service.gov.uk/media/5a7f9dc6ed915d74e33f7845/dpl-guide.pdf">Detailed Profit and Loss XBRL Taxonomies – User Guide</a>
Section 3.1
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Context</summary>
Every <B>value</B> in IXBRL has a 'context' which defines the basis it operates within.<BR>
Context is defined by an entity, time and segment.  Segment means a set of dimensions.<BR>
You can the ixbrl-dump tool to see the full context stack of a value; The tool shows every value indented with elements from the context.  
<code>
Entity: 12345678 
    Instant: 2021-03-01
        Dimension: {...}BusinessTypeDimension = {...}Company
        - {...}CompanyName: Example Biz Ltd.
        - {...}TaxReference: 8596148860
</code>
The value CompanyName set to Example Biz Ltd.  Its context is...<BR>
The entity.  This uses the UK's way of defining which business we're referring to which is to use the Companies House number<BR>
The time reference.  Time can be a period or a point in time.  In this case, it's a point in time which is, We suspect, the report issue date
A single dimension, which is the 'business type', in this case 'Company'. <BR>
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Context: example ProfitLossPerAccounts</summary>
<code>
Entity: 12345678
    Period: 2020-01-01 - 2020-12-31
        Dimension: {...}BusinessTypeDimension = {...}Trade
            Dimension: {...}LossReformDimension = {...}Post-lossReform
                Dimension: {...}TerritoryDimension = {...}UK
                - {...}ProfitLossPerAccounts: 1415.46 (GBP)
</code>
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Context: time reference</summary>
The time ref part of a context can be a point in time - common reference points are...<BR>
The report date<BR>
The end of an account period - asset values such as balance sheet items are reported on the final day of the period<BR>
The period of an account period - P&L values are measured over a year<BR>
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Detailed analysis dimension</summary>
See Anonymous dimension
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Dimension</summary>
A dimension is a single value, one member of a segment (which contains many dimensions)
eg
<code>
CompanyName: Example Biz Ltd.
</code>
The Dimension CompanyName's value is Example Biz Ltd.
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Hypercubes</summary>

There are 2 hypercubes.<BR>
We are only likely to be interested in the ‘Detailed profit and loss [Hypercube]’.

Detailed P&L data must only be tagged with dimension tags from dimensions contained in the Detailed P&L Hypercubes.<BR>
The two Hypercubes for Detailed P&L data are ‘Detailed profit and loss [Hypercube]’ and ‘Detailed profit and loss account reserve [Hypercube]’. (The latter Hypercube is only in the GAAP DPL taxonomy.)

<a href="https://assets.publishing.service.gov.uk/media/5a7f9dc6ed915d74e33f7845/dpl-guide.pdf">Detailed Profit and Loss XBRL Taxonomies – User Guide</a> Section 3.2
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Hypercube dimension tags</summary>

Each Hypercube has its own set of 'dimension tags'.  Some useful ones are:-

* Activity eg ‘Mining and quarrying’
* Expense type - This distinguishes, where required, between cost of sales, distribution costs and administrative expenses.
* Detailed analysis - The use of this ‘anonymous’ dimension enables the tagging of information for which no specific tag exists in the DPL taxonomies.
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Item1 tag</summary>
See Anonymous dimension
</details>


<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Segment</summary>
Each Context has a Segment.  Each Segment has one or more Dimensions.<BR>
The Dimensions in each Segment must be unique.  Like mathematical set theory.  No two Segments can have the same set of Dimensions.<BR>
Caveat: You can repeat a Segment with the same Dimensions, but only if all the values are identical.  
</details>




<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Taxonomy schema</summary>
A taxonomy is a means to hierarchically classify a series of related decomposable concepts.

The schema defines how these are to be communicated/represented.

Tip: Have a google of Taxonomy and schema
</details>


# Common Segments

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Business Type: trade</summary>
When you create a comp for a line where the business-type is trade, it would seem that you have to also provide Dimensions business-name, loss-reform and territory: eg
<code>
  accts.library.line(
	"adjustments-exempt-dividends",
	"Tax exempt dividends income deducted"
  )
	.in_year()
	.reverse_sign()
	.segment("business-name", "metadata.business.company-name")
	.segment("business-type", "trade")
	.segment("loss-reform", "post-loss-reform")
	.segment("territory", "uk"),
</code>
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Business Type: company</summary>
When you create a comp for a line where the business-type is company, It appears you don't provide extra segments
</details>

<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>Business Type: management-expenses</summary>
When you create a comp for a line where the business-type is management-expenses, It appears you don't provide extra segments
</details>


# Common Dimensions
<!-- ****************************************************** 
     ******************************************************  -->
<details>
<summary>territory</summary>
Examples when one should declare territory against a line, include <BR>
Business Type: trade
</details>

<!--

<details>
<summary>Title</summary>
.
</details>

-->