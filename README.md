# Runa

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

Runa is a global digital payouts platform that enables businesses to automate digital reward and gift card distribution through a single API. The platform provides access to over 5,000 gift cards and payout options across 190+ countries, supporting B2C payments, employee rewards, customer incentives, and loyalty programs. The Runa API supports synchronous and asynchronous order modes, balance management, product catalog browsing, and webhook-based event notifications for order completions.

**Areas:** Gift Cards · Rewards · Payments · Incentives · Payouts · Loyalty & Incentives

## Runa on APIs.io

Everything profiled for Runa is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/runa/](https://apis.io/providers/runa/)** — or go straight to one of the APIs or properties below.

### APIs (4)

- [Runa Balance API](https://apis.io/apis/runa/runa-balance-api/) — Retrieve account balance by currency.
- [Runa Orders API](https://apis.io/apis/runa/runa-orders-api/) — Create, retrieve, list, and estimate digital reward orders.
- [Runa Products API](https://apis.io/apis/runa/runa-products-api/) — Browse the Runa product catalog by name, category, or country.
- [Runa Utilities API](https://apis.io/apis/runa/runa-utilities-api/) — Utility endpoints for connectivity testing.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Runa Webhooks](https://apis.io/asyncapis/runa/runa-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Runa Agentic Access](https://apis.io/agentic-access/runa/runa-agentic-access/)

#### JSON Schema (9)

The data models the API reads and writes.

- [Balance](https://apis.io/schemas/runa/runa-balance/)
- [Category](https://apis.io/schemas/runa/runa-category/)
- [Country](https://apis.io/schemas/runa/runa-country/)
- [CreateOrderRequest](https://apis.io/schemas/runa/runa-create-order-request/)
- [EstimateOrderRequest](https://apis.io/schemas/runa/runa-estimate-order-request/)
- [Runa Order](https://apis.io/schemas/runa/runa-order/)
- [OrderEstimate](https://apis.io/schemas/runa/runa-order-estimate/)
- [Pagination](https://apis.io/schemas/runa/runa-pagination/)
- [Product](https://apis.io/schemas/runa/runa-product/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [Runa Structure](https://apis.io/json-structure/runa/runa-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Runa Context](https://apis.io/jsonld/runa/runa-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Runa Vocabulary](https://apis.io/vocabularies/runa/runa-vocabulary/)

#### Examples (2)

Example requests and responses.

- [Runa Create Order Example](https://apis.io/examples/runa/runa-create-order-example/)
- [Runa Get Balance Example](https://apis.io/examples/runa/runa-get-balance-example/)

#### Collections (9)

Postman and Open Collection request collections.

- [Runa Payouts Balance API](https://apis.io/collections/runa/open-runa-balance-api/)
- [Runa Payouts Balance Orders API](https://apis.io/collections/runa/open-runa-orders-api/)
- [Runa Payouts API](https://apis.io/collections/runa/open-runa-payouts-api/)
- [Runa Payouts Balance Products API](https://apis.io/collections/runa/open-runa-products-api/)
- [Runa Payouts Balance Utilities API](https://apis.io/collections/runa/open-runa-utilities-api/)
- [Runa Payouts Balance API](https://apis.io/collections/runa/postman-runa-balance-api/)
- [Runa Payouts Balance Orders API](https://apis.io/collections/runa/postman-runa-orders-api/)
- [Runa Payouts Balance Products API](https://apis.io/collections/runa/postman-runa-products-api/)
- [Runa Payouts Balance Utilities API](https://apis.io/collections/runa/postman-runa-utilities-api/)

#### Governance rules (3)

Spectral rulesets for the provider's contracts.

- [Runa — jsonschema rules](https://apis.io/rules/runa/runa-jsonschema-spectral-rules/)
- [Runa API Rules](https://apis.io/rules/runa/runa-rules/)
- [Runa API Rules](https://apis.io/rules/runa/runa-spectral-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Runa Authentication](https://apis.io/security/runa/runa-authentication/)
- [Runa Domain Security](https://apis.io/security/runa/runa-domain-security/)
- [Runa Trust Center](https://apis.io/security/runa/runa-trust-center/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Runa Plans Pricing](https://apis.io/plans/runa/runa-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Runa Rate Limits](https://apis.io/rate-limits/runa/runa-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Runa Finops](https://apis.io/finops/runa/runa-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.runa.io/)
- [Documentation](https://developer.runa.io/)
- [Getting started](https://developer.runa.io/docs/getting-started)
- [API reference](https://developer.runa.io/welcome)
- [Changelog](https://developer.runa.io/changelog/api)
- [Blog](https://runa.io/blog/)
- [Compliance](https://trust.runa.io/)
- [Terms of service](https://runa.io/terms-of-use)
- [Privacy policy](https://runa.io/privacy)
- [Status](https://status.runa.io/)

## API Evangelist rating

**Kin Score 38.6** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 68.6 |
| Contract governance | 13.6 |
| Operational transparency | 7.1 |
| Developer ergonomics | 41.7 |
| Access clarity | 23.4 |

**Agent readiness 35.0** — agent-ready

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | yes |
| Unattended Agent Grants | na |

**Regulatory alignment 14.3** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/runa/](https://apis.io/providers/runa/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Runa: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/runa/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
