<p align="center">
  <a href="https://www.ohspotted.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=org-profile"><img src="https://raw.githubusercontent.com/ohspotted/.github/main/profile/banner.png" alt="OhSpotted – Company Monitoring API changes, hiring and signals" width="100%"></a>
</p>

<p align="center">

[![Website](https://img.shields.io/badge/Website-ohspotted.com-111827)](https://www.ohspotted.com?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![Get API key](https://img.shields.io/badge/Get%20an%20API%20key-111827)](https://www.ohspotted.com/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile)

</p>

**OhSpotted** follows **company pages and job posts** and tells you what changed: a company starts hiring, its headcount moves, its tagline or description changes, a job opens or closes. Each page is read once a day and every change is kept as a signal, with its importance, the value before and after, and a link to see it. The same API key works with the REST API and the MCP server.

### Why OhSpotted?

- **Follow pages, not feeds** — add a company page or a job post once; OhSpotted reads it every day and keeps only what changed.
- **Signals you can act on** — hiring started or stopped, headcount changed, jobs opened or closed, new posts, a new tagline or description, each with the value before and after.
- **Ranked by importance** — every signal is rated 1 (small news), 2 (worth a look) or 3 (the kind of change you want to hear about quickly).
- **Unread tracking built in** — read only what's new with `unread=1`, then mark it as seen.
- **The API is free to call** — credits only pay for the daily reads: 3 a day for a company page, 1 for a job post. Requests are counted per month: 200 on the free plan, 5,000 with a credit pack, 50,000 on Spotter and 500,000 on Signals.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

```bash
curl -G https://www.ohspotted.com/api/v1/signals \
  -H "Authorization: Bearer $OHSPOTTED_API_KEY" \
  --data-urlencode "unread=1"
```

### Official SDKs

Use OhSpotted from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@ohspotted/sdk`](https://www.npmjs.com/package/@ohspotted/sdk) | `npm install @ohspotted/sdk` |
| Python | [`ohspotted`](https://pypi.org/project/ohspotted/) | `pip install ohspotted` |
| Go | [`ohspotted-go`](https://pkg.go.dev/github.com/ohspotted/ohspotted-go) | `go get github.com/ohspotted/ohspotted-go` |
| .NET | [`OhSpotted`](https://www.nuget.org/packages/OhSpotted) | `dotnet add package OhSpotted` |
| Ruby | [`ohspotted`](https://rubygems.org/gems/ohspotted) | `gem install ohspotted` |
| PHP | [`ohspotted/sdk`](https://packagist.org/packages/ohspotted/sdk) | `composer require ohspotted/sdk` |
| Java | [`ohspotted-java`](https://github.com/ohspotted/ohspotted-java) | build from source, see its README |
| CLI | [`@ohspotted/cli`](https://www.npmjs.com/package/@ohspotted/cli) | `npm install -g @ohspotted/cli` |
| MCP server | [`@ohspotted/mcp`](https://www.npmjs.com/package/@ohspotted/mcp) | `npx -y @ohspotted/mcp` |

### Repositories

- [**Company Change Tracking API**](https://github.com/ohspotted/company-change-tracking-api) — Every change found on the pages you follow, ranked by importance
- [**Company Monitoring API**](https://github.com/ohspotted/company-monitoring-api) — Follow company pages and read what changed on them, once a day
- [**Hiring Signals API**](https://github.com/ohspotted/hiring-signals-api) — Know when a company starts hiring, opens a job or grows its team
- [**Sales Trigger Events API**](https://github.com/ohspotted/sales-trigger-events-api) — Buying signals from the accounts you follow, every morning

### Tools

[MCP server](https://www.ohspotted.com/api/mcp) · [Claude plugin](https://github.com/ohspotted/ohspotted-plugin) · [API docs](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · [OpenAPI](https://www.ohspotted.com/openapi.json)

---

📚 [API reference](https://www.ohspotted.com/docs?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🔑 [Get your API key](https://www.ohspotted.com/signup?utm_source=github&utm_medium=referral&utm_campaign=org-profile) · 🌐 [www.ohspotted.com](https://www.ohspotted.com?utm_source=github&utm_medium=referral&utm_campaign=org-profile)
