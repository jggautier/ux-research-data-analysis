# XML validation report (unpublished datasets)

Created: 2026-12-19 14:15:57

## Summary

| Export | XSD | Valid | Errors |
|---|---|---|---|
| oai_datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 7 |
| Datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | True | 0 |
| oai_datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 7 |
| Datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | True | 0 |

## Validation errors

### oai_datacite - CC0

File: `oai_datacite_export-CC0-LZTURQ-unpublished.xml`

7 error(s)

1. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']
2. Path: `/resource/relatedIdentifiers/relatedIdentifier[8]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
3. Path: `/resource/relatedIdentifiers/relatedIdentifier[9]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
4. Path: `/resource/relatedIdentifiers/relatedIdentifier[10]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
5. Path: `/resource/relatedIdentifiers/relatedIdentifier[11]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
6. Path: `/resource/relatedIdentifiers/relatedIdentifier[23]`
   - Reason: 'SchemeURI' attribute not allowed for element
7. Path: `/resource/relatedIdentifiers/relatedIdentifier[50]`
   - Reason: 'SchemeURI' attribute not allowed for element

### oai_datacite - custom_terms

File: `oai_datacite_export-custom_terms-JZOWMG-unpublished.xml`

7 error(s)

1. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']
2. Path: `/resource/relatedIdentifiers/relatedIdentifier[8]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
3. Path: `/resource/relatedIdentifiers/relatedIdentifier[9]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
4. Path: `/resource/relatedIdentifiers/relatedIdentifier[10]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
5. Path: `/resource/relatedIdentifiers/relatedIdentifier[11]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
6. Path: `/resource/relatedIdentifiers/relatedIdentifier[23]`
   - Reason: 'SchemeURI' attribute not allowed for element
7. Path: `/resource/relatedIdentifiers/relatedIdentifier[50]`
   - Reason: 'SchemeURI' attribute not allowed for element
