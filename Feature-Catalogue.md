# Feature Catalogue

Every planned command, by area. **All entries are `proposed`** — nothing here is agreed or implemented yet.

Status values: `proposed` · `accepted` · `deferred` · `rejected`.

Library references were checked against the local `peppol-commons` 13.0.1-SNAPSHOT, `phorm`, `ddd`, `ph-diver`
and `ph-commons` sources. Where a capability does **not** exist in the libraries, the Notes column says so
explicitly rather than implying reuse.

## Identifiers

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol id validate <id>` | Validate a participant identifier: scheme syntax, value syntax, length limits, allowed character set. | proposed | `peppol-id`: `PeppolIdentifierFactory` (`isParticipantIdentifierSchemeValid`, `isParticipantIdentifierValueValid`); rule constants in `PeppolIdentifierHelper`. Strict and lax factories both exist — expose the choice as a flag. |
| `peppol id normalise <id>` | Print the canonical form, applying case folding where the scheme is case-insensitive. | proposed | `IIdentifierFactoryBase.getUnifiedValue`; the factory only folds case for schemes reported as case-insensitive, so the command should say which rule applied. |
| `peppol id check-value <id>` | Scheme-specific *semantic* value validation, including check digits. | proposed | `peppol-id-checks`: `IdentifierValidator.isValidParticipantIdentifier` over the `IParticipantIdentifierValidatorSPI`. **Only two validators are registered today** — Norwegian organisation number (mod-11) and Belgian (mod-97). **There is no GLN check-digit validator anywhere in peppol-commons.** Adding one means a new SPI implementation. `> TODO(verify): is GLN (ICD 0088) check-digit validation actually wanted, and is it legitimate to reject an identifier on that basis, or should it only warn?` |
| `peppol id scheme <icd>` | Look up an ISO 6523 ICD: scheme ID, name, and whether it is deprecated. | proposed | `peppol-id`: `PeppolParticipantIdentifierSchemeManager` (`getSchemeOfISO6523Code`, `isSchemeWithISO6523CodeDeprecated`), backed by the generated `EPredefinedParticipantIdentifierScheme` (code list version 9.7). Deprecation flagging comes for free. |
| `peppol id country <id>` | Derive the participant's country from the ICD and value where that is possible. | proposed | `peppol-id-checks`: `PeppolParticipantCountryHelper` (handles GLN, GS1, EU VAT incl. the `EL`/`XI` prefixes, IBAN). Needs `ph-masterdata`. Must be explicit that this is a derivation, not authoritative registry data. |
| `peppol id inspect <doctype-id>` | Decompose a document type identifier into root namespace, local name, customization ID and version. | proposed | `peppol-id`: `PeppolDocumentTypeIdentifierParts` / `PeppolGenericDocumentTypeIdentifierParts` (`extractFromString`). Two schemes exist — `busdox-docid-qns` and `peppol-doctype-wildcard` — and the wildcard form has its own separator (`@`) and indicator (`*`); the output must make clear which was parsed. |
| `peppol id inspect <process-id>` | Validate and display a process identifier. | proposed | `PeppolIdentifierFactory.isProcessIdentifierValueValid`; predefined values via `PredefinedProcessIdentifierManager`. |
| `peppol id seat <value>` | Validate a Seat ID against its format. | proposed | Format is verified: `PeppolIdentifierHelper.REGEX_SEAT_ID = "P[A-Z]{2}[0-9]{6}"`. Related to `peppol cert seat-id` below. |

## DNS / Discovery

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol dns hash <participant-id>` | Print the hashed DNS label for a participant. | proposed | `peppol-smp-client`: `AbstractBDXLURLProvider.getHashValueStringRepresentation`. **The algorithm is SHA-256 followed by Base32 with the padding stripped — not MD5.** Verified in source; the full layout is `strip-trailing(base32(sha256(lowercase(ID-VALUE))),"=") + "." + ID-SCHEME + "." + SML-ZONE`. Any documentation or memory saying MD5 refers to a provider that no longer exists in this version. |
| `peppol dns name <participant-id>` | Print the complete DNS name, including scheme and SML zone. | proposed | `getDNSNameOfParticipant`. Zone comes from `ESML` via the selected network. |
| `peppol dns resolve <participant-id>` | Walk the whole chain step by step — lowercase, hash, DNS name, NAPTR/U-NAPTR lookup, resolved SMP URL — showing each step's input, output and timing, and stopping at the first failure with a clear statement of *which* step failed. | proposed | `getSMPURIOfParticipant`; U-NAPTR resolution via `ph-dns` (`NaptrLookup`, `NaptrResolver`) and `dnsjava`. The provider exposes `setUseNaptrDebug`, `customDNSServers()` and `setUseDNSCache`, which map naturally onto `--verbose`, `--dns-server` and `--no-cache`. This step-by-step output is the single most valuable diagnostic in the tool. |
| `peppol dns resolve --provider peppol\|bdxl\|dbna` | Choose the resolution flavour. | proposed | `PeppolNaptrURLProvider` (Peppol Policy for use of Identifiers; U-NAPTR service name `Meta:SMP`), `BDXLURLProvider` (generic BDXL), `DBNAURLProviderSMP`. Default is the Peppol one. |
| `peppol dns wait <participant-id>` | Poll until the record resolves, for use after an SML write. | proposed | Plain polling around `dns resolve`; see the waiter convention in [CLI Conventions](CLI-Conventions). |
| `--network test\|prod` on all of the above | Select the SML zone. | proposed | `EPeppolNetwork` → `ESML`. No zone literals in the CLI's own code. |

## SML

All SML write operations require the configured client certificate — `ESML` carries a
`requiresClientCertificate` flag, which is `true` for both the test and production entries.

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol sml query participant <id>` | Is this participant registered in the SML, and against which SMP? | proposed | `peppol-sml-client`. `> TODO(verify): which SML query operations are actually available to a non-owning client — the management API is largely write-oriented, and a plain DNS lookup may be the only read path. If so, say that plainly and make this command an alias for dns resolve.` |
| `peppol sml query smp <smp-id>` | Show an SMP's registration. | proposed | `peppol-sml-client`: `ManageServiceMetadataServiceCaller`. `> TODO(verify): read support` |
| `peppol sml register-smp` | Register an SMP, with its physical address and logical address. | proposed | `ManageServiceMetadataServiceCaller`; SOAP/JAX-WS with WS-Security. Needs the client certificate. Destructive-adjacent: requires `--dry-run`/confirmation. |
| `peppol sml update-smp` / `delete-smp` | Update or delete an SMP registration. | proposed | Same caller. Deletion is high-impact — it takes every participant of that SMP off the network. Must require explicit confirmation and print the blast radius first. |
| `peppol sml register-participant <id>` | Register a participant against the configured SMP. | proposed | `ManageParticipantIdentifierServiceCaller`. Bulk form should reuse the list-based API if one exists. `> TODO(verify): whether the SML API supports batch participant registration, and any rate limits a CLI should respect` |
| `peppol sml delete-participant <id>` | Remove a participant registration. | proposed | Same caller. Confirmation required. |
| `peppol sml migrate-participant <id>` | Prepare or complete a participant migration between SMPs. | proposed | `CSMLDefault` defines `MAX_MIGRATION_CODE_LENGTH = 24` and a `MIGRATION_CODE_PATTERN` requiring a mix of character classes, so migration codes are clearly part of the API surface; `BDMSLClient` looks like the relevant caller. The CLI can also *generate* a conforming migration code. `> TODO(verify): the exact migration workflow (prepare on the old SMP, complete on the new one?) and which calls belong to which side` |
| `peppol sml smp-cert-update` | Schedule an SMP certificate rollover. | proposed | `> TODO(verify): whether BDMSLClient exposes a certificate-change operation and what its preconditions are. Listed because certificate rollover is exactly the kind of rare, error-prone operation a CLI should make safe.` |

## SMP — read

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol smp service-group <participant-id>` | List the participant's service group: every document type it declares. | proposed | `peppol-smp-client`: `SMPClientReadOnly.getServiceGroup` / `getAllDocumentTypes`. |
| `peppol smp metadata <participant-id> <doctype-id>` | Fetch the service metadata: processes, endpoints, transport profiles, certificates, activation and expiry dates. | proposed | `SMPClientReadOnly.getServiceMetadata`; `getEndpoint`, `getEndpointAt`, `isEndpointValidAt`, `getEndpointAddress`, `getEndpointCertificate`. |
| `peppol smp verify-signature <participant-id> [<doctype-id>]` | Verify the SMP response's XML signature against the SMP trust store, and report the signing certificate. | proposed | `smp-client-base`: `SMPHttpResponseHandlerSigned` (signature verification is on by default, with secure validation on) and `TrustStoreBasedX509KeySelector`, which also supports revocation checking via `ERevocationCheckMode` and a soft-fail switch. Trust store from `PeppolTrustStores.Config2025` SMP entries. |
| `peppol smp can-receive <participant-id> <doctype-id> [<process-id>]` | **The flagship command.** One question, one answer: can this participant receive this document, and if so at which endpoint URL, over which transport profile, with which certificate? Reports the failing step when the answer is no. | proposed | Composes `dns resolve` + `getServiceMetadata` + endpoint selection + certificate check. Must handle **wildcard document types** — `PeppolWildcardSelector.findPeppolDoctypeWildcardMatch` exists for exactly this and is essential for PINT correctness. Exit code 3 when not registered, 4 when registered but unable to receive. |
| `peppol smp lookup <participant-id>` | Convenience: resolve the SMP, then list everything found, in one call. | proposed | Composition of the above. |
| `--flavour peppol\|bdxr1\|bdxr2` | Query a non-Peppol-flavoured SMP. | proposed | Peppol: `SMPClientReadOnly` (`peppol-smp-client`). OASIS BDXR SMP 1.0: `BDXRClientReadOnly`; 2.0: `BDXR2ClientReadOnly` (both in `smp-client-base`). Flavour discriminator `ESMPAPIType` lives in `edelivery-commons`. |
| `--follow-redirects` | Follow SMP redirects. | proposed | `smp-client-base`: `ISMPFollowRedirectCallback`. Redirects change which SMP answers, so the output must say a redirect was followed. |
| JSON output for all of the above | | proposed | `peppol-smp-client`: `SMPJsonResponse` already renders SMP query results to JSON with stable field-name constants. Strong candidate for the `result` payload, so the CLI does not invent a second SMP JSON shape. |

## SMP — write

Requires SMP REST API credentials, and a `--dry-run` plus confirmation for everything.

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol smp create-participant <id>` | Create a service group. | proposed | `peppol-smp-client`: `SMPClient.saveServiceGroup`, authenticated with `BasicAuthClientCredentials`. |
| `peppol smp delete-participant <id>` | Delete a service group and everything under it. | proposed | `SMPClient.deleteServiceGroup`. Highest-impact command in the tool; print what will be removed and require confirmation. |
| `peppol smp set-endpoint …` | Create or update service information for a document type: process, endpoint URL, transport profile, certificate, validity window. | proposed | `SMPClient.saveServiceInformation`. |
| `peppol smp delete-endpoint …` | Remove service information. | proposed | `SMPClient.deleteServiceRegistration`. |
| `peppol smp set-redirect …` | Create an SMP redirect. | proposed | `SMPClient.saveServiceRedirect`. |
| `peppol smp export [<participant-id>]` | Export one or all participants to a file. | proposed | Built on the read side. Format decision: `> TODO(decide): reuse the SMP implementation's own import/export XML format so exports are interchangeable with the server UI, or define a CLI-native format? Reusing an existing format is far more useful, if one is specified.` |
| `peppol smp import <file>` | Bulk create/update from an export file or CSV. | proposed | Needs per-row error handling, a summary, and a documented all-or-nothing versus best-effort choice. `> TODO(decide): which one?` |
| `--flavour peppol\|bdxr1\|bdxr2` | Write to a non-Peppol-flavoured SMP. | proposed | `SMPClient`, `BDXRClient`, `BDXR2Client`. |

## Directory

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol dir search <query>` | Search the Peppol Directory by name, country, identifier or free text. | proposed | Directory URL from `EPeppolNetwork` (`https://test-directory.peppol.eu` / `https://directory.peppol.eu`, quoted from source). `> TODO(verify): the Directory's search API — endpoint paths, query parameters, response formats and paging. No Directory client class was found in peppol-commons, so this may need its own thin HTTP client.` |
| `peppol dir businesscard <participant-id>` | Fetch and display a participant's business card. | proposed | `peppol-directory-businesscard`: `PDBusinessCard`, `PDBusinessEntity`, `PDContact`, `PDName`, marshallers, and `EBusinessCardVersion` — the data model and parsing exist for v1/v2/v3. `> TODO(verify): whether the card is fetched from the participant's SMP or from the Directory, and which URL pattern applies.` |
| `peppol dir businesscard --validate <file>` | Validate a business card document locally. | proposed | Marshaller-based schema validation via `PDBusinessCardHelper`. |

## Certificates / PKI

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol cert verify <file\|url>` | Verify an AP or SMP certificate against the Peppol CA chain for the chosen network and role. | proposed | `peppol-commons`: `PeppolTrustedCA` with `peppolTestAP()`, `peppolProductionAP()`, `peppolAllAP()`, `peppolTestSMP()`, `peppolProductionSMP()`, `peppolAllSMP()`. Requires two explicit inputs: **role** (AP or SMP) and **network** (test or prod) — a certificate valid as one is not valid as the other. |
| `peppol cert verify --generation g2\|g3` | Choose the CA generation. | proposed | **Resolves the naming TODO.** Generations are named by year in `PeppolTrustStores`: `Config2018` = **G2** (JKS, `@Deprecated` since 12.3.8) and `Config2025` = **G3** (PKCS12, current). `PeppolTrustedCA` is wired to `Config2025` only, and since 12.4.2 the 2025 trust stores no longer contain the G2 CAs. There is **no G4 / "next generation" constant** in this version, so "current and next" is presently "G3 and nothing yet". Alias names in the trust stores are literally e.g. `peppol root ca - g3`. `> TODO(verify): whether a G4 generation is announced, since that determines whether this flag needs to be future-proofed now.` |
| `peppol cert verify --service-domain post-award\|pre-award\|eb2b` | Verify against the CA set for a specific service domain. | proposed | `EPeppolServiceDomain` binds per-domain CA checkers: `POST_AWARD`, `PRE_AWARD`, `ENHANCED_B2B`. |
| `peppol cert info <file>` | Print subject, issuer, serial, validity window, key algorithm and size, extensions and fingerprints. | proposed | JDK plus `ph-security` helpers. No Peppol-specific logic. |
| `peppol cert expiry <file\|url> [--warn-days N]` | Check remaining validity; exit non-zero below the threshold, so it can run as a CI/monitoring check. | proposed | This is the command most likely to be wired into monitoring — its exit code semantics must be precise. `> TODO(decide): which exit code for "expiring soon but still valid" — 0 with a warning, or 4?` |
| `peppol cert revocation <file>` | Check revocation status via OCSP, with CRL as fallback. | proposed | `ERevocationCheckMode` and the soft-fail/caching options on `TrustStoreBasedX509KeySelector`; `PeppolTrustedCA.clearRevocationCheckCache()` exists. Soft-fail versus hard-fail must be an explicit flag, never a silent default, because a soft-fail pass looks identical to a real pass. |
| `peppol cert seat-id <file>` | Extract the Seat ID from a service provider certificate. | proposed | Format verified: `PeppolIdentifierHelper.REGEX_SEAT_ID = "P[A-Z]{2}[0-9]{6}"`. `> TODO(verify): the exact certificate field the Seat ID is taken from (subject CN component?) — the regex is confirmed, the extraction location is not.` |
| `peppol cert of-endpoint <participant-id> <doctype-id>` | Fetch the certificate the SMP publishes for an endpoint and verify it in one step. | proposed | `SMPClientReadOnly.getEndpointCertificate` + `PeppolTrustedCA`. The practical everyday check. |
| `peppol keystore inspect <file>` | List entries, aliases, types, chains and validity in a keystore. | proposed | `ph-security`: `KeyStoreHelper`, `EKeyStoreType`, `TrustStoreDescriptor`. |
| `peppol keystore convert <in> <out>` | Convert between keystore types (JKS ↔ PKCS12), which is directly relevant to the G2→G3 move from JKS to PKCS12. | proposed | `KeyStoreHelper`. Passwords via prompt or environment variable only. |
| `peppol keystore csr` | Generate a key pair and a certificate signing request for a Peppol certificate application. | proposed | Needs BouncyCastle; `ph-bc` exists in ph-commons. `> TODO(verify): the exact subject DN and any required attributes for a Peppol CSR — this must come from the Peppol PKI documentation, not from a guess. Getting it wrong wastes a paid certificate application.` |
| `peppol keystore export-cert <file> --alias <a>` | Export a certificate from a keystore to PEM/DER. | proposed | `KeyStoreHelper`. |

## Endpoint diagnostics

Transport level only. **No AS4** — see [ADR-001](Decisions#adr-001-as4-out-of-scope).

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol endpoint tls <url>` | Report the negotiated TLS version and cipher suite, the offered protocol versions, the served certificate chain, SNI behaviour and hostname match. | proposed | JDK `SSLSocket`/`SSLParameters`. Flag deprecated protocol versions. `> TODO(verify): the TLS version and cipher requirements Peppol actually mandates for AP and SMP endpoints, so the command can report pass/fail rather than merely describe.` |
| `peppol endpoint http <url>` | Check reachability: status code, redirect chain, response headers, timing. | proposed | `ph-httpclient`, consistent with the rest of the ecosystem. |
| `peppol endpoint check <participant-id> <doctype-id>` | Resolve the endpoint from the SMP and run the TLS and HTTP checks against it. | proposed | Composition. Must state clearly that a pass does **not** prove an AS4 exchange would succeed. |

## Code lists

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol codelist list <kind>` | List document types, processes, participant schemes, transport profiles or SPIS use cases. | proposed | `peppol-id` generated enums, which mirror the bundled code list XMLs entry for entry: `EPredefinedDocumentTypeIdentifier`, `EPredefinedProcessIdentifier`, `EPredefinedParticipantIdentifierScheme`, `EPredefinedTransportProfileIdentifier`, `EPredefinedSPISUseCaseIdentifier`; lookups via `PredefinedDocumentTypeIdentifierManager`, `PredefinedProcessIdentifierManager`, `PeppolParticipantIdentifierSchemeManager`. Counts in code list **v9.7**, read from the bundled XMLs: document types 321, processes 109, participant schemes 105, transport profiles 5, SPIS use cases 1. |
| Entry state is three-valued, not two | Filtering must handle `active`, `deprecated` **and** `removed`. | proposed | Verified from the code list XMLs: document types 209 active / 71 deprecated / 41 removed; processes 91 / 13 / 5; participant schemes 84 / 5 / 16; transport profiles **1 active / 4 removed**. A `--state` filter is more useful than a `--deprecated` flag, and the default listing should probably show active only, with the count of hidden entries stated. `> TODO(decide): confirm the default, and confirm that "removed" should be listed at all — an operator debugging an old registration may well need to look one up.` |
| `peppol codelist list transport-profiles` | | proposed | Worth knowing when designing the output: only **one** transport profile is active in v9.7 (AS4, profile version 2.0); START, AS2 1.0, AS2 2.0 and AS4 1.0 are all `removed`. |
| `peppol codelist search <text>` | Search across kinds by ID, name or fragment. | proposed | Same enums. Purely local, so it is instant and works offline. |
| `peppol codelist show <id>` | Show one entry in full, including its deprecation state. | proposed | `ECodeListItemState` / `ICodeListItem` in `edelivery-id`. |
| `peppol codelist alias <name>` | Resolve a code list **display name** to its full identifier — so a user can type a short, memorable name instead of a 200-character document type ID. | proposed | Display names are available: `EPredefinedDocumentTypeIdentifier.getCommonName()` returns e.g. `"Virtual Company Dossier"`, and the code list XML carries them as the `name` attribute. **But see the ambiguity finding below — display names are not unique.** |
| Aliases accepted wherever a document type ID is | Any command taking a document type ID also accepts an alias, so `peppol smp can-receive 0088:123 "peppol-bis-invoice-3"` works. | proposed | Slugify the display name (lowercase, spaces and punctuation to hyphens) so it needs no shell quoting. **Verified constraint: of the 321 document type display names in v9.7, 16 are used twice** — for example `A-NZ PINT Invoice v1.0`, `JP PINT Invoice v1.0` and `PEPPOL Billing profile Invoice V1` each appear on two entries, typically a `busdox-docid-qns` and a `peppol-doctype-wildcard` variant. So an alias **must not** silently resolve to one of two candidates. Required behaviour: on ambiguity, exit 2 and list the candidates with a qualified form (e.g. `--scheme peppol-doctype-wildcard`) to disambiguate. |
| Alias resolution is always echoed | When an alias resolves, the full identifier used is printed (stderr in text mode, an explicit field in JSON). | proposed | Non-negotiable for scripting: a log line saying "checked A-NZ PINT Invoice v1.0" is not auditable, whereas one naming the resolved ID is. It also teaches users the real identifier. |
| `peppol codelist deprecated` | List every deprecated entry, optionally filtered by kind. | proposed | `isSchemeWithISO6523CodeDeprecated` and the per-entry state. |
| `peppol codelist version` | Print the bundled code list version. | proposed | Each generated enum carries its own `CODE_LIST_VERSION` constant — currently `"9.7"` — and there is **no single repo-wide version class**. The CLI should report per-kind versions, or assert at startup that they agree. |
| `peppol codelist diff <v1> <v2>` | Diff two code list versions: added, removed and newly deprecated entries. | proposed | **Design constraint, verified:** the code list XMLs are bundled in `peppol-id`'s JAR under `external/codelists/` but **no runtime class reads them** — the generated enums are the API. So one JAR exposes exactly one version, and a diff needs a second source: parse the bundled XMLs directly, download a published code list file, or load two library versions side by side. `> TODO(decide): which of the three? Parsing the bundled XML of the installed version and downloading the other is probably the least bad.` |
| `peppol codelist update` | Refresh the cached code lists without upgrading the tool. | proposed | Depends on [Open Questions](Open-Questions) #5. Needs an authoritative, versioned download location and signature verification before it can be built. |
| Offline cache | Everything above works with no network. | proposed | Free — the enums are compiled in. The cache only matters for `update` and `diff`. |
| Transport profile source | | proposed | **Two sources exist and may diverge:** the generated `EPredefinedTransportProfileIdentifier` in `peppol-id`, and the hand-maintained `ESMPTransportProfile` in `peppol-commons` (which is what the SMP code actually uses, registered through `SMPTransportProfileRegistry`). `> TODO(decide): which one does codelist list transport-profiles show? Showing both, and flagging any disagreement, is arguably the more useful diagnostic.` |

## Validation

Via a configured Phorm instance — see [ADR-003](Decisions#adr-003-document-validation-via-a-configured-phorm-instance).
All Phorm details below are verified against the `phorm` and `ddd` sources.

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol validate file <doc>` | Validate a document, letting Phorm detect the document type itself. | proposed | `POST /api/dd_and_validate` with the raw document as the request body (`Content-Type: application/xml`), the shared secret in the **`X-Token`** header, and `Accept: application/json`. |
| `peppol validate file <doc> --vesid <id>` | Validate against an explicitly chosen artefact set. | proposed | `POST /api/validate/{vesid}`. The VESID is a DVR Coordinate, `groupId:artifactId:version[:classifier]`, and the version may be a pseudo-version such as `latest`, `latest-release`, `latest-active` or `oldest` (`ph-diver` `DVRCoordinate`, plus phive's pseudo-version registrar). Example: `eu.peppol.bis3:invoice:latest-active`. |
| `peppol validate detect <doc>` | Detect syntax, Customization ID, process, sender/receiver and the derived VESID **locally**, without sending the document anywhere. | proposed | `ddd`: `DocumentDetailsDeterminator.findDocumentDetails` → `DocumentDetails` (`getSyntaxID`, `getCustomizationID`, `getProcessID`, `getVESID`, sender/receiver IDs, names, country codes), including recursive SBDH and XHE envelope unwrapping. **This is the answer to "auto-detect locally": embed `ddd` rather than calling the server.** A useful offline command in its own right, and it makes clear what would be sent before anything leaves the machine. |
| `peppol validate vesids` | List the artefact sets the configured instance offers. | proposed | `GET /api/get/vesids`, optional `include-deprecated` parameter; returns `count` and `vesids[]` with `vesid`, `deprecated`, `name`. Note this endpoint is **not** token-protected on the server (the auth check sits behind a disabled guard), so it also works as a cheap connectivity probe. |
| `peppol validate ping` | Check that the configured instance is reachable and the token is accepted. | proposed | `GET /ping` returns `pong`; `GET /status` returns JSON but is gated by a server-side switch. A token check needs a real API call. |
| `--output text` report | Human-readable report: counts by severity, then each finding with its location, rule ID and message. | proposed | Phorm returns JSON by default; XML with `Accept: application/xml` (schema `phorm-validation-result.xsd`); HTML with `Accept: text/html`. The CLI requests JSON and renders text itself. |
| `--output json` report | Machine-readable report for CI. | proposed | Phorm's JSON has top-level `success`, `mostSevereErrorLevel`, `result[]`, `documentDetails`, `ves`, `durationMS` and more. `> TODO(decide): pass Phorm's JSON through unchanged inside the result envelope, or normalise it into the CLI's own shape? Passing it through is less work and keeps Phorm's semantics, but then the CLI's JSON contract is not fully under our control.` |
| `peppol validate file --hybrid <pdf>` | Validate a hybrid (PDF-carried) document. | proposed | `POST /api/hybrid_validate` with `Content-Type: application/pdf` and an optional `country` query parameter. Lower priority than the XML path. |
| Exit code mapping | | proposed | **Needs care.** By default (`phorm.api.response.onfailure.http400 = true`) Phorm answers **HTTP 400 both for an invalid document and for an unparseable body or unresolvable VESID**, and the setting can be switched off server-side so failures come back as 200. So the CLI must map on the *response body*, not on the status code: a parsed report with findings → exit 4; a `text/plain` error body → exit 2 or 6; HTTP 403 → exit 7; HTTP ≥ 500 or a connection failure → exit 5. |
| Client implementation | | proposed | **No reusable Phorm client library exists** — verified: `com.helger:phorm` is the server WAR and there is no `phorm-client` module. The nearest existing caller to model on is `phoss-ap`'s `PhormDocumentVerifier`, which uses `ph-httpclient` and parses the response with phive's `PhiveJsonHelper.getAsValidationResultList`. `> TODO(decide): write a small client inside peppol-cli, or extract a shared phorm-client module that both peppol-cli and phoss-ap can use? The second is more work now and less duplication later.` `> TODO(verify): the groupId:artifactId of the phive module containing PhiveJsonHelper (phive-result) before depending on it.` |

## MLS

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol mls parse <file>` | Parse and pretty-print an MLS response: response code, status reason codes, referenced message, line-level detail. | proposed | `peppol-commons` `peppol-mls`: `PeppolMLSMarshaller`, `EPeppolMLSResponseCode`, `EPeppolMLSStatusReasonCode`, `CPeppolMLS`. Built on `ph-ubl21`. |
| `peppol mls validate <file>` | Validate an MLS document against its Schematron rules. | proposed | `PeppolMLSValidator` (Schematron via `ph-schematron-xslt`, `phive-api`). |
| `peppol mls generate …` | Generate an MLS response. | **proposed — discuss** | The builders exist (`PeppolMLSBuilder`, `PeppolMLSLineResponseBuilder`, `PeppolMLSLineResponseResponseBuilder`), so this is cheap to implement — which is precisely why the question is whether it *should* be. An MLS response is a statement by the receiving party about a message it processed; a CLI that emits one invites hand-crafted statuses being sent outside the AP that actually handled the message. See [Open Questions](Open-Questions) #4. |
| `peppol mlr parse <file>` | The same for Message Level Response, which is a distinct thing from MLS. | proposed | `peppol-mlr`: `PeppolMLRBuilder`, `PeppolMLRMarshaller`, `EPeppolMLRResponseCode`, `EPeppolMLRStatusReasonCode`. `> TODO(verify): the exact relationship and naming of MLS versus MLR, and whether both belong in this tool or only one.` |
| `peppol sbdh parse <file>` | Parse and display an SBDH envelope. Adjacent, and useful for the same audience. | proposed | `peppol-sbdh`: `PeppolSBDHData`, `PeppolSBDHDataReader`, `EPeppolSBDHDataError`. Would also validate the Peppol SBDH constraints. `> TODO(decide): is SBDH inspection in scope? It is not in the original feature list, but it is a small addition that integrators would use constantly.` |

## Bulk

| Command sketch | Description | Status | Notes / Libraries |
|---|---|---|---|
| `peppol bulk lookup <file.csv>` | Run any lookup command over a CSV of participants, writing one result row per input row. | proposed | `ph-csv` for reading and writing. Must include the input row's identity in every output row so results can be joined back. |
| `peppol bulk can-receive <file.csv> --doctype <id>` | The most useful bulk case: check a whole customer list against one document type. | proposed | Composition of `smp can-receive`. |
| `peppol bulk cert-expiry <file.csv>` | Check certificate expiry across many participants — the natural monitoring job. | proposed | Composition. |
| `--parallel <n>` | Run lookups concurrently. | proposed | Needs a sane default and a documented politeness limit; hammering SMPs from a CLI is antisocial. `> TODO(decide): default parallelism, and whether to rate-limit per SMP host rather than globally.` |
| `--continue-on-error` | Keep going after a failed row and report a summary. | proposed | Should be the default for bulk; the exit code then reflects whether *any* row failed. `> TODO(decide): confirm.` |
| Output | | proposed | CSV output for spreadsheets, JSON Lines for pipelines. `> TODO(decide): is JSON Lines acceptable given that --output json is otherwise defined as a single JSON document? A per-row stream is genuinely better for large bulk runs.` |
