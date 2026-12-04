---

copyright:
  years: 2021, 2026
lastupdated: "2026-12-04"

keywords:

subcollection: cis

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}

# What do I do if I’m under a DDoS attack?
{: #troubleshooting-cis-ddos-attack}
{: troubleshoot}
{: help}
{: support}

Learn how to protect your site from DDoS attacks by enabling defense mode, configuring DNS records, and avoiding rate limiting on {{site.data.keyword.cloud_notm}}.
{: shortdesc}

Your site is under DDoS attack.
{: tsCauses}

To help resolve a DDoS attack, take the following steps:
{: tsResolve}

1. Turn on "Defense Mode" from your dashboard.
2. Set your DNS records for maximum security.
3. Do not rate-limit or throttle requests from {{site.data.keyword.cis_short_notm}}.

During "Defense Mode", each new visitor is met with a "Captcha" security challenge, which they must pass before being given a cookie for unchallenged access. That way, botnet traffic is blocked until the "Defense Mode" is turned off. Visitors that do not meet the security challenge are added to the (bad) IP Reputation database.
