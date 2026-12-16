[![Domain Scan by CYBERACE for Google Antigravity. Visit domainscan.tools](assets/banner.webp)](https://domainscan.tools)

<h2 align="center"><a href="https://enriqueite.github.io/domainscan-mcp/">Domain Scan MCP · Interactive guide &amp; demo ↗</a></h2>

<p align="center">
  <a href="https://domainscan.tools"><strong>domainscan.tools</strong></a> &nbsp; &nbsp;
  <a href="#install">Install</a> &nbsp; &nbsp;
  <a href="#sample-report">Sample&nbsp;report</a> &nbsp; &nbsp;
  <a href="https://domainscan.tools/mcp">Setup&nbsp;guide</a> &nbsp; &nbsp;
  <a href="mailto:support@domainscan.tools">Support</a>
</p>

Use **Domain Scan** in Google Antigravity to check your domain’s email, HTTPS and DNS settings. Get a score out of 100 and see which issues to fix first. No account or API key required.

## Install

Run this command with the [Antigravity CLI](https://antigravity.google/docs/plugins/).

```sh
agy plugin install https://github.com/EnriqueITE/domainscan-mcp-antigravity-plugin
```

Start a new conversation and type `/domain-scan`. Replace `example.com` with a public domain you own, manage or have explicit permission to check.

> Check example.com once. What should I fix first, and why?

<details>
<summary>Verify or install locally</summary>

Run `agy plugin list` to confirm that `domain-scan` is enabled. For a local installation, run the following commands in the directory containing `plugin.json`.

```sh
agy plugin validate --strict .
agy plugin install .
```

</details>

## Sample report

![Illustrative report for example.com. Score 84 out of 100. TLS certificate expires in 9 days, SPF record present, DNSSEC signed.](assets/report.webp)

In this fictional example, the domain scores 84/100. **The TLS certificate expires in nine days.** Check whether automatic renewal is scheduled. Renew it manually if needed, then verify that the site serves the new certificate.

For a follow-up, ask Antigravity to reuse the report.

> Use the same report. Which email checks passed, and which ones still need attention?

## What you can check

| Area | Checks |
| --- | --- |
| **Email authentication** | SPF, DKIM, DMARC and MTA-STS |
| **HTTPS** | Certificate expiry, redirects, HSTS and Content Security Policy |
| **DNS and reputation** | DNSSEC, CAA records and blocklist status |

If you know your DKIM selector, include it in the first request. The score reflects the checks performed and cannot guarantee that a site is secure.

## Data and permissions

The plugin exposes only `scan_domain` through the [remote MCP server](https://api.domainscan.tools/functions/v1/mcp-server). It runs no local scripts or hooks and cannot edit DNS records, enable monitoring or access private account data.

A scan sends the hostname and an optional DKIM selector to Domain Scan and counts toward your quota. The service stores results, logs requests to prevent abuse and may notify its administrators. Leave secrets and personal data out of requests.

**Keep report links private.** Anyone with a temporary report link can open it until it expires.

---

**[domainscan.tools](https://domainscan.tools)** &nbsp; · &nbsp; [support@domainscan.tools](mailto:support@domainscan.tools) &nbsp; · &nbsp; [Privacy](https://domainscan.tools/privacy) &nbsp; · &nbsp; [Terms](https://domainscan.tools/terms) &nbsp; · &nbsp; [MIT license](LICENSE)

The MIT license covers the plugin configuration and documentation. The hosted service has its own terms. Domain Scan and its logo belong to CYBERACE LTD. Map data by [Natural Earth](https://www.naturalearthdata.com/).
