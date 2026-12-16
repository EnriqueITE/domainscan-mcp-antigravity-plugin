# Domain Scan

Check a domain you manage from Antigravity. [Domain Scan by CYBERACE](https://domainscan.tools) returns a score out of 100 and findings for individual checks. Ask which issues matter most and how to fix them.

| Area | What you can review |
| --- | --- |
| Email | SPF, DKIM, DMARC and MTA-STS |
| HTTPS | Certificate expiry, redirects, HSTS and Content Security Policy |
| DNS | DNSSEC, CAA and blocklist status |

## Install

Run this command in a terminal with the [Antigravity CLI](https://antigravity.google/docs/plugins/) installed.

```sh
agy plugin install https://github.com/EnriqueITE/domainscan-mcp-antigravity-plugin
agy plugin list
```

For a local installation, run `agy plugin validate --strict .` and `agy plugin install .` from the directory containing `plugin.json`. Start a new conversation and type `/domain-scan`.

## Try it

Replace `example.com` with a public domain you own, manage or have explicit permission to check.

> Check example.com once. Explain the SPF, DKIM and DMARC results and tell me what to fix first.

> Using the same report, explain whether my HTTPS configuration needs attention.

For a specific DKIM selector, include its name in the first request. The service can return a temporary report link. Anyone who has the link can view the report, so keep it private.

## Access and data use

The plugin enables only `scan_domain` over [Streamable HTTP](https://api.domainscan.tools/functions/v1/mcp-server). It requires no account or API key and runs no local scripts or hooks. It cannot change DNS records, enable monitoring or access private account data.

Each scan sends the hostname and an optional DKIM selector to Domain Scan. The service records requests for operation and abuse prevention, consumes scan quota, stores results and may notify its administrators. Do not include secrets or personal data. A score summarizes the checks performed and cannot guarantee that a site is secure.

[Setup guide](https://domainscan.tools/mcp) · [Privacy](https://domainscan.tools/privacy) · [Terms](https://domainscan.tools/terms) · [Support](mailto:hello@domainscan.tools)

The [MIT license](LICENSE) covers this plugin's configuration and documentation. The hosted service is subject to its own terms. Domain Scan and the logo belong to CYBERACE LTD.
