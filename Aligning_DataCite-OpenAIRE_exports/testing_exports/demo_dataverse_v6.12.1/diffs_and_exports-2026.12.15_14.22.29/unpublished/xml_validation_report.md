# XML validation report (unpublished datasets)

Created: 2026-12-15 14:22:37

## Summary

| Export | XSD | Valid | Errors |
|---|---|---|---|
| oai_datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 8 |
| Datacite - CC0 | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | True | 0 |
| oai_datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.1/metadata.xsd | False | 8 |
| Datacite - custom_terms | /Users/juliangautier/datacite/schema/source/meta/kernel-4.7/metadata.xsd | True | 0 |

## Validation errors

### oai_datacite - CC0

File: `oai_datacite_export-CC0-O7YMVQ-unpublished.xml`

8 error(s)

1. Path: `/resource/creators/creator[2]/nameIdentifier`
   - Reason: 'SchemeURI' attribute not allowed for element
2. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']
3. Path: `/resource/contributors/contributor[21]`
   - Reason: missing required attribute 'contributorType'
4. Path: `/resource/alternateIdentifiers/alternateIdentifier[5]`
   - Reason: missing required attribute 'alternateIdentifierType'
5. Path: `/resource/relatedIdentifiers/relatedIdentifier[7]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
6. Path: `/resource/relatedIdentifiers/relatedIdentifier[8]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
7. Path: `/resource/relatedIdentifiers/relatedIdentifier[9]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
8. Path: `/resource/relatedIdentifiers/relatedIdentifier[10]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']

### oai_datacite - custom_terms

File: `oai_datacite_export-custom_terms-WRBIC5-unpublished.xml`

8 error(s)

1. Path: `/resource/creators/creator[2]/nameIdentifier`
   - Reason: 'SchemeURI' attribute not allowed for element
2. Path: `/resource/contributors/contributor[18]`
   - Reason: attribute contributorType='Translator': value must be one of ['ContactPerson', 'DataCollector', 'DataCurator', 'DataManager', 'Distributor', 'Editor', 'HostingInstitution', 'Other', 'Producer', 'ProjectLeader', 'ProjectManager', 'ProjectMember', 'RegistrationAgency', 'RegistrationAuthority', 'RelatedPerson', 'ResearchGroup', 'RightsHolder', 'Researcher', 'Sponsor', 'Supervisor', 'WorkPackageLeader']
3. Path: `/resource/contributors/contributor[21]`
   - Reason: missing required attribute 'contributorType'
4. Path: `/resource/alternateIdentifiers/alternateIdentifier[5]`
   - Reason: missing required attribute 'alternateIdentifierType'
5. Path: `/resource/relatedIdentifiers/relatedIdentifier[7]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
6. Path: `/resource/relatedIdentifiers/relatedIdentifier[8]`
   - Reason: attribute relatedIdentifierType='cstr': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
7. Path: `/resource/relatedIdentifiers/relatedIdentifier[9]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
8. Path: `/resource/relatedIdentifiers/relatedIdentifier[10]`
   - Reason: attribute relatedIdentifierType='DASH-NRS': value must be one of ['ARK', 'arXiv', 'bibcode', 'DOI', 'EAN13', 'EISSN', 'Handle', 'IGSN', 'ISBN', 'ISSN', 'ISTC', 'LISSN', 'LSID', 'PMID', 'PURL', 'UPC', 'URL', 'URN']
