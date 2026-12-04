# 21 distinct issues grouped by DataCite property 
_#12361 is in two groups, publicationYear and dates_

## alternateIdentifiers
1) [#12303](https://github.com/IQSS/dataverse/issues/12303): add Previous Dataset Persistent ID to the Alternate Identifier property (OpenAIRE)
1) [#12304](https://github.com/IQSS/dataverse/issues/12304): default alternateIdentifierType to ":unav" when no Other Identifier Agency is entered (OpenAIRE)

## contributors
1) [#12298](https://github.com/IQSS/dataverse/issues/12298): add a guessed nameType to contributors (OpenAIRE)
1) [#12299](https://github.com/IQSS/dataverse/issues/12299): default contributorType to "Other" when none is chosen (OpenAIRE)

## creators
1) [#12295](https://github.com/IQSS/dataverse/issues/12295): fix the casing of nameIdentifier's schemeURI and include it for all supported identifier types (OpenAIRE)
1) [#12296](https://github.com/IQSS/dataverse/issues/12296): include a DAI author identifier in the creator nameIdentifier (DataCite)
1) [#12297](https://github.com/IQSS/dataverse/issues/12297): when the chosen affiliation includes a ROR, add the ROR information and use the organization's name instead of the ROR URL (OpenAIRE)

## publicationYear
1) [#12293](https://github.com/IQSS/dataverse/issues/12293): use the DataCite export's logic to determine publicationYear (OpenAIRE)
1) [#12361](https://github.com/IQSS/dataverse/issues/12361): determine the "Issued" dateType with the same logic as publicationYear (both exports)

## dates
1) [#12294](https://github.com/IQSS/dataverse/issues/12294): use dateType "Updated" for the latest published version only after more than one version is published (OpenAIRE)
1) [#12301](https://github.com/IQSS/dataverse/issues/12301): include the user's partial Date of Collection (OpenAIRE)
1) [#12302](https://github.com/IQSS/dataverse/issues/12302): add what the user enters in Time Period to the date property (OpenAIRE)
1) [#12360](https://github.com/IQSS/dataverse/issues/12360): don't use dateType "Available" (DataCite)
1) [#12361](https://github.com/IQSS/dataverse/issues/12361): determine the "Issued" dateType with the same logic as publicationYear (both exports)

## descriptions
1) [#12310](https://github.com/IQSS/dataverse/issues/12310): when Software Version is empty, include Software Name (OpenAIRE)

## geoLocations
1) [#12311](https://github.com/IQSS/dataverse/issues/12311): add Production Location and Geospatial Geographic Coverage to the GeoLocationPlace properties and fix the comma bug (both exports)

## relatedIdentifiers
1) [#12305](https://github.com/IQSS/dataverse/issues/12305): use "IsSupplementTo" when no relationType is chosen (OpenAIRE)
1) [#12306](https://github.com/IQSS/dataverse/issues/12306): add cstr and URL to related identifiers when chosen from the Related Publication Identifier Type dropdown (DataCite)
1) [#12307](https://github.com/IQSS/dataverse/issues/12307): include a related identifier when a DOI is entered in the Related Publication URL field without an identifier type (OpenAIRE)
1) [#12308](https://github.com/IQSS/dataverse/issues/12308): add file DOI related identifiers (OpenAIRE)
1) [#12309](https://github.com/IQSS/dataverse/issues/12309): use the user-entered PURL as the PURL related identifier (OpenAIRE)

## rightsList
1) [#12329](https://github.com/IQSS/dataverse/issues/12329): include "Custom terms specific to this dataset" and links to custom licenses (OpenAIRE)