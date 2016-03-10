# Overview

| Method | Path                       | Produces  |
|--------|----------------------------|-----------|
|GET     | mep/residences             | JSON      |
|GET     | mep/subscriptions          | JSON, CSV |
|GET     | mep/subscriptions/calendar | JSON      |
|GET     | mep/borrowed               | JSON      |

# URI Syntax
The base URI for the MEP API is described as follows:
```
{scheme}://{host}:{port}/{prefix}/
```
The current MEP base URI is the following:

> http://libdhc2.princeton.edu:8080/exist/restxq/

**This URI is subject to change.**

# Media Types
MEP supports two media types: text/csv and application/json. The latter is 
returned by default. Supply an Accept header when making a request to specify 
a particular type. E.g.,

> curl -H'Accept:text/csv' http://libservdhc2.princeton.edu:8080/exist/restxq/mep/subscriptions


# Descriptions
## mep/residences
| Method | Path                       | Produces  |
|--------|----------------------------|-----------|
|GET     | mep/residences             | JSON      |

The MEP personography database contains addresses culled from the library card database.

Returns an array of residence objects with the following properties:
* viafid : the viaf identifier of the person at this residence. May be null.
* name   : the name of the person at this residence.
* laton  : a comma-separated string representing latitude and longitude of the residence.

## mep/subscriptions
| Method | Path                       | Produces  |
|--------|----------------------------|-----------|
|GET     | mep/subscriptions          | JSON, CSV |

MEP encodes the logbooks in which Sylvia Beach recorded subscriptions to the lending library.

The JSON API returns an array of subscription events with the following properties:
* date
* type
* persid
* persName
* duration
* frequency
* price
* deposit

The CSV API returns a header and a set of records containing the following fields:
* date
* type
* persid
* persName
* duration
* frequency
* price
* deposit

## mep/borrowed
| Method | Path                       | Produces  |
|--------|----------------------------|-----------|
|GET     | mep/borrowed               | JSON      |

MEP (version 1) encodes the bibliographic titles (books, magazine issues) card-holders borrowed.

The API returns an array of borrowedItems with the following properties:

* title : the title of the borrowed item
* borrower : the name of the borrower
* borrowerid: the internal id of the borrower