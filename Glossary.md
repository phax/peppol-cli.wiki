# Glossary

One line per term. Anything not verified against a specification or against source code in this ecosystem is
marked `TODO(verify)` for review.

| Term | Definition |
|------|-----------|
| **AP** — Access Point | A service provider's software endpoint that sends and receives business documents on behalf of participants over AS4. |
| **SMP** — Service Metadata Publisher | A service that publishes, per participant, which document types and processes that participant can receive, and at which endpoint. |
| **SML** — Service Metadata Locator | The central service that maintains the DNS records through which a participant's SMP is found. `> TODO(verify): the precise wording of the role as defined in the Peppol SML specification` |
| **BDXL** | The OASIS specification for locating a metadata service via DNS, which the Peppol discovery process builds on. `> TODO(verify): exact title and version of the OASIS BDXL specification, and which version Peppol references` |
| **BDXR** | The OASIS technical committee and specification family behind the SMP data model; OASIS BDXR SMP 1.0 and 2.0 are the non-Peppol-flavoured SMP standards. `> TODO(verify): exact titles and the relationship to the Peppol SMP specification` |
| **NAPTR** | A DNS record type that maps a name to a service and URI rather than to an address; used to point a participant's DNS name at its SMP. `> TODO(verify): whether plain NAPTR, U-NAPTR or both are used, and the RFC to cite` |
| **U-NAPTR** | The NAPTR-based resolution profile that yields a URI directly, used in the SMP lookup chain. `> TODO(verify): exact name, RFC and the role it plays relative to plain NAPTR` |
| **Participant identifier** | Identifies a sender or receiver in the network, consisting of an issuing scheme and a value within that scheme. `> TODO(verify): the canonical textual form and the authoritative rules — Peppol Policy for use of Identifiers` |
| **Document type identifier** | Identifies the kind of document a participant can receive, including its customization and version. `> TODO(verify): canonical form, and the scheme identifier currently mandated` |
| **Process identifier** | Identifies the business process in which a document type is exchanged. `> TODO(verify): canonical form and current scheme identifier` |
| **Customization ID** | The part of a document type identifier that names the specific business rule set a document claims to conform to; the CLI uses it to pick the validation artefact. |
| **Transport profile** | Identifies the transport protocol and profile of an SMP endpoint, so a sender knows how to deliver to it. `> TODO(verify): the currently valid transport profile identifier values, from the Peppol Code Lists` |
| **Seat ID** | The identifier of a Peppol service provider "seat", carried in the service provider's certificate. The format is verified as `P` followed by two uppercase letters and six digits (`PeppolIdentifierHelper.REGEX_SEAT_ID = "P[A-Z]{2}[0-9]{6}"`). `> TODO(verify): which certificate field carries it (subject CN component?)` |
| **Peppol Directory** | The central, searchable index of participants and their published business cards. |
| **Business card** | The structured description of a participant — name, country and further details — published so the Directory can index it. `> TODO(verify): whether it is served by the participant's SMP and the specification that defines it` |
| **MLS** — Message Level Status | A status reported back about a received message, distinct from the transport-level AS4 receipt. The expansion is confirmed from peppol-commons' `peppol-mls` module (`PeppolMLSBuilder`, `EPeppolMLSResponseCode`), which is UBL-based and Schematron-validated. `> TODO(verify): the MLS specification name and version, and the substantive difference from MLR — peppol-commons ships both a peppol-mls and a peppol-mlr module with parallel APIs, and which one applies when is not clear from the source alone` |
| **MLR** — Message Level Response | The sibling concept to MLS, with its own builders and response/status-reason code enums in peppol-commons' `peppol-mlr` module. `> TODO(verify): when MLR applies rather than MLS` |
| **Phorm** | A standalone, API-only document validation service built on the `phive` validation engine and the `phive-rules` rule sets; `peppol-cli` sends documents to a configured instance. (Verified against the `phorm` README.) |
| **VESID / DVR Coordinate** | The identifier of a validation artefact set, written `groupId:artifactId:version[:classifier]`, where the version may be a pseudo-version such as `latest` or `latest-active`. Originally "Validation Executor Set ID", renamed to DVR Coordinate. (Verified in `ph-diver`.) |
| **phive** | The open source validation engine that executes validation artefacts; the engine behind Phorm. |
| **ddd** | The library that determines a document's syntax, Customization ID and derived VESID from its content, including unwrapping SBDH and XHE envelopes. (Verified in the `ddd` repository.) |
| **SBDH** — Standard Business Document Header | The envelope wrapped around a business document carrying sender, receiver and document type metadata. `> TODO(verify): the defining standard (UN/CEFACT?) and the current Peppol SBDH specification version` |
| **PKI** — Public Key Infrastructure | Here: the Peppol certificate hierarchy, the CAs that issue AP and SMP certificates, and the trust chains used to verify them. |
| **OCSP / CRL** | The two mechanisms for checking whether a certificate has been revoked — an online status query and a published revocation list respectively. |
| **Service group** | The SMP resource representing one participant and listing the document types it supports. `> TODO(verify): exact term and structure per the Peppol SMP specification` |
| **Service metadata** | The SMP resource describing, for one participant and document type, the processes, endpoints, transport profiles and certificates involved. `> TODO(verify): exact term per the Peppol SMP specification` |
| **TSR / EUSR** | Transaction Statistics Report and End User Statistics Report — periodic statistics a service provider submits about its own traffic. Out of scope; see [ADR-002](Decisions#adr-002-tsreusr-submission-out-of-scope). `> TODO(verify): exact names and current versions` |
| **Test / production network** | Peppol runs a separate test and production environment, each with its own SML DNS zone, Directory and certificate hierarchy. Selected with `--network`. |
