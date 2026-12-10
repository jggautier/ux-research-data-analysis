# XML validation report (unpublished datasets)

Created: 2026-12-10 09:33:42

## Summary

| Export | XSD | Valid | Errors |
|---|---|---|---|
| oai_datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 2 |
| Datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | True | 0 |
| oai_datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 2 |
| Datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | True | 0 |

## Validation errors

### oai_datacite - CC0

File: `oai_datacite_export-CC0-TDYYYL-unpublished.xml`

2 error(s)

1. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']
2. Path: `/resource/relatedIdentifiers/relatedIdentifier[4]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']

### oai_datacite - custom_terms

File: `oai_datacite_export-custom_terms-WKHHOJ-unpublished.xml`

2 error(s)

1. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']
2. Path: `/resource/relatedIdentifiers/relatedIdentifier[4]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
