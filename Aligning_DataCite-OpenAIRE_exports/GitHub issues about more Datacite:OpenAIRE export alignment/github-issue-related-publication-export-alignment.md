Title: Align how Related Publication entries are exported in Datacite and OpenAIRE/oai_datacite exports: schemeURI, CSTR, DASH-NRS, identifier formats

---

**Overview of the Feature Request**

The "Datacite" export and the OpenAIRE/oai_datacite export include related publication information (`<relatedIdentifiers>`) differently. Comparing the two exports of the same published datasets created by Dataverse v6.13 shows these differences, which affect the information that systems harvesting or reading the exports receive. We should make these changes so that both exports include as much of the same information as possible while following DataCite and OpenAIRE guidelines.

1. **Don't use `schemeURI` when adding Related Publication entries.**
The OpenAIRE/oai_datacite and Datacite exports include `SchemeURI` or `schemeURI` for some entries. The DataCite guidelines for both versions of the exports, v4.1 and v4.7, say to use `schemeURI` "only with this relation pair: (HasMetadata/ IsMetadataFor)". Dataverse never uses that relation pair, so `schemeURI` should not be used in either export when adding users' Related Publication entries.

2. **CSTR entries added to OpenAIRE/oai_datacite export should use `relatedIdentifierType="Other"`.** 
The OpenAIRE/oai_datacite export adds CSTR entries with `relatedIdentifierType="cstr"`. The DataCite version that the OpenAIRE/oai_datacite export uses, v4.1, doesn't have a CSTR `relatedIdentifierType`. In the OpenAIRE/oai_datacite export, CSTR entries should use `relatedIdentifierType="Other"` instead.

3. **DASH-NRS entries should appear in both exports.** 
The OpenAIRE/oai_datacite export includes entries entered as DASH-NRS with `relatedIdentifierType="DASH-NRS"`, and the "Datacite" export doesn't include them. Both exports should include them. I'm not sure which `relatedIdentifierType` to use. The DataCite v4.1 and v4.7 guidelines don't have DASH-NRS in their allowed list of relatedIdentifierTypes, so maybe Dataverse should use "Other"? Or maybe it should use "URN" because DASH-NRS identifiers contain "urn", as in http://nrs.harvard.edu/urn-3:HUL.InstRepos:34868843. Can a DASH-NRS be considered a URN?

4. **Optional change: Identifier value formats**
The exports also write some identifier values differently. I think this is an optional change but not a priority, since DataCite staff told me a couple of years ago that DataCite's systems don't care if exports include a ORCID URL (`https://orcid.org/0000-0002-7285-027X`) or a plain ORCID string (`0000-0002-7285-027X`) in a creator's `nameIdentifier`, which I think suggests that the DataCite folks have designed their systems to tolerate format variations like these.

   _Example relatedIdentifier entries and how Dataverse includes them in its Datacite and OpenAIRE exports_

   | Type                | Identifier | "Datacite" export                                  | OpenAIRE/oai_datacite export                 |
   |---------------------|------------|----------------------------------------------------|----------------------------------------------|
   | Related publication | DOI        | `10.70122/FK2/AAAAAA`                              | `doi:10.70122/FK2/AAAAAA`                    |
   | Related publication | Handle     | `https://hdl.handle.net/1902.1/33333`              | `1902.1/33333`                               |
   | Related publication | URN        | `https://nbn-resolving.org/urn:nbn:de:hbz:5-33333` | `urn:nbn:de:hbz:5-33333`                     |
   | File                | DOI        | `10.70122/FK2/LZTURQ/6GUHMB`                       | `https://doi.org/10.70122/FK2/LZTURQ/6GUHMB` |

**What kind of user is the feature intended for?**
Users and systems that consume the exports, such as harvesters.

**What inspired the request?**
A comparison of the "Datacite" and OpenAIRE/oai_datacite exports created by Dataverse v6.13, as part of aligning the two exports.

**Any open or closed issues related to this feature request?**
https://github.com/IQSS/dataverse/issues/12281 (aligning the OpenAIRE/oai_datacite and Datacite exports)
