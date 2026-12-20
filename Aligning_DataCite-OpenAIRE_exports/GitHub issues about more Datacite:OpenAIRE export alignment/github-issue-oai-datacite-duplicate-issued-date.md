Title: OpenAIRE/oai_datacite export: "Issued" date is listed twice in <dates>

---

**What steps does it take to reproduce the issue?**

* When does this issue occur?
  When exporting a published dataset in the OpenAIRE/oai_datacite format. The "Datacite" export of the same dataset does not have the problem.

* Which page(s) does it occurs on?
  Not a page: it occurs in the exported metadata (the OpenAIRE/oai_datacite export).

* What happens?
  The `<dates>` section of the export contains two "Issued" dates:

  ```xml
  <dates>
      <date dateType="Issued">2026-12-19</date>
      <date dateType="Created">2001-01-01</date>
      <date dateType="Submitted">2003-01-01</date>
      <date dateType="Issued">2026-12-19</date>
      ...
  </dates>
  ```

  I saw this in the exports of two different published datasets published in Demo Dataverse, running v6.13. In the "Datacite" export of the same two datasets, the "Issued" date appears once.

* To whom does it occur (all users, curators, superusers)?
  _Not provided_ (the exports were created from published datasets; I did not test with different roles)

* What did you expect to happen?
  The OpenAIRE/oai_datacite export should list the "Issued" date once, as the "Datacite" export does.


**Which version of Dataverse are you using?**
v6.13


**Any related open or closed issues to this bug report?**
- https://github.com/IQSS/dataverse/issues/12281 about aligning the OpenAIRE/oai_datacite and Datacite exports
- https://github.com/IQSS/dataverse/issues/12361 about how Dataverse determines the date to include in the exports' "Issued" dates