# 21 issues grouped by DataCite property

## alternateIdentifiers (count of issues: 2)
#12303: add Previous Dataset Persistent ID to the Alternate Identifier property (OpenAIRE)
#12304: default alternateIdentifierType to ":unav" when no Other Identifier Agency is entered (OpenAIRE)

## contributors (count of issues: 2)
#12298: add a guessed nameType to contributors (OpenAIRE)
#12299: default contributorType to "Other" when none is chosen (OpenAIRE)

## creators (count of issues: 3)
#12295: fix the casing of nameIdentifier's schemeURI and include it for all supported identifier types (OpenAIRE)
#12296: include a DAI author identifier in the creator nameIdentifier (DataCite)
#12297: when the chosen affiliation includes a ROR, add the ROR information and use the organization's name instead of the ROR URL (OpenAIRE)

## publicationYear (count of issues: 1)
#12293: use the DataCite export's logic to determine publicationYear (OpenAIRE)
#12361: determine the "Issued" dateType with the same logic as publicationYear (both exports)

## dates (count of issues: 5)
#12294: use dateType "Updated" for the latest published version only after more than one version is published (OpenAIRE)
#12301: include the user's partial Date of Collection (OpenAIRE)
#12302: add what the user enters in Time Period to the date property (OpenAIRE)
#12360: don't use dateType "Available" (DataCite)
#12361: determine the "Issued" dateType with the same logic as publicationYear (both exports)

## descriptions (count of issues: 1)
#12310: when Software Version is empty, include Software Name (OpenAIRE)

## geoLocations (count of issues: 1)
#12311: add Production Location and Geospatial Geographic Coverage to the GeoLocationPlace properties and fix the comma bug (both exports)

## relatedIdentifiers (count of issues: 5)
#12305: use "IsSupplementTo" when no relationType is chosen (OpenAIRE)
#12306: add cstr and URL to related identifiers when chosen from the Related Publication Identifier Type dropdown (DataCite)
#12307: include a related identifier when a DOI is entered in the Related Publication URL field without an identifier type (OpenAIRE)
#12308: add file DOI related identifiers (OpenAIRE)
#12309: use the user-entered PURL as the PURL related identifier (OpenAIRE)

## rightsList (count of issues: 1)
#12329: include "Custom terms specific to this dataset" and links to custom licenses (OpenAIRE)