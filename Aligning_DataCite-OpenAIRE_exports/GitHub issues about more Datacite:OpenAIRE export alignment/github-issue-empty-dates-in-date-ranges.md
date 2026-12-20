OpenAIRE/oai_datacite export: format single-date ranges like the DataCite export

**Overview of the Feature Request**

When a user enters only a start date or only an end date in a date range field, the OpenAIRE/oai_datacite export that Dataverse creates should should leave the missing side empty, the same way that the "Datacite" export does, instead of include the missing side as the text `null`.

Here are examples from the exports of a dataset published on Demo Dataverse running v6.13, where the user entered either a start date or end date in the Collection Date field:

| Date entered | Datacite export | OpenAIRE/oai_datacite export |
|---|---|---|
| Start year only | `2004/` | `2004/null` |
| Start year-month only | `2005-05/` | `2005-05/null` |
| Start full date only | `2006-05-03/` | `2006-05-03/null` |
| End year only | `/2007` | `null/2007` |
| End year-month only | `/2008-05` | `null/2008-05` |
| End full date only | `/2009-05-03` | `null/2009-05-03` |

**What kind of user is the feature intended for?**
Users and systems that consume the OpenAIRE/oai_datacite export, such as harvesters.

**What inspired the request?**
Efforts to align the two exports, following work described in https://github.com/IQSS/dataverse/issues/12281

**What existing behavior do you want changed?**
When only one date is entered, the OpenAIRE/oai_datacite export should not include the literal text `null` for the missing side. It should include the single date in the same way as the "Datacite" export, such as `2004/` and `/2007`.

**Any open or closed issues related to this feature request?**
- https://github.com/IQSS/dataverse/issues/12281 about aligning the OpenAIRE/oai_datacite and Datacite exports
- https://github.com/IQSS/dataverse/pull/12346