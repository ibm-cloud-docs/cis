---

copyright:
  years: 2018, 2026
lastupdated: "2026-12-04"

keywords: whitelisted IP addresses, CIS Edges, allowlisted IP addresses

subcollection: cis

---

{{site.data.keyword.attribute-definition-list}}

# Allowlisted IP addresses for the {{site.data.keyword.cis_short_notm}} proxy
{: #cis-allowlisted-ip-addresses}

Find the IP addresses that the {{site.data.keyword.cis_full}} proxy uses for client-to-proxy and proxy-to-origin communication, and learn how to update your allowlists.
{: shortdesc}

The following API lists all IP addresses used by the CIS proxy. The CIS proxy uses only addresses from this list, for both client-to-proxy and proxy-to-origin communication.

[https://api.cis.cloud.ibm.com/v1/ips](https://api.cis.cloud.ibm.com/v1/ips)

Polling this API one time a week is sufficient to get the information you need to update your allowlists.

The IP addresses the CIS proxy uses for communication with the origins are not necessarily the same as the ones used for client-to-proxy communication, although all addresses are derived from the same list.
{: note}
