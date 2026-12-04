---

copyright:
  years: 2019, 2026
lastupdated: "2026-12-04"

keywords: Custom error page, Cloud Internet Services, Custom page

subcollection: cis

---

{{site.data.keyword.attribute-definition-list}}

# Custom error pages in {{site.data.keyword.cis_short_notm}}
{: #custom-page}

Learn how to create a consistent, branded experience for visitors encountering security challenges or errors with custom error pages in {{site.data.keyword.cloud_notm}}. With custom error pages in {{site.data.keyword.cis_full}} ({{site.data.keyword.cis_short_notm}}), you can present a consistent, branded experience when visitors encounter a security challenge, a blocked request, or a supported error while accessing your website.
{: shortdesc}

By default, error pages mention Cloudflare. Each page type is associated with a particular event or security control. When that event occurs, {{site.data.keyword.cis_short_notm}} displays the custom page that you configured for the corresponding page type instead of the default page.

500, 501, 503, and 505 responses do not trigger custom error pages to avoid breaking specific API endpoints and other web applications. Reserve custom error pages for cases where the origin server can't return a response for the request (520-526 errors).
{: note}

## Custom error page types
{: #custom-error-page-types}

The following table describes the custom error page types that you can configure.

| Custom error page | Description |
| ----------------- | ----------- |
| **IP country block** | Displays a page when a visitor's request is denied because the visitor's IP address or country matches an IP or country blocking configuration. |
| **WAF block** | Displays a page when a Web Application Firewall (WAF) rule blocks a request. The page informs the visitor that the site's security policy denied the request. |
| **500 class errors** | Displays a custom page when a 500-class HTTP server error occurs. These responses indicate that the server encountered an error while processing the request. |
| **1000 class errors** | Displays a custom page when a 1000-class error occurs. These errors generally indicate that the request couldn't be processed because of a platform or configuration-related condition. |
| **Basic security challenge** | Displays a security verification page when the basic security protection that is configured for the website challenges a visitor. The visitor might need to complete the verification before proceeding. |
| **Country challenge** | Displays a challenge page when a country-based challenge configuration applies to a visitor's request. The visitor must complete the security verification before proceeding. |
| **Managed Challenge** | Displays the custom challenge page whenever a supported security rule or feature triggers the **Managed Challenge** action. This page is shared across supported features, including WAF custom rules, WAF managed rules, and rate limiting rules. The same configured page is displayed regardless of which of these features triggered the challenge. |
| **429 errors** | Displays a custom page when a request exceeds a configured rate limit and is rejected with an HTTP 429 (Too Many Requests) response. The page informs the visitor that the request rate exceeded the permitted limit. |
| **Defense mode challenge** | Displays a security challenge page when Defense mode is enabled and the challenge applies to a visitor's request. The visitor must complete the presented verification before proceeding. |
{: caption="Custom error page types" caption-side="bottom"}

## How custom error pages are selected
{: #custom-page-selection}

{{site.data.keyword.cis_short_notm}} selects the custom page based on the security event or error response that is generated for the request. The action or protection mechanism that handles the request determines the page type.

The following examples show which page is used for each event:

*  A request that is denied by an IP address or country blocking configuration uses the **IP country block** page.
*  A request that is blocked by a WAF rule uses the **WAF block** page.
*  A request that is challenged by a security rule that uses the Managed Challenge action uses the **Managed Challenge** page.
*  A request that is challenged by basic security protection uses the **Basic security challenge** page.
*  A request that is subject to a country-based challenge uses the **Country challenge** page.
*  A request that is rejected after it exceeds a rate limit uses the **429 errors** page.
*  A supported 500-class or 1000-class error uses the corresponding error page.
*  A request that is challenged while Defense mode is enabled uses the **Defense mode challenge** page.

## Challenge pages, block pages, and error pages
{: #custom-page-challenge-block-error}

Custom error pages serve different purposes depending on the outcome of the request:

Challenge pages
:   Displayed when a security control requires the visitor to complete a verification step before proceeding.

Block pages
:   Displayed when a security rule or blocking configuration denies the request.

Error pages
:   Displayed when the request results in a supported HTTP or platform error.

A challenge page doesn't mean that the request is permanently blocked. The visitor can proceed after successfully completing the required verification. A block page or error page communicates that the request was denied or couldn't be processed.

## Configuration considerations
{: #custom-page-config-considerations}

*  Configure the page that corresponds to the security event or error that you want to customize.
*  A custom page doesn't enable the associated security feature or change the action of a security rule. Configure the relevant security control separately.
*  For Managed Challenge, supported security features that trigger the Managed Challenge action use the same configured custom page. These features include WAF custom rules, WAF managed rules, and rate limiting rules.
*  Ensure that the URL that is configured for a custom page is accessible to visitors.
*  Test each relevant security scenario to confirm that the expected custom page is displayed.
*  The page that is displayed depends on the event and response that the applicable security control generates.

## Custom error template
{: #custom-error-template}

The following example is a basic custom error template. When you are creating your custom error templates, the maximum page size is 1.5 MB, and the page can't be blank. Additionally, all external resources are inlined with Base64 encoding, making them approximately 50% larger when published.

```html
<html>
<head></head>
<body>
::[REPLACE WITH TOKEN NAME]::
</body>
</html>
```
{: codeblock}

## Available custom error tokens
{: #available-custom-error-tokens}

Some types of custom error pages must include one of these tokens anywhere within the HTML of the custom error page. Only one page-specific token can be present per error page, so if you want to customize every error, you must create one custom error page for each error that contains the respective token.

|Page Type |Token |
|------|------|
|All pages | ::CLIENT_IP::|
|All pages | ::RAY_ID::|
|Basic Security (CAPTCHA Challenge) | ::CAPTCHA_BOX::|
|WAF (CAPTCHA Challenge) | ::CAPTCHA_BOX::|
|Country Challenge (CAPTCHA Challenge) | ::CAPTCHA_BOX::|
|Defense Mode (Interstitial Page) | ::IM_UNDER_ATTACK_BOX::|
|5XX Errors |::CLOUDFLARE_ERROR_500S_BOX::|
|1XXX Errors |::CLOUDFLARE_ERROR_1000S_BOX::|
|Serve Stale Content | ::ALWAYS_ONLINE_NO_COPY_BOX::|
{: caption="Page types and their tokens" caption-side="bottom"}

## Styling error codes
{: #styling-error-pages}

Each tag has a unique class that you can use to style individual error codes. It is possible to use CSS to stylize the tags in the div/span/section since they all have class IDs.

Each page (challenge, 5xx errors) has a different ID, so use the preview option to get the proper ID.
{: tip}

## Publishing error pages
{: #publishing-error-pages}

After you're done customizing your error pages, it's time to publish them to the edge. Publication is done through the [Custom Page CLI](/docs/cis?topic=cis-cis-cli#custom-pages).

When you publish, the custom error page is requested one time, then cached on the cloud's edge.

## Updating error pages
{: #updating-error-pages}

You can update an error page by republishing it.

If {{site.data.keyword.cis_short_notm}} can't load your site, or you blocked the US in the {{site.data.keyword.cis_short_notm}} firewall, publishing and previewing the error page does not work.
{: note}

## Troubleshooting error pages
{: #troubleshooting-error-pages}

*  If you encounter errors while attempting to preview or publish your custom error page, run it through a HTML validator and ensure that it is error free.
*  Make sure that the minimum page size is greater than 0. You must add content to your page.
*  Make sure that you are serving the custom error page with a 200 status code.
*  If the site cannot be loaded, or you have blocked the US in the IP firewall, publishing and previewing the error page does not work.

## Related information
{: #custom-page-related-info}

For details about configuring the security controls that trigger these events, see the relevant {{site.data.keyword.cis_short_notm}} documentation.
