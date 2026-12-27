<a className="gh-badge" href="https://datahub.io/core/edgar"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

The SEC gives away the filings of every US-listed company, as long as your script says who it is. A guide to getting data out of EDGAR, its free database of company filings, including annual and quarterly reports. Notes on company identifiers and bulk downloads, the SEC's guide to its financial statement data sets, and an old example script; no filings are included.

The SEC [describes it](https://www.sec.gov/search-filings) as "free public access to millions of informational documents filed by publicly traded companies and others".

## Human Interface

See https://www.sec.gov/search-filings

## Bulk Data

The SEC serves every filing over HTTPS (its old FTP service is closed). See the SEC's guide to [accessing EDGAR data](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data).

**Scripts must say who they are.** Send a `User-Agent` header with your company name and a contact email (for example `Example Company admin@example.com`) and make no more than 10 requests a second. The SEC may block requests that don't.

The SEC also has free JSON interfaces that need no key, at [data.sec.gov](https://www.sec.gov/search-filings/edgar-application-programming-interfaces): a company's filing history is at `https://data.sec.gov/submissions/CIK0000051143.json` and all the figures it has reported at `https://data.sec.gov/api/xbrl/companyfacts/CIK0000051143.json` (use the 10-digit CIK, zeroes included).

Each company in EDGAR gets an identifier known as the CIK which is a 10 digit
number. You can find the CIK by searching EDGAR using a name or stock market
ticker.

For example, [searching for IBM by ticker][ibm-search] shows us that
the CIK is `0000051143`.

Note that leading zeroes are often omitted so this
would become `51143`.

[ibm-search]: http://www.sec.gov/cgi-bin/browse-edgar?CIK=ibm&action=getcompany

Next each submission receives an 'Accession Number' (acc-no). For example,
IBM's quarterly financial filing (form 10-Q) in October 2013 had accession
number: `0000051143-13-000007`.

### HTTPS File Paths

Given a company with CIK (company ID) XXX (omitting leading zeroes) and
document accession number YYY (acc-no on search results) the path would be:

File paths are of the form:

    /edgar/data/XXX/YYY.txt

For example, for the IBM data above it would be:

https://www.sec.gov/Archives/edgar/data/51143/0000051143-13-000007.txt

Note, if you are looking for a nice HTML version you can find it in the
Archives section at a similar URL (a folder named after the accession number without
dashes, then the accession number plus `-index.htm`):

http://www.sec.gov/Archives/edgar/data/51143/000005114313000007/0000051143-13-000007-index.htm

### Indices

If you want to get a list of all filings you'll want to grab an Index. As the help page explains:

> The EDGAR indexes list the following information for each filing: company
> name, form type, central index key (CIK), date filed, file name (including
> folder path).
> 
> Four types of indexes are available:
> 
> * company — sorted by company name
> * form — sorted by form type
> * master — sorted by CIK number
> * XBRL — list of submissions containing XBRL financial files, sorted by CIK
>   number; these include Voluntary Filer Program submissions

URLs are like:

https://www.sec.gov/Archives/edgar/full-index/2008/QTR4/master.gz

That is, they have the following general form:

    https://www.sec.gov/Archives/edgar/full-index/`{YYYY}`/QTR`{1-4}`/`{index-name}`.[gz|zip]

So for XBRL in the 3rd quarter of 2010 we'd do:

https://www.sec.gov/Archives/edgar/full-index/2010/QTR3/xbrl.gz

### CIK lists and lookup

The SEC publishes a full list of company names and their CIK codes at https://www.sec.gov/Archives/edgar/cik-lookup-data.txt, and a list of tickers with their CIK codes at https://www.sec.gov/files/company_tickers.json.

If you want to look up a CIK or company by its ticker you can do the following query against the normal search system:

http://www.sec.gov/cgi-bin/browse-edgar?CIK=ibm&Find=Search&owner=exclude&action=getcompany&output=atom

Then parse the atom to grab the CIK. (If you prefer HTML output just omit output=atom).

There is also a company name to CIK lookup here:

https://www.sec.gov/search-filings/cik-lookup

## Parsing XBRL Data

See `scripts` and the README there. The script dates from 2014, is written for Python 2 and relies on a [library](https://github.com/andrewkittredge/financial_fundamentals) last changed in 2015, so treat it as an example. For new work use the JSON interfaces above, or the SEC's quarterly [Financial Statement Data Sets](https://www.sec.gov/dera/data/financial-statement-data-sets.html).
