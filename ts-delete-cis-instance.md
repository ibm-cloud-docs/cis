---

copyright:
  years: 2023, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: cis

---

{{site.data.keyword.attribute-definition-list}}

# Why can't I delete my {{site.data.keyword.cis_short_notm}} instance?
{: #delete-instance}

Learn how to resolve issues when deleting a {{site.data.keyword.cis_short_notm}} instance in {{site.data.keyword.cloud_notm}}, including removing attached domains and global load balancers.
{: shortdesc}

You attempted to delete your {{site.data.keyword.cis_short_notm}} instance, but it failed.
{: tsSymptoms}

Instances that have domains attached can't be deleted.
{: tsCauses}

If any global load balancers are attached, they can also cause the delete operation to fail.

Before deleting an instance, all of the domains in the instance must be removed.
{: Resolve}

Additionally, make sure that all global load balancers have been removed.
