# XML validation report (published datasets)

Created: 2026-12-14 14:41:12

## Summary

| Export | XSD | Valid | Errors |
|---|---|---|---|
| oai_datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 1 |
| Datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | False | 1 |
| oai_datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 1 |
| Datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | False | 1 |

## Validation errors

### oai_datacite - CC0

File: `oai_datacite_export-CC0-YC9DDQ-published.xml`

1 error(s)

1. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']

### Datacite - CC0

File: `Datacite_export-CC0-YC9DDQ-published.xml`

1 error(s)

1. Path: `/resource/relatedIdentifiers/relatedIdentifier[4]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'CSTR', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'RAiD', 'RRID', 'SWHID', 'UPC', 'URL', 'URN', 'w3id']

### oai_datacite - custom_terms

File: `oai_datacite_export-custom_terms-QZIE9U-published.xml`

1 error(s)

1. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']

### Datacite - custom_terms

File: `Datacite_export-custom_terms-QZIE9U-published.xml`

1 error(s)

1. Path: `/resource/relatedIdentifiers/relatedIdentifier[4]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'CSTR', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'RAiD', 'RRID', 'SWHID', 'UPC', 'URL', 'URN', 'w3id']
