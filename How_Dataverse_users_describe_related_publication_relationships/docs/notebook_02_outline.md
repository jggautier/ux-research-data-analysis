# Plan for 02_review_relation_types notebook

The notebook should help answer the following research questions:

- When depositors and curators could choose a relation type and didn't, why didn't they?
- When depositors did choose a relation type, why did they choose the one they did? What did they intend to say and to whom?

## When depositors and curators could choose a relation type and didn't, why didn't they?
We need to exclude cases where depositors and curators didn't choose a relation type because they couldn't, because the Relation Type field wasn't on the dataset deposit form when the dataset was created. For related publication entries in datasets published in almost all Dataverse repositories, we can't determine this, because we don't know when the managers of each repository added the Relation Type field. We included the new Relation Type child field with the Dataverse v6.4 update, but we don't know when each Dataverse installation updated their Dataverse software to that version. And in at least one case, Recherche Data Gouv, repository managers added the new field without updating the Dataverse software version they use to 6.4. So even if we knew when each installation upgraded to v6.4, we can't tell if they added the Relation Type field before that upgrade.

To learn more about why depositors and curators didn't choose a relation type when they could have, we'll need to consider Related Publication entries only from Harvard Dataverse, since we know that its managers added the Relation Type field when it upgraded to Dataverse v6.4 around October 15, 2024 (https://github.com/IQSS/dataverse.harvard.edu/issues/307).

## When depositors did choose a relation type, why did they choose the one they did? What did they intend to say and to whom?