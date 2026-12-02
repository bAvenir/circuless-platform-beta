# CIRCULess core platform — requirements as delivered (WP2, beta)

**Version:** 1.0 · **Status:** statement of the beta as built
**Derived from:** `WP1_requirements.md` (D1.1 §3, unchanged baseline)
**Security requirements:** `security_requirements.md`

---

## 1. How to read this

**Applies to**

| Code | Meaning |
|---|---|
| **Core** | CIRCULess core platform — Cloud and Nodes. This architecture |
| **Service** | A CIRCULess service (Workflows, KB, DPP, …). Met by the service owner; the core only makes integration possible |
| **Both** | The core provides the mechanism; services provide the content |

**Status**

| Status | Meaning |
|---|---|
| ✅ **Delivered** | Built, and demonstrated in the M5 acceptance run |
| ◐ **Delivered with limits** | Built and working, with a named part of the D2.1 wording not met |
| ⊘ **Not delivered** | Committed for the beta and not built |
| ⏭ **Deferred** | Moved to the final version *by decision, in D2.1*, and stated there |
| ➡️ **Reassigned** | Belongs to a service, not to the core |

## 2. Summary

| Req | Topic | Applies to | Status | What is outstanding |
|---|---|---|---|---|
| FR1 | User accounts | Core | ◐ | Self-registration cannot complete — mail does not leave the host |
| FR2 | Organisations setup | Core | ⊘ | The member list, which is what FR2 was reduced to |
| FR3 | Assets management | Core | ✅ | Persistent identifiers ⏭ as stated |
| FR4 | Asset lifecycle | Core | ✅ | — |
| FR5 | Access management and privacy | Core | ✅ | — (delivers more than asked: the offer direction) |
| FR6 | Control plane and node fabric | Core | ✅ | — |
| FR7 | Search and discovery | Core | ◐ | Filters by type, organisation and phase not built |
| FR8 | Open APIs and gateway | Core | ✅ | — |
| FR9 | Policies, ODRL | Core | ◐ | The ODRL profile document was not written |
| FR10 | DPP integration | Service + Core | ➡️ | Core integration ✅ |
| FR11 | Ingestion and storage | Both | ✅ | Object storage ⏭ as stated |
| FR12 | Service store, common auth | Core | ✅ | — |
| FR13 | Decision support | Service | ➡️ | Core invocation and delegation ✅ |
| FR14 | Data types | Core | ◐ | Capability real; the fixture does not exercise mixed types |
| FR15 | Metadata and models | Both | ✅ | — |
| NFR1 | Authentication and authorisation | Core | ◐ | MFA for platform operators decided, not enforced |
| NFR2 | Encryption | Core | ✅ | At-rest scope as decided in D2.1 |
| NFR3 | Audit and observability | Core | ◐ | Container and proxy logs are not retained 90 days |
| NFR4 | Privacy by design | Core | ✅ | — |
| NFR5 | Scalability | Core | ◐ | Validated with two nodes, not three |
| NFR6 | Availability and recovery | Both | ◐ | Restore test took a different path; no availability figure yet |
| NFR7 | Graphical interfaces | Both | ◐ | `dcat:landingPage` is not published |
| NFR8 | Owner approves consent | Core | ✅ | — |
| NFR9 | Licences in metadata | Core | ✅ | — |
| NFR10 | Account deletion | Core | ✅ | Maximum retention still open (O13) |
| NFR11 | Asset deletion | Core | ✅ | Maximum retention still open (O13) |
| NFR12 | GDPR, minimal personal data | Core | ◐ | Maximum retention open; DPIA screening is a draft |

**Totals across 27 requirements: 14 delivered · 10 delivered with limits · 1 not delivered · 2 reassigned to services.**

Two requirements carry a deferral that D2.1 itself states, so they are delivered against their own wording: FR3 (persistent resolvable identifiers) and FR11 (object storage).

---

## 3. Functional — decentralised environment

### FR1 — User Accounts

*Applies to:* Core · *Status:* ◐ Delivered with limits

Users are registered by invitation from an organisation admin. They authenticate through Keycloak, update their profile in the account console, and delete their account through a confirmed two-stage deletion: the account is disabled immediately and purged after the retention period (NFR10). Every authenticated session carries a unique, stable pseudonymous identifier (`sub`), and no request is served without one.

**Outstanding.** Self-registration with email verification is configured in the realm (`registrationAllowed`, `verifyEmail`, `resetPasswordAllowed` all true) but **cannot complete in the beta deployment**: the SMTP relay is a self-hosted Mailpit instance and no mail leaves the host. Accounts are therefore created by the platform operator in practice. The configuration is correct and the gap is deployment-level — a real relay makes both self-registration and password reset work with no code change.

*Demonstrated by:* T01, T29.

### FR2 — Organisations setup

*Applies to:* Core · *Status:* ⊘ Not delivered

Organisations are created by the platform operator as `/orgs/<slug>` groups, with admins in `/orgs/<slug>/admins`. Two roles exist — admin and member — and subgroups extend them per organisation. Access control distinguishes the two throughout: registries are `platform-admin` only, approvals and revocations are the provider organisation's admins, acceptance is the consumer organisation's admins.

**Outstanding — and this is the whole of the residual requirement.** D1.1's FR2 asked for invite, join, leave and the employee list. D2.1 softened it, by decision, to one sentence: *"Organisation admins can view their member list."* That endpoint (C19) **was not built**. There is no `/v1/orgs/{id}/members` route in the Cloud API, no console page, and acceptance case T30 was not run. Membership changes are made by the platform operator directly in Keycloak, with no self-service and no read-only view for an organisation's own admins.

The architecture for it is settled and the Cloud API's own documentation already describes the endpoint and its access rule (that organisation's admins only, D29). What is missing is the implementation.

*Not demonstrated:* T30.

### FR3 — Assets management

*Applies to:* Core · *Status:* ✅ Delivered (persistent identifiers ⏭ as stated in D2.1)

Assets are datasets — a single file or a bucket of objects — or services, registered as `dcat:Dataset` and `dcat:DataService`. Producer and consumer are roles an organisation takes in an agreement, not asset types. The owning organisation views and updates an asset's metadata through the node's management API or the console. Every asset has a globally unique identifier (UUID) and a DCAT-AP description in JSON-LD.

Persistent, resolvable identifiers that survive relocation between nodes follow in the final version, as D2.1 states. Acceptance case T31 is deferred with them.

*Demonstrated by:* T05, T06.

### FR4 — Asset Lifecycle

*Applies to:* Core · *Status:* ✅ Delivered

Assets are registered, updated and deleted; deletion is two-stage, as defined in NFR11. Every access and management operation is recorded in the node's append-only access log — allows and denies alike, with the pseudonymous subject, the acting organisation, the decision and a byte count.

*Demonstrated by:* T05, T28, T32.

### FR5 — Asset access management and privacy

*Applies to:* Core · *Status:* ✅ Delivered

The owning organisation, acting through its admins, sets an asset's sharing rules — `discoverability` for who may find it, `visibility` for who may reach it — and its licence. A consumer organisation requests access; the provider's admins grant, reject or revoke. A decision takes effect platform-wide within the 30 s sync interval plus the residual token lifetime, which is bounded at 5 minutes.

**Delivered beyond the requirement.** The beta also implements the opposite direction: a provider's admin can *offer* access without being asked, and the consumer's admin accepts. D2.1's FR5 describes only the request path. The offer path is built, reachable in the console, and governed by the same authorisation rule.

*Demonstrated by:* T07, T08, T09–T13, T26, T34.

### FR6 — Control plane and node fabric

*Applies to:* Core · *Status:* ✅ Delivered

The control plane provides identity and trust through Keycloak with per-node keys; distributes agreements and the organisation map to every node, which continue to enforce from that cached state when the Cloud is unreachable; and holds a registry of participant nodes with their public keys and the organisations each hosts. A node publishes its own identity at `/.well-known/circuless-node`. Nodes are verified by the platform operator at registration.

Nodes run in the Cloud or on a partner's premises and are reached uniformly — over the overlay for platform components, and through the shared public gateway for clients outside it. Collaboration is organised through organisations and agreements; workspaces are out of scope for the beta. Orchestration policies are provided by the Workflows service.

*Demonstrated by:* T02, T18, T24, T27.

### FR7 — Search & Discovery

*Applies to:* Core · *Status:* ◐ Delivered with limits

Search runs over the metadata of assets on all nodes, compiled in the Cloud catalogue from what each node publishes. A record appears only if its owner set it discoverable, and the catalogue is filtered by discoverability and never by visibility. Catalogue access requires authentication; there is no anonymous access.

**Outstanding.** D2.1 states that *"search can be filtered by asset type, organisation and value-chain phase."* Those filters were **not built**. `GET /v1/catalogue` accepts a free-text `q` and a `limit`, and matches with `ILIKE` over title and description. The value-chain phase (`dcat:theme`) is extracted into a column and displayed on each record in the console, but it cannot be filtered on, and neither can asset type or organisation. The columns the filters would use already exist, so this is additive work rather than a redesign.

Query-time federation across nodes remains a later option, as D2.1 states.

*Demonstrated by:* T09, T10.

### FR8 — Interoperability and open APIs

*Applies to:* Core · *Status:* ✅ Delivered

Every asset is reached through the same node API — `/data` for datasets, `/invoke` for services — under one authentication model, REST over JSON throughout, with `/v1` on every route. Ingress security is enforced by every node on every request rather than at a single choke point, because on-premises nodes are reached over the overlay without passing through the Cloud. A shared public gateway serves clients outside the overlay; it passes `Authorization` through untouched, never verifies tokens, and routes `/v1` alone.

Both APIs have committed OpenAPI documents, regenerated and diffed in CI so a stale one fails the build. They are deliberately **not served** by the running API — an unauthenticated index of every route is worth a great deal to a scanner — so partner-facing documentation means handing over the file or reading the generated API surface on the documentation site.

*Demonstrated by:* T17, T24, T25.

### FR9 — Policies, consent and collaboration environment

*Applies to:* Core · *Status:* ◐ Delivered with limits

Agreements carry an ODRL-shaped policy. The node machine-enforces permissions — the actions `read` and `invoke` — the parties, and the temporal constraints `valid_from` and `valid_until`. Duties and other constraints are recorded in the agreement and shown to both parties, but are not machine-enforced in the beta, as D2.1 states. Participants agree through the request-and-approval flow, or through an offer and acceptance.

**Outstanding.** D2.1 hardened FR9 to require *"a documented **CIRCULess profile of ODRL 2.2**"*. **That document was not written.** It was costed at 0.25 d as deliverable Q4 and moved in `../../_old/02_requirements_and_quality.md` §7 to the document set accompanying the validation report; it did not land. What the node enforces is defined only by its code and tests, so a partner cannot be told in writing which ODRL terms the platform honours and which it merely records. Until it exists, FR9 is met at D1.1's original strength — policies are expressed and enforced — but not at the strength D2.1 committed to.

*Demonstrated by:* T12.

---

## 4. Functional — waste management platform

### FR10 — Integration of the Digital Product Passport

*Applies to:* Service + Core · *Status:* ➡️ Reassigned; core integration ✅ Delivered

The DPP API, its JSON schemas and its JWT security belong to the DPP service (ZERO, T2.5). The core integrates it as it integrates any service: registered in its owner's tenant with an upstream credential the consumer never sees, invoked through a node under an agreement, with the provider's credential injected and every inbound `X-CIRCULess-*` header stripped. A DPP adapter service (`circuless-dpp-adapter`) is integrated on this path.

*Demonstrated by:* T17, T18 (as the service-invocation mechanism).

### FR11 — Data ingestion, harmonisation, and storage

*Applies to:* Both · *Status:* ✅ Delivered (object storage ⏭ as stated in D2.1)

Data is ingested through the node's upload API, used by organisations' pipelines and by adapter services. The node records technical metadata — type, size, checksum, storage location and owner. Harmonisation of content is performed by services, not by the core.

Nodes store data in file storage through `fsspec`. Object storage (MinIO / S3-compatible) is a configuration option of the same adapter, used from the final version, as D2.1 states.

*Demonstrated by:* T05, T14.

### FR12 — Microservices orchestration

*Applies to:* Core · *Status:* ✅ Delivered (core part)

The service store is the catalogue: services appear as `dcat:DataService` with an endpoint description pointing at their OpenAPI document and a value-chain phase. A service's `endpoint_url` is visible only to someone who may manage the resource, never to a consumer, so the node cannot be bypassed. All services are reached over APIs under one authentication model, through the node. Orchestration itself is provided by the Workflows service.

*Demonstrated by:* T06, T17.

### FR13 — Decision support

*Applies to:* Service · *Status:* ➡️ Reassigned; core mechanism ✅ Delivered

Combining tools into processes is the Workflows service's work. The core provides what makes it possible: uniform invocation of any service through a node, and token exchange so that an application can act with a signed-in user's identity — the node sees the user as the subject and the service as the authorised party. An application acting as itself gets only what its own organisation has an agreement for; there is no privileged platform path.

*Demonstrated by:* T22, T23.

---

## 5. Functional — data

### FR14 — Data supported types

*Applies to:* Core · *Status:* ◐ Delivered with limits

The node is content-agnostic: any file, any bucket object, any content type, structured or not. A dataset may be a single file or a bucket; a consumer lists the bucket's manifest, fetches one object, and resumes a partial download with a `Range` request answered `206`.

**Outstanding — evidence, not capability.** The implementation plan specified the M5 fixture's `timber-batches` bucket as *"5 objects incl. a PDF, an image and a Parquet file — FR14"*, and `../../_old/02_requirements_and_quality.md` §4 asked for the mixed fixture explicitly *"so the test shows it"*. The acceptance case uploads five bucket objects and asserts the manifest lists five, without exercising mixed content types. The requirement is almost certainly met; nothing demonstrates it.

*Demonstrated by:* T05, T14.

### FR15 — Metadata and data models

*Applies to:* Both · *Status:* ✅ Delivered

All asset metadata is DCAT-AP expressed in JSON-LD. The project's own terms — `circuless:classification`, `circuless:discoverability`, `circuless:shape` — are declared in each record's `@context` under the published namespace `https://circuless.bavenir.eu/ns#`, which must not move, because a consumer that stored a record resolved those terms against it. Every asset carries a description, a licence and a UUID. IFC and other domain models are stored as files, described by the same metadata.

*Demonstrated by:* T05, T06, T09.

---

## 6. Non-functional — privacy and security

### NFR1 — Authentication and authorisation

*Applies to:* Core · *Status:* ◐ Delivered with limits

All users and services authenticate through OAuth 2.0 / OIDC against Keycloak; every token is a JWT. Authorization code flow with PKCE only — implicit and password grants are disabled on every shipped client. Machine-to-machine clients authenticate with private keys bound to self-signed X.509 certificates (`private_key_jwt`); no shared secret is exchanged. A token names exactly one node audience, and Keycloak refuses a request for two.

Service-to-service transport is mutually authenticated and encrypted: WireGuard between nodes and the Cloud, mTLS towards upstream services that support it, otherwise TLS plus a per-service credential.

**Outstanding.** D2.1 states MFA is *mandatory for platform operators* in the beta. It is **configured but not enforced**: *Configure OTP* is available as a required action, and no policy makes it mandatory for `platform-admin`. The deferral is recorded in `../../circuless-cloud/SECURITY-DEFERRALS.md` and was due 4 November, which has passed. Partner-facing pages must not describe MFA as in place.

*Demonstrated by:* T01, T03, T04, T22, T23.

### NFR2 — Encryption

*Applies to:* Core · *Status:* ✅ Delivered as decided

In transit: every hop is encrypted — TLS with certificates from a public CA on every publicly reachable endpoint, and WireGuard on the overlay. TLS 1.2 is the floor, 1.0 and 1.1 are refused, weak suites are off, and HSTS runs at six months.

At rest: secrets, upstream credentials (Fernet on the node's `ServiceCredential`) and backups are encrypted, and passwords are hashed with Argon2. Non-sensitive partner data on BVR infrastructure is not encrypted at rest at TRL 5 — the decision D2.1 records — and the boundary is enforced in code rather than by policy alone: a cloud-operated node refuses a `sensitive` classification with `422 classification_not_permitted`, and a node with no operator configured is treated as cloud-operated and refuses it too. Sensitive data stays on the partner's own node, where at-rest protection is the partner's responsibility, and this is stated to partners in writing.

Encryption at rest becomes mandatory under the trigger in `../../circuless-cloud/deploy/security/real-data-transition-checklist.md` §1.

### NFR3 — Audit and observability

*Applies to:* Core · *Status:* ◐ Delivered with limits

Append-only audit logs record every access and management decision on every node; every agreement, organisation and node-registry change in the Cloud API with actor, acting organisation, time, and the before and after; and authentication and administrative events in Keycloak. The append-only property is structural — no update or delete path exists in the code for either log, and the database role is refused those operations. Keycloak retains events for 90 days, enforced by the realm rather than by an operator remembering. `pgaudit` records DDL, role changes and writes, with connections and disconnections logged.

**Outstanding.** The 90-day floor holds only for what lives in a database. Container logs are `json-file` with `max-size: 10m` and `max-file: 3` — 30 MB per service, rotated by size with no time floor — and that is where the `pgaudit` trail goes. No log shipping is configured: there is no Loki, promtail or Alloy configuration, and the Grafana/Loki tenant named in the stack notes remains an assumption (O17). There is no Traefik access log, so there is no HTTP-level record at the edge.

*Demonstrated by:* T28, T32, T33.

### NFR4 — Privacy by design

*Applies to:* Core · *Status:* ✅ Delivered

New assets default to discoverability `hidden` and visibility `org`. Publishing to the catalogue or sharing with another organisation requires an explicit action by the owner — the default is never the starting point for exposure. A member of another organisation searching for an undisclosed resource finds nothing, because the catalogue filters by discoverability.

*Demonstrated by:* T34, T10.

---

## 7. Non-functional — availability and performance

### NFR5 — Scalability

*Applies to:* Core · *Status:* ◐ Delivered with limits

Adding a node requires no change to existing nodes or to the Cloud: a node registers itself, the gateway route is generated from the node registry, and nothing else is touched. The Cloud API is stateless and can be replicated. Honest limits: a node's SQLite is single-writer, with PostgreSQL available by configuration for a busy node, and Keycloak runs as a single instance with HA deferred.

**Outstanding.** D2.1 states the beta is *"validated with at least three nodes and two organisations"*. The M5 acceptance run used **two** nodes — `alpha-onprem` and `bvr-cloud` — and two organisations. The two-organisation half is met; the three-node figure was not reached, so the claim as written is not yet evidenced.

*Demonstrated by:* T18, T24 (multi-node reachability).

### NFR6 — Availability & recovery

*Applies to:* Both · *Status:* ◐ Delivered with limits

The Cloud components target 98% monthly availability during pilots, with 95% as the TRL 5 acceptance threshold. Availability is measured by Uptime Kuma, which runs off the Cloud host so that it survives and records that host's own outages. Nodes keep enforcing access from cached state while the Cloud is unreachable, and report their own staleness on `/healthz` and `/metrics` while disconnected.

Recovery is implemented: a `backup` service runs `pg_dumpall` of the whole cluster piped into restic nightly and the configuration weekly, to EU object storage off the host, encrypted with a password held in a Docker secret and in Passbolt. The nightly job reads the snapshot back, checks it contains every expected database and the role globals, and forgets it if it does not — a snapshot that cannot be restored is not kept. Recovery point 24 h, recovery time 4 h.

**Outstanding, two things.** The restore test (T35) was run **against Hetzner's daily machine images, not the restic repository** — recorded at the time, on 19 October, because Keycloak's Postgres was not reachable from this host's backup job and the machine image covers it. The restic path the requirement names has therefore never been restore-tested. And there is **no deployed availability figure**: T26 has no measurement against the deployment, and no monthly availability report has been produced.

Nodes on partners' premises are excluded from the target, as D2.1 states, because their availability depends on the partner's host; services' availability is their owners' responsibility.

*Demonstrated by:* T27, T35 (by the machine-image path).

---

## 8. Non-functional — interfaces

### NFR7 — Graphical interfaces

*Applies to:* Both · *Status:* ◐ Delivered with limits

Technical UI: the Cloud management console (`circuless-management-ui-beta`) covers sign-in, the catalogue, agreements, downloads, service contracts, the node registry and the audit view; the node serves its own `/ui` for per-resource management. The console holds no session in a cookie — session data is in `sessionStorage` — and shows a principal type and a truncated subject rather than a name or an email. User UI is provided by the services themselves.

**Outstanding.** D2.1's note states that *"service resources carry a link to their user interface (`dcat:landingPage`), shown in the catalogue."* **They do not.** The node deliberately does not publish `dcat:landingPage`, and says so in `../../circuless-node/src/circuless_node/dcat.py`: its only per-resource page is behind `/ui`, and the gateway routes `/v1` alone, so the link would point somewhere a consumer cannot reach. That note was the one addition `../../_old/02_requirements_and_quality.md` made for NFR7 — the requirement's "or link" half — and it is the half that is absent. Either the node publishes a reachable landing page, or the D2.1 note is withdrawn; at present the document says something the platform does not do.

---

## 9. Non-functional — public policy and regulatory

### NFR8 — Owner approves consent

*Applies to:* Core · *Status:* ✅ Delivered

Under `agreement` visibility no access is possible without an agreement accepted by the provider organisation's admin. A consumer who has found a record but has no agreement is refused `403 no_agreement` — a reason code, not a bare refusal. `public` visibility is an explicit owner choice, and with NFR4's defaults it is never where an asset starts.

*Demonstrated by:* T09, T12.

### NFR9 — Licences in metadata

*Applies to:* Core · *Status:* ✅ Delivered

Every asset's metadata carries a licence (`dct:license`) chosen from a controlled list of SPDX identifiers and EU Vocabularies licences. A licence is mandatory before an asset can be published to the catalogue: the node refuses with `422 licence_required`, checked against the *resulting* state so that a two-step publish cannot slip past it, and the Cloud catalogue refuses a record without one rather than relying on the node's version being current.

*Demonstrated by:* T05, T09.

### NFR10 — Account deletion

*Applies to:* Core · *Status:* ✅ Delivered

Account deletion is two-stage. The account is disabled immediately and cannot authenticate; it is purged after the retention period. Audit records keep the pseudonymous subject identifier, so the trail survives, and after purge it can no longer be linked to a person. The capability belongs to the Cloud API rather than to Keycloak's native action, deliberately, so that the second stage is actually carried out.

The retention period is at least 90 days; the maximum is still to be set (O13).

*Demonstrated by:* T29.

### NFR11 — Asset deletion

*Applies to:* Core · *Status:* ✅ Delivered

Asset deletion is two-stage. The catalogue record is withdrawn and reads are refused immediately — the Cloud withdraws the record when the node reports the asset withdrawn — and data and metadata are purged at `purge_after`. Access log entries survive the deletion.

The retention period is at least 90 days; the maximum is still to be set (O13).

*Demonstrated by:* T32.

### NFR12 — Personal data and GDPR

*Applies to:* Core · *Status:* ◐ Delivered with limits

Personal data is held to a minimum and its handling is documented. Four data classes are defined — synthetic, non-sensitive partner data, sensitive partner data, platform personal data — with placement rules per class and a code-enforced refusal of `sensitive` on cloud-operated nodes. Tokens sent to nodes carry no name and no email, so a node never receives one. No table outside Keycloak holds a name or an email; the audit and access logs carry a pseudonymous subject only. Data subject rights are a documented procedure in `data-subject-rights.md`: access and rectification in the Keycloak account console, erasure by the two-stage deletion of NFR10, portability by export on request. A privacy notice is published and linked from the footer of every documentation page, and the build refuses to publish it while any field is unfilled.

**Outstanding.** The maximum retention period is still open (O13), which NFR10 and NFR11 both depend on. The DPIA screening note — the record that a DPIA was assessed and is not required — exists at v0.1 draft with one check outstanding in its §3, so the assessment is written but not closed.

---

## 10. What was removed from the WP1 requirements

Each entry below is a reduction of D1.1 §3 taken **by decision**, through `../../_old/02_requirements_and_quality.md` and accepted on 24 Sep 2026, and carried into D2.1. None of them is a gap; the gaps are stated inside each requirement above, and the candidate work to close them is in `../../planned_upgrades.md`.

| WP1 requirement | What was removed | Why |
|---|---|---|
| **FR2** Organisations | Invite, join, leave — self-service membership | Keycloak **Groups** were chosen over the Organizations feature (D4), which is what supplies invitations. Building them in the Cloud API was costed at 2 d against 0.5 d for operator-mediated membership. Self-service returns in the final version |
| **FR3** Assets | *Catalogues* as a registrable asset type | The catalogue is a platform function, not something an organisation registers. Keeping it as an asset type would have described the platform wrongly |
| **FR3** Assets | *"A type for a data producer and consumer"* | Producer and consumer are **roles an organisation takes in an agreement**, not properties of an asset. The requirement conflated two things; the design models them correctly |
| **FR3** Assets | Persistent resolvable identifiers (PIDs) | Deferred, not dropped. Resources carry UUIDs, but their URLs include the node and tenant, so they change if an asset moves. A resolver is the final version's work; acceptance case T31 is deferred with it |
| **FR6** Control plane | *"Governance"* | Undefined in D1.1, with no testable meaning. What is concrete — identity, trust, policy distribution, node registry — is stated instead |
| **FR6** Control plane | *"Community / workspace management"* | No counterpart in the design. Collaboration is organised through organisations and agreements; workspaces are out of scope for the beta |
| **FR6** Control plane | Orchestration policies | Reassigned to the **Workflows** service. Orchestration is a service concern, not a control-plane one |
| **FR7** Discovery | Federated query at run time | Replaced by harvesting: each node publishes its metadata to the Cloud catalogue, which compiles results from all nodes. Functionally a search covers every node; technically it queries an index, not the nodes live. This is the pattern most federated catalogues use, and it is worth saying rather than letting "federated" be read literally |
| **FR8** Open APIs | *"Unified API gateway"* as a single ingress | Replaced by something stronger: ingress security enforced **at every node on every request**, because on-premises nodes are reached over the overlay without passing through the Cloud. A shared public gateway still serves clients outside the overlay, but it is not the security boundary |
| **FR11** Ingestion | *Adapters* as a core component | Adapters are organisations' pipelines or adapter services using the upload API. They are integrations, not parts of the core |
| **FR11** Ingestion | Harmonisation of content | A service function. The core records technical metadata; it does not interpret content |
| **FR11** Ingestion | Object storage | Deferred, not dropped. The node uses `fsspec`, so MinIO is a configuration choice available from the final version |
| **FR12, FR13** | Orchestration and decision support themselves | Reassigned to the **Workflows** service. The core provides uniform invocation and acting on a user's behalf |
| **FR10** | The DPP API, schemas and its JWT security | Reassigned to the **DPP** service (ZERO, T2.5). The core integrates it like any other service |
| **NFR1** AuthN | Mutual TLS for *all* service-to-service traffic | Node ↔ Cloud and node ↔ node run over **WireGuard, which is mutual public-key authentication**, plus TLS. Towards upstream services it is mTLS where supported, otherwise TLS plus a per-service credential. The property D1.1 wanted is met by a different mechanism |
| **NFR2** Encryption | Encryption at rest for non-sensitive data at TRL 5 | D1.1's own wording — *"when possible **or for sensitive information**"* — supports this. BVR infrastructure stores only non-sensitive partner data, enforced in code, and sensitive data stays on the partner's node. The trigger that makes it mandatory is written down |
| **NFR5** Scalability | Open-ended horizontal and vertical scalability | Replaced with a measurable statement, because an unquantified claim cannot be validated. Specific numbers belong to the pilots' expected scale |
| **NFR6** Availability | *"Over 99% availability"* | D1.1 contradicted itself: 99% allows about 7.3 h of downtime a month, while its own *"acceptable downtime of 2%"* allows about 14.6 h. Resolved to a 98% target with a 95% TRL 5 acceptance threshold, so one bad month during the pilot does not fail the validation |
| **NFR6** Availability | Partner-operated nodes and services from the target | Their availability depends on the partner's host, or on the service owner. The core platform cannot be measured on infrastructure it does not run |
