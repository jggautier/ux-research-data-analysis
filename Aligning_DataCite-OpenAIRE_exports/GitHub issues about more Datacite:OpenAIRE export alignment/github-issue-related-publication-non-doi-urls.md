Title: Include Related Publications with non-DOI URLs the same way in both exports

---

**Overview of the Feature Request**

When a user on the dataset deposit form enters a Related Publication with a URL that isn't a DOI, the "Datacite" export and the OpenAIRE/oai_datacite exports should include them in the same ways. 



Both exports should include the same entries, without `schemeURI`. For example, entry 4 in both exports:

```xml
<relatedIdentifier relationType="IsSupplementTo" relatedIdentifierType="URL">https://notadoi4.org</relatedIdentifier>
```

**What kind of user is the feature intended for?**
Users and systems that consume the exports, such as harvesters.

**What inspired the request?**
A comparison of the "Datacite" and OpenAIRE/oai_datacite exports created by Dataverse v6.13, as part of aligning the two exports.

**What existing behavior do you want changed?**
In Dataverse 6.13, whether an entry appears in an export depends on how the user fills in the Identifier Type, Identifier and URL child fields.

Test entries entered in Dataverse v6.13 and what each export includes:

{Add non-DOI URL entry comparison.png}

Dataverse shouldn't use `schemeURI` attribute when adding users' related publciation entries to either export. See {related GitHub issue URL}.

**Any brand new behavior do you want to add to Dataverse?**
- The DataCite and OpenAIRE/oai_datacite exports should include users' Related Publication entries when they don't choose an Identifier Type and when they enter non-DOI URLs into the Identifier field, URL field, or both fields.

**Any open or closed issues related to this feature request?**
- https://github.com/IQSS/dataverse/issues/12281 (aligning the OpenAIRE/oai_datacite and Datacite exports)
- {related GitHub issue URL about schemeURI and other changes}