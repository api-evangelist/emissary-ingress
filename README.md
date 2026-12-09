# Emissary-Ingress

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

Emissary-Ingress is a CNCF incubating Kubernetes-native API gateway built on the Envoy proxy. It provides ingress control, load balancing, authentication, rate limiting, and traffic management for microservices. Emissary-Ingress is configured through Kubernetes custom resources and supports canary releases, circuit breaking, and automatic retries.

**Areas:** API Gateway · Cloud-Native · Envoy · Incubating · Ingress · Kubernetes

## Emissary-Ingress on APIs.io

Everything profiled for Emissary-Ingress is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/emissary-ingress/](https://apis.io/providers/emissary-ingress/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Emissary-Ingress Gateway API](https://apis.io/apis/emissary-ingress/emissary-ingress-gateway-api/) — Emissary-Ingress supports a subset of the Kubernetes Gateway API standard, including GatewayClass, Gateway, and HTTPRoute resources. This enables teams to…
- [Emissary-Ingress Host API](https://apis.io/apis/emissary-ingress/emissary-ingress-host-api/) — Operations for managing Host custom resources that configure domain names, TLS certificate management via ACME/Let's Encrypt, and TLS termination for…
- [Emissary-Ingress Mapping API](https://apis.io/apis/emissary-ingress/emissary-ingress-mapping-api/) — Operations for managing Mapping custom resources that define routing rules for inbound HTTP/HTTPS traffic. A Mapping connects a URL path or prefix to a…
- [Emissary-Ingress RateLimitService API](https://apis.io/apis/emissary-ingress/emissary-ingress-ratelimitservice-api/) — Operations for managing RateLimitService custom resources that configure integration with external rate limiting services compatible with the Envoy rate…
- [Emissary-Ingress TLSContext API](https://apis.io/apis/emissary-ingress/emissary-ingress-tlscontext-api/) — Operations for managing TLSContext custom resources that define reusable TLS configuration including certificates, cipher suites, minimum protocol versions,…
- [Emissary-Ingress Auth Service API](https://apis.io/apis/emissary-ingress/emissary-ingress-auth-service-api/) — Operations for managing AuthService custom resources that configure external authentication and authorization services. Emissary-Ingress will call the…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Emissary-Ingress Agentic Access](https://apis.io/agentic-access/emissary-ingress/emissary-ingress-agentic-access/)

#### JSON Schema (3)

The data models the API reads and writes.

- [AuthService](https://apis.io/schemas/emissary-ingress/emissary-ingress-auth-service/)
- [AuthServiceList](https://apis.io/schemas/emissary-ingress/emissary-ingress-auth-service-list/)
- [Emissary-Ingress Mapping](https://apis.io/schemas/emissary-ingress/emissary-ingress-mapping/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Emissary Ingress Context](https://apis.io/jsonld/emissary-ingress/emissary-ingress-context/)

#### Collections (6)

Postman and Open Collection request collections.

- [Emissary-Ingress Configuration API](https://apis.io/collections/emissary-ingress/open-emissary-ingress/)
- [Emissary-Ingress Configuration AuthService API](https://apis.io/collections/emissary-ingress/open-emissary-ingress-authservice-api/)
- [Emissary-Ingress Configuration AuthService Host API](https://apis.io/collections/emissary-ingress/open-emissary-ingress-host-api/)
- [Emissary-Ingress Configuration AuthService Mapping API](https://apis.io/collections/emissary-ingress/open-emissary-ingress-mapping-api/)
- [Emissary-Ingress Configuration AuthService RateLimitService API](https://apis.io/collections/emissary-ingress/open-emissary-ingress-ratelimitservice-api/)
- [Emissary-Ingress Configuration AuthService TLSContext API](https://apis.io/collections/emissary-ingress/open-emissary-ingress-tlscontext-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [Emissary-Ingress — jsonschema rules](https://apis.io/rules/emissary-ingress/emissary-ingress-jsonschema-spectral-rules/)
- [Emissary-Ingress API Rules](https://apis.io/rules/emissary-ingress/emissary-ingress-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Emissary-Ingress Authentication](https://apis.io/security/emissary-ingress/emissary-ingress-authentication/)
- [Emissary-Ingress Domain Security](https://apis.io/security/emissary-ingress/emissary-ingress-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Emissary-Ingress Plans Pricing](https://apis.io/plans/emissary-ingress/emissary-ingress-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Emissary-Ingress Rate Limits](https://apis.io/rate-limits/emissary-ingress/emissary-ingress-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Emissary-Ingress Finops](https://apis.io/finops/emissary-ingress/emissary-ingress-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://emissary-ingress.dev)
- [Documentation](https://www.getambassador.io/docs/emissary/)
- [Getting started](https://www.getambassador.io/docs/emissary/latest/topics/install/yaml-install)
- [Pricing](https://www.gravitee.io/pricing)
- [Support](https://www.getambassador.io/docs/emissary/latest/about/support)
- [Blog](https://blog.getambassador.io/)
- [Trust centre](https://trust.gravitee.io/)
- [Privacy policy](https://www.gravitee.io/privacy-policy)
- [GitHub](https://github.com/emissary-ingress)
- [Status](https://status.getambassador.io/)

## API Evangelist rating

**Kin Score 30.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 60.7 |
| Contract governance | 9.8 |
| Operational transparency | 11.9 |
| Developer ergonomics | 17.9 |
| Access clarity | 12.8 |

**Agent readiness 23.7** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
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
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 10.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/emissary-ingress/](https://apis.io/providers/emissary-ingress/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Emissary-Ingress: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/emissary-ingress/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
