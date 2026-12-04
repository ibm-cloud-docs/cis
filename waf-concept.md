---

copyright:
  years: 2018, 2026
lastupdated: "2026-12-04"

keywords: Web Application Firewall Concepts, web application firewall

subcollection: cis

---

{{site.data.keyword.attribute-definition-list}}

# Web Application Firewall protection in {{site.data.keyword.cis_short_notm}}
{: #waf-q-and-a}

Learn how {{site.data.keyword.cloud_notm}} web application firewall (WAF) protects your web applications by filtering and monitoring HTTP traffic, shielding against threats. As a Layer-7 defense in the [OSI model](https://en.wikipedia.org/wiki/OSI_model){: external}, it targets threats at the application layer, such as cross-site forgery, cross-site scripting (XSS), file inclusion, and SQL injection.
{: shortdesc}

Unlike a traditional proxy that handles outgoing client traffic, a WAF functions as a reverse proxy, inspecting incoming traffic before it reaches the server. This setup blocks malicious requests and shields the application from direct exposure to the internet.

WAFs operate through configurable rule sets or policies that are designed to filter out malicious traffic and protect application vulnerabilities. One major benefit of a WAF is the ability to quickly modify these policies, enabling rapid responses to emerging threats, such as applying rate limiting during a [DDoS attack](https://en.wikipedia.org/wiki/Denial-of-service_attack){: external}.

CIS WAF provides a way to configure and manage security rules. After you redirect your DNS to CIS, you can begin applying custom rules. You also get detailed reporting that provides insights into blocked threats and the specific rules or rule groups involved.
