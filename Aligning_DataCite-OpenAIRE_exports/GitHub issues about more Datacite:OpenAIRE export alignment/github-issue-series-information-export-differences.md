Title: Datacite and OpenAIRE/oai_datacite exports should include in the same way what the user enters in the Series field

---

**Overview of the Feature Request**

The "Datacite" export and the OpenAIRE/oai_datacite exports include what users enter in the Series fields differently. Dataverse adds Series values to both exports' `description` section using `descriptionType="SeriesInformation`, but they include different subfield values. And the OpenAIRE/oai_datacite export lists one of the values twice.

Here's how Dataverse includes in both exports the values that a user enters in the Series Name and Series Information child fields:

| Child field used | Datacite export | OpenAIRE/oai_datacite export |
|---|---|---|
| Name and Information | `Series Name` (Name only) | `Series Information` (Information only) |
| Name only | `Series Name` | Not included |
| Information only | Not included | `Series Information (with no Series Name entered)`, listed twice |

**What kind of user is the feature intended for?**
Users and systems that consume the exports, such as harvesters.

**What inspired the request?**
A comparison of the "Datacite" and OpenAIRE/oai_datacite exports created for datasets published in Demo Dataverse, running v6.13, as part of aligning the two exports.

**What existing behavior do you want changed?**
- The two exports should include the Series values in the same way, and the OpenAIRE/oai_datacite export should include only once what the user enters in each Series field. A review of the DataCite and OpenAIRE guidelines and what users enter in the Series fields can help determine what information both exports should contain.
- The OpenAIRE/oai_datacite export should list only once what the user enters in each Series field.

**Any open or closed issues related to this feature request?**
https://github.com/IQSS/dataverse/issues/12281 about aligning the OpenAIRE/oai_datacite and Datacite exports