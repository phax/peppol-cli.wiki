# Specifications

The normative sources for everything in this wiki, with the versions actually consulted. Facts on other pages
that cite "the SML specification" or "the SMP specification" mean the versions below.

## Read and used for this wiki

| Spec | Version / date | Notes |
|------|----------------|-------|
| **Peppol Service Metadata Locator (SML)** | 1.3.0, 2025-02-06 | Discovery flow, the DNS name format, the participant hash, U-NAPTR rules, and the two SOAP management interfaces with all their operations and faults. |
| **Peppol Service Metadata Publishing (SMP)** | 1.4.0, 2025-02-06 | The REST **read** interface, resource URLs, percent encoding, HTTP status codes, the XML signature profile, and the redirect scheme. 1.4.0's change note is "Changes for mandatory TLS usage". |

Both are published under CC BY-NC-ND 4.0 by OpenPeppol AISBL at `https://docs.peppol.eu/edelivery/`.

## Referenced normatively by those two

Taken from the specs' own normative reference sections, so these names and versions are verified:

| Reference | Title | Relevance to `peppol-cli` |
|-----------|-------|---------------------------|
| **PFUOI 4.4.0** | Peppol Policy for use of Identifiers 4.4.0 | The authority for participant, document type and process identifier formats. **POLICY 7** specifies the participant hash. Both specs defer identifier format questions to it. |
| **BDXL 1.0** | OASIS "Business Document Metadata Service Location Version 1.0" | The DNS-based discovery design the SML builds on. |
| **RFC 4848** | "Domain-Based Application Service Location Using URIs and the Dynamic Delegation Discovery Service (DDDS)" | **This is the U-NAPTR reference.** It also makes the NAPTR service field case-insensitive. |
| **RFC 3986** | Uniform Resource Identifier (URI): Generic Syntax | Percent encoding of identifiers in SMP URLs; URI component case sensitivity. |
| **RFC 1034 / 1035** | Domain Names — Concepts and Facilities / Implementation and Specification | The DNS layer itself. |
| **RFC 6234** | US Secure Hash Algorithms | The SHA-256 used for the participant hash. |
| **RFC 2119** | Key words for use in RFCs to Indicate Requirement Levels | MUST/SHOULD/MAY throughout. |
| **XML-DSIG** | XML Signature Syntax and Processing (Second Edition) | The SMP response signature. |
| WS-I BP 1.1, WS-I BSP 1.0 | WS-I Basic Profile / Basic Security Profile | The SML SOAP bindings must conform. |

## Still to be consulted

| Spec | Needed for |
|------|-----------|
| **Peppol Policy for use of Identifiers 4.4.0** | Canonical identifier forms, POLICY 7's exact hash wording, and the participant identifier scheme rules. Several remaining `TODO(verify)` items in [Glossary](Glossary) and [Feature Catalogue](Feature-Catalogue) resolve here. |
| **Peppol PKI / certificate documentation** | The CSR subject DN and required attributes. The Seat ID question is settled (it is the certificate Subject CN) and so is the CA generation naming (G2 = `Config2018`, G3 = `Config2025`, G3 being current and the only one supported). |
| **Peppol Directory specification** (if one exists) | The search API surface and the business card retrieval URL are now known from the `phoss-directory` implementation, so nothing is blocked. Still worth confirming whether an OpenPeppol specification defines the business card format and the `businesscard/` SMP resource, since neither appears in Peppol SMP 1.4.0. `> TODO(verify): does a published Peppol Directory / business card specification exist?` |
| **Peppol Transport / AS4 profile** | Only for the transport profile identifier values and the TLS requirements on AP endpoints. Not needed for any planned feature beyond reporting. |
| **Peppol MLS specification** | See [Open Questions](Open-Questions) #4. |
| **OASIS BDXR SMP 1.0 / 2.0** | The non-Peppol SMP flavours the client libraries already support. |

## XML namespaces

Verified from both specs; useful when the CLI has to produce or read these documents.

| Prefix | Namespace URI | From |
|--------|---------------|------|
| `ids` | `http://busdox.org/transport/identifiers/1.0/` | both |
| `lrs` | `http://busdox.org/serviceMetadata/locator/1.0/` | SML |
| `smp` | `http://busdox.org/serviceMetadata/publishing/1.0/` | SMP — also the identifier for the SMP REST binding version 1.x |
| `ds` | `http://www.w3.org/2000/09/xmldsig#` | SMP |
| `wsa` | `http://www.w3.org/2005/08/addressing` | SMP (endpoint references) |
