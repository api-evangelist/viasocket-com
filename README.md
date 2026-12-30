# viaSocket

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

viaSocket is an integration layer for SaaS products and AI agents, built by Walkover Web Solutions Pvt Ltd (the makers of MSG91). It connects apps to a product or agent with managed OAuth authentication, triggers and webhooks, actions, embedded and multi-tenant automations, AI models and memory, scheduled and background execution, human approval steps and execution monitoring, and exposes connected apps to AI clients such as ChatGPT, Claude and Cursor through viaSocket MCP.

**Areas:** Company · Integration Platform · Workflow Automation · iPaaS · AI Agents · MCP · Webhooks · Embedded Integrations · No-Code

## viaSocket on APIs.io

Everything profiled for viaSocket is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/viasocket-com/](https://apis.io/providers/viasocket-com/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [viaSocket Apps API](https://apis.io/apis/viasocket-com/viasocket-apps-api/) — Plain-HTTP API behind viaSocket's embedded integrations, used from a product's backend to create connect links, list and revoke users' app authentications,…
- [viaSocket Plug Service API](https://apis.io/apis/viasocket-com/viasocket-plug-service-api/) — Catalog API for viaSocket plugs (apps), used to search plugins and list an app's actions and triggers, as named in the viaSocket Apps API documentation.
- [viaSocket Memory API](https://apis.io/apis/viasocket-com/viasocket-memory-api/) — Long-term AI memory service (viasocket-memory) that stores and retrieves what an AI learned about each user, team or account plus a product's documents,…
- [viaSocket MCP Service API](https://apis.io/apis/viasocket-com/viasocket-mcp-service-api/) — HTTP API of the viaSocket MCP service that turns a product's API into a hosted MCP server with its own login and custom domain, documented as a complete…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON Schema (6)

The data models the API reads and writes.

- [GetEmbedAiThreadsResponse](https://apis.io/schemas/viasocket-com/viasocket-com-get-embed-ai-threads-response/)
- [GetLogsOrgidResponse](https://apis.io/schemas/viasocket-com/viasocket-com-get-logs-orgid-response/)
- [PostEmbedServicesSlackActionsSendMessageOptionsRequest](https://apis.io/schemas/viasocket-com/viasocket-com-post-embed-services-slack-actions-send-message-options-request/)
- [PostEmbedServicesSlackTriggersNewMessageInChannelsSubscribeR](https://apis.io/schemas/viasocket-com/viasocket-com-post-embed-services-slack-triggers-new-message-in-channels-subscribe-r/)
- [PostFuncRequest](https://apis.io/schemas/viasocket-com/viasocket-com-post-func-request/)
- [PostPluginsSearchResponse](https://apis.io/schemas/viasocket-com/viasocket-com-post-plugins-search-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Viasocket Com Context](https://apis.io/jsonld/viasocket-com/viasocket-com-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [viaSocket Openapi Generated Overlay](https://apis.io/overlays/viasocket-com/viasocket-com-openapi-generated-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [viaSocket API Rules](https://apis.io/rules/viasocket-com/viasocket-com-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [viaSocket Authentication](https://apis.io/security/viasocket-com/viasocket-com-authentication/)
- [viaSocket Domain Security](https://apis.io/security/viasocket-com/viasocket-com-domain-security/)
- [viaSocket Vulnerability Disclosure](https://apis.io/security/viasocket-com/viasocket-com-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [viaSocket Plans Pricing](https://apis.io/plans/viasocket-com/viasocket-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [viaSocket Rate Limits](https://apis.io/rate-limits/viasocket-com/viasocket-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://viasocket.com/)
- [Documentation](https://viasocket.com/documentation)
- [Getting started](https://viasocket.com/documentation/quickstart)
- [Pricing](https://viasocket.com/pricing)
- [Sign up](https://viasocket.com/signup)
- [Support](https://viasocket.com/support)
- [Blog](https://viasocket.com/blogs)
- [Security](https://viasocket.com/security-and-compliance)
- [Terms of service](https://viasocket.com/terms)
- [Privacy policy](https://viasocket.com/privacy)
- [GitHub](https://github.com/viasocket)

## API Evangelist rating

**Kin Score 66.1** — strong · rubric 0.45.0 · scored 2026-12-30

| Facet | Score |
|---|---|
| Discoverability | 86.7 |
| Contract quality | 53.9 |
| Contract governance | 79.1 |
| Operational transparency | 43.3 |
| Developer ergonomics | 71.4 |
| Access clarity | 59.1 |

**Agent readiness 51.6** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | documented (partial credit) |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | three_quarters (partial credit) |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |
| Billing Self Service API | na |

**Regulatory alignment 33.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/viasocket-com/](https://apis.io/providers/viasocket-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for viaSocket: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/viasocket-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
