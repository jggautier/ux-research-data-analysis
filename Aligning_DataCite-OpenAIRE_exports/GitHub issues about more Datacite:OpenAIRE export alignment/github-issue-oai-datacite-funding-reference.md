Title: OpenAIRE/oai_datacite export: When user chooses funder suggested by Funder Nmae field, include funder name and ROR identifier in fundingReference

---

**Overview of the Feature Request**

The "Datacite" export and the OpenAIRE/oai_datacite export include funding information differently. When a user uses the Funding Information Agency field that's been redesigned with the external controlled vocabulary so that Dataverse records the ROR of the funder that the user chose, the "Datacite" export includes the funder's name in `<funderName>` and the ROR in `<funderIdentifier>`. The OpenAIRE/oai_datacite export puts the ROR URL in `<funderName>` and does not include `<funderIdentifier>`.

"Datacite" export:

```xml
<fundingReference>
    <funderName>UCLA Medical Center</funderName>
    <funderIdentifier funderIdentifierType="ROR" schemeURI="https://ror.org">https://ror.org/04vq5kb54</funderIdentifier>
</fundingReference>
```

OpenAIRE/oai_datacite export (current):

```xml
<fundingReference>
    <funderName>https://ror.org/04vq5kb54</funderName>
</fundingReference>
```

The OpenAIRE/oai_datacite export should include the funder's name and its identifier, such as:

```xml
<fundingReference>
    <funderName>UCLA Medical Center</funderName>
    <funderIdentifier funderIdentifierType="ROR">https://ror.org/04vq5kb54</funderIdentifier>
</fundingReference>
```

The `schemeURI` attribute should not be included in the OpenAIRE/oai_datacite export, because the DataCite version that this export uses, 4.1, does not include `schemeURI`.

**What kind of user is the feature intended for?**
Users and systems that consume the OpenAIRE/oai_datacite export, such as harvesters.

**What inspired the request?**
A comparison of the "Datacite" and OpenAIRE/oai_datacite exports created by Dataverse v6.13, as part of aligning the two exports.

**What existing behavior do you want changed?**
When a user chooses a funder suggested by the Funding Information Agency field, which has been redesigned with the external controlled vocabulary functionality, and Dataverse records the ROR of the funder that the user chose, in the OpenAIRE/oai_datacite export Dataverse should:

- put the funder's name in `<funderName>` like it does for the Datacite export
- include the ROR in `<funderIdentifier funderIdentifierType="ROR">` like it does for the Datacite export
- not use `schemeURI` because the DataCite version that the OpenAIRE/oai_datacite export uses, 4.1, does not include `schemeURI`

**Any open or closed issues related to this feature request?**
- https://github.com/IQSS/dataverse/issues/12281 (aligning the OpenAIRE/oai_datacite and Datacite exports). In that GitHub issue I wrote that "the OpenAIRE/oai_datacite export shouldn't include funderIdentifier and funderIdentifierType properties with ROR information since the 4.1 version of DataCite doesn't include those properties", but I was wrong. Page 33 and 34 at https://schema.datacite.org/meta/kernel-4.1/doc/DataCite-MetadataKernel_v4.1.pdf shows that the 4.1 version of DataCite does include funderIdentifier and funderIdentifierType. The OpenAIRE guidelines at https://guidelines.openaire.eu/en/latest/data/index.html don't include fundingReference at all, because its based on a version of DataCite that didn't include fundingReference and expected repositories to include funding information in the contributor section. But the folks who worked on Dataverse's OpenAIRE export decided to follow guidelines from DataCite's 4.1 version, including a fundingReferences section, expecting that folks working on the OpenAIRE guidelines would update them to align with later versions of the DataCite guidelines.

---

Notes (delete before filing)

Gaps:
- The kind of user is inferred (people and systems that consume the export); please check it.
- The behavior for funders without a ROR identifier is not covered, since you didn't mention it.
- Brand new behavior is not provided.
- The pull request section is left out, as you said you can't make a pull request.
- I cleaned up the spacing in your example XML (removed the stray space before `>` in the desired `funderIdentifier` tag).
