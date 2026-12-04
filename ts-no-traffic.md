---

copyright:
  years: 2021, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: cis

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# Why am I not seeing any network traffic?
{: #troubleshooting-cis-network-traffic}
{: troubleshoot}
{: help}
{: support}

Resolve network traffic issues in {{site.data.keyword.cis_full}} by checking CNAME redirects and DNS propagation delays.
{: shortdesc}

You don't see any network traffic.
{: tsSymptoms}

There might be a redirect that is routing the traffic to the root domain.
{: tsCauses}

If you’re not seeing traffic, and you’re using a CNAME, make sure that there are no redirects in place that are routing the traffic to the root domain.
{: tsResolve}


Remember that some DNS propagations can take up to 48 hours to complete.
