# WP1 requirements — baseline

**Source:** CIRCULess D1.1 *Digital Platform Alpha Version*, §3. Reproduced as the baseline for the beta platform (D2.1).
**Status:** baseline, unchanged.

Where D1.1 says "CIRCULess DWMP", it means the whole CIRCULess waste management platform — the core platform plus the services integrated into it.

---

## 3.1 Functional requirements

### 3.1.1 Decentralised environment requirements

**FR1 User Accounts**
- Users can register, authenticate, update profiles, and delete/unregister accounts with verified deletion workflows.
- Unique user identifiers are required for authenticated sessions, which are necessary for any access.

**FR2 Organisations setup**
- Create organisations, invite/join, leave/abandon, manage roles and view employee list.
- At least two roles should be available: admin and regular user, with the possibility of extending this based on the project's needs.

**FR3 Assets management**
- Support different asset types, such could be datasets, catalogues, data services, microservices or others. At least a type for a data producer and consumer must exist.
- Asset metadata can be seen and updated.
- Asset must be uniquely identifiable (PIDs — persistent identifiers) and have rich descriptors.

**FR4 Asset Lifecycle**
- Assets can be registered, updated and deleted.
- Asset interactions and access are logged.

**FR5 Asset access management and privacy**
- Accessibility and sharing rules must be available.
- Owner can request/grant/deny/revoke usage access to other parties.
- Asset privacy or license can be set by owner.

**FR6 Control plane and node fabric**
- Control plane to provide governance, security policy distribution, identity/trust, node discovery, community/workspace management, and orchestration policies.
- Services can run in the platform or on user premises, but access should be offered seamlessly over APIs.
- Register, verify, and list participant nodes with their basic information and public keys for identity verification.

**FR7 Search & Discovery**
- Search engine to query based on metadata.
- Catalogue to visualise assets.
- Federated discovery, ability to query distributed nodes and compile results.

**FR8 Interoperability and open APIs**
- All integrated assets can be accessed through Open APIs, which should follow a consistent structure and be clearly defined.
- At least REST/JSON APIs should be supported.
- Unified API gateway and ingress security.

**FR9 Policies, consent and collaboration environment**
- Usage policies should be defined to express rights/obligations/restrictions.
- The Open Digital Rights Language (ODRL 2.2) standard will be used to define the policies.
- Participants can agree to share assets access.

### 3.1.2 Waste management platform requirements

**FR10 Integration of the Digital Product Passport**
- Support retrieval, creation, and updating of DPPs via standardised API calls.
- Exchange data using harmonised JSON schemas, including key metadata (materials, carbon footprint, repairability).
- Enforce secure access to all DPP interactions through JSON Web Tokens (JWT) authentication.

**FR11 Data ingestion, harmonisation, and storage**
- Ingestion of data via adapters.
- Process the ingested data to store metadata about them (data types, storage path, owners and other relevant information).
- Object storage for the ingested data.

**FR12 Microservices orchestration**
- Service store with metadata descriptions of the various tools in the platform.
- All microservices should be accessible over APIs with common authentication mechanisms.
- A more detailed definition will be provided in D2.1 "Platform beta version", as the main work on the microservices will be done in WP2.

**FR13 Decision support**
- Tools and microservices provided by CIRCULess partners will be combined to build more complex processes and generate secondary data.
- Concrete and timber use cases are under definition in WP6.
- A more detailed definition will be provided in D2.1 "Platform beta version", as the main work on the microservices will be done in WP2.

### 3.1.3 Digital product passport requirements

Information related to the Digital Product Passport is detailed in Deliverable 1.3 "Product passport tool".

### 3.1.4 Data requirements

**FR14 Data supported types**
- Ingest unstructured data (images / binaries / text / PDFs; …).
- Ingest structured data (JSONs / CSVs / Parquet; …).
- Support storage of structured and unstructured data.

**FR15 Metadata and data models**
- Common data formats and models must be used to describe assets (RDF / OWL / JSON-LD; OpenBIM / IFC where relevant).
- All data must include metadata associated with appropriate descriptors and unique identifiers.

---

## 3.2 Non-functional requirements

### 3.2.1 Privacy and security

**NFR1 Authentication and authorisation**
- All users/services authenticated (OAuth/OIDC).
- Use of JWT (JSON Web Tokens).
- Mutual TLS for service-to-service interactions.
- Use of X.509 certificates for M2M authentication.

**NFR2 Encryption**
- In-transit encryption for all communication channels.
- When possible or for sensitive information, encrypt data at rest.

**NFR3 Audit and observability**
- Append-only audit logs for platform operations.
- Monitor performance and logs of the servers and platform core applications.

**NFR4 Privacy by design**
- Default to minimal data sharing.
- Default to minimum access rights and restrictive privacy levels.
- Offer the possibility to store data on premises.

### 3.2.2 Availability and performance

**NFR5 System must be scalable**
- Horizontal scalability with the possibility to add more nodes.
- Vertical scalability.

**NFR6 Availability & recovery**
- Aiming for availability over 99%. Should support 24x7 service availability with an acceptable downtime of 2%.
- The overall CIRCULess DWMP system should support recovery from out-of-service periods.

### 3.3 Interface / UI / UX requirements

**NFR7 Technical and non-technical users should be able to interact through graphical interfaces**
- CIRCULess DWMP should offer graphic interfaces to manage and configure assets (Technical UI).
- CIRCULess DWMP should offer (or link) graphic interfaces connected with the services integrated in the platform (User UI).

### 3.4 Public policy and regulatory requirements

**NFR8** Consent contracts must be approved by the owner to access data.

**NFR9** It should be possible to add licenses to any asset's metadata.

**NFR10** It should be possible to delete user accounts. With soft-delete and audit retentions, if applicable.

**NFR11** It should be possible to delete all stored metadata or data assets. With soft-delete and audit retentions if applicable.

**NFR12** Personal data: compliance with GDPR and reduction to a minimum of the storage of any personal information.
