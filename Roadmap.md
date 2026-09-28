# Roadmap

**Status: draft.** The milestone contents are a proposal for discussion, not a commitment. No dates are given
on purpose — the ordering is the useful part, and it is driven by dependencies, not by calendar.

## Ordering principle

Read-only before write, local before remote, and the config plus output plumbing first — because every later
command depends on it and retrofitting a stable JSON envelope is painful.

## M1 — Useful read-only core

The smallest set that makes the tool worth installing. Everything here is read-only, so a mistake cannot damage
the network.

| Item | Notes |
|------|-------|
| Project skeleton | Maven build, picocli command tree, fat JAR, distribution archive. |
| [Configuration](Configuration) | File discovery, network profiles, environment overrides, `peppol config show`. |
| Output plumbing | `text` and `json` renderers, the stable JSON envelope, exit code mapping, stdout/stderr split. |
| Identifiers | `peppol id validate`, `peppol id inspect`. |
| DNS / Discovery | `peppol dns hash`, `peppol dns resolve` with the step-by-step chain. |
| SMP read | `peppol smp service-group`, `peppol smp metadata`, `peppol smp verify-signature`, `peppol smp can-receive`. |
| Code lists | `peppol codelist list`, `peppol codelist search`, offline bundled data. |
| Shell completion | Generated scripts shipped in the archive. |

**M1 is done when** `peppol smp can-receive` gives a correct answer with a correct exit code for a real
participant on both networks, and its JSON output is documented.

## M2 — Diagnostics and trust

Turns the tool from a lookup client into a diagnostic one. The theme is *why does it not work*.

| Item | Notes |
|------|-------|
| Certificates / PKI | `peppol cert verify`, `peppol cert info`, expiry and revocation checking, Seat ID extraction. |
| Keystore helpers | Inspection, P12 conversion, CSR generation. |
| Directory | `peppol dir search`, `peppol dir businesscard`. |
| Endpoint diagnostics | `peppol endpoint tls`, `peppol endpoint http`. No AS4. |
| Phorm validation | `peppol validate file` against a configured instance, with local document type auto-detection. |
| Code list diff | `peppol codelist diff`, deprecation flagging. |

**M2 is done when** a failing exchange can be diagnosed end to end — registration, metadata, certificate
trust, TLS, reachability — from one tool.

## M3 — Write operations

First point at which the tool can change state, so it comes last among the core areas and needs the
confirmation and dry-run conventions settled before it starts.

| Item | Notes |
|------|-------|
| SMP write | Create, update and delete participants and endpoints via the SMP REST API. |
| SML write | Register and delete SMPs and participants. |
| Bulk | `peppol bulk lookup` over a CSV, plus SMP bulk import and export. |
| Safety rails | `--dry-run`, and an explicit confirmation or `--yes` for every destructive action. `> TODO(decide): make --dry-run the default for write commands?` |

**M3 is done when** an SMP operator can do their routine participant maintenance without the web UI.

## Later

Deliberately unscheduled; each needs its own decision first.

| Item | Blocked on |
|------|-----------|
| MLS generation | Whether generating (as opposed to parsing) belongs in this tool — [Open Questions](Open-Questions) #4. Parsing itself is a candidate for M2/M3 once the area is agreed. |
| GraalVM native image | [Open Questions](Open-Questions) #1. |
| Package manager distribution | Homebrew, Scoop, distro packages — depends on the packaging outcome in [Architecture](Architecture). |
