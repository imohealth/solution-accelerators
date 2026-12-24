# IMO Health MCP Server — Documentation

Public documentation for the IMO Health Model Context Protocol (MCP) server. This page is intended for end users connecting the server to an AI assistant, and for IT administrators evaluating the server for approval.

> **Note for reviewers:** Sections marked `[CONFIRM WITH IMO]` must be verified and completed by IMO Health before this document is published. Do not treat placeholder text as an authoritative statement.

---

## Overview

The IMO Health MCP server exposes clinical terminology tools through the [Model Context Protocol (MCP)](https://modelcontextprotocol.io), a standard interface that lets AI assistants call external tools. It connects AI workflows to IMO Health's clinically validated terminology database — the same intelligence used across health systems nationwide to standardize problems, procedures, and codes.

The server is **read-only**: it returns clinical terminology, codes, and relationships. It does not write to any system of record, submit claims, or order prescriptions.

---

## Capabilities

| Capability | Description |
|---|---|
| **Normalize** | Normalize free-text medical terms across Problem, Procedure, Medication, and Lab domains to standardized concepts. |
| **Search** | Search clinical concepts by free text or by code. |
| **Map** | Cross-map between ICD-10-CM, SNOMED CT, CPT, RxNorm, HCPCS, LOINC, and additional code systems. |
| **Navigate the Knowledge Graph** | Traverse hierarchies, refinements, and cross-domain relationships in IMO Health's Knowledge Graph. |
| **Extract** | Extract clinical entities from free-text notes, such as discharge summaries and progress notes. |
| **Categorize** | Categorize problem lists by disease category. |
| **Diagnosis specificity** | Find the most specific ICD-10 code supported by the documentation using diagnosis specificity refinements. |

### Supported domains
Problem, Procedure, Medication, Lab.

### Supported code systems
ICD-10-CM, SNOMED CT, CPT, RxNorm, HCPCS, LOINC, IMO terminologies, and more.

---

## Connection details

| Item | Value |
|---|---|
| MCP server URL | `https://api.imohealth.com/mcp` |
| Transport | Model Context Protocol over HTTPS |
| Authentication | OAuth 2.0 |
| Access model | Read-only |

Clients that support MCP (for example Claude, Claude Code, OpenAI Codex, Microsoft Copilot Studio, and Databricks-built agents) connect to the server URL above and authenticate via OAuth.

---

## Authentication & authorization

The server uses **OAuth 2.0**. Credentials are issued by IMO Health as a **Client ID** and **Client Secret**.

- Token endpoint: `[CONFIRM WITH IMO]`
- Identity provider: Auth0 `[CONFIRM WITH IMO]`
- Grant type(s): `[CONFIRM WITH IMO: e.g. client credentials / authorization code]`
- Scopes requested (least privilege): `normalize`, `search`, `knowledgegraph.read` `[CONFIRM WITH IMO: full scope list and descriptions]`

Credentials are supplied to the client at runtime (for example via environment variables) and are **not** committed to source control. The server grants only the scopes associated with the issued credentials.

To obtain credentials, see [Getting access](#getting-access--pricing).

---

## Data handling & privacy

> This section drives approval decisions. IMO Health must confirm each statement.

- **What is sent to the server:** The text or codes a user asks to normalize, search, map, or extract from. This content *may* include clinical text. Callers are responsible for ensuring any text they submit complies with their own privacy obligations. `[CONFIRM WITH IMO]`
- **Protected Health Information (PHI):** `[CONFIRM WITH IMO: Does the service permit PHI? Is a Business Associate Agreement (BAA) available/required?]`
- **Data storage & retention:** `[CONFIRM WITH IMO: Are request payloads logged or retained? For how long? For what purpose?]`
- **Data use:** `[CONFIRM WITH IMO: Is submitted content used only to service the request, or also for model training/analytics?]`
- **Data residency:** `[CONFIRM WITH IMO: hosting region(s)]`
- **Subprocessors:** `[CONFIRM WITH IMO]`
- **Privacy policy:** https://www.imohealth.com/privacy-policy

---

## Security

- All traffic is served over **HTTPS/TLS**. `[CONFIRM WITH IMO: minimum TLS version]`
- Authentication via **OAuth 2.0**; no long-lived static API keys in requests.
- **Read-only** access — the server cannot modify EHRs, submit claims, or place orders.
- **Least-privilege scopes** — credentials carry only the scopes needed for the granted capabilities.
- Certifications / attestations: `[CONFIRM WITH IMO: e.g. SOC 2 Type II, HITRUST, ISO 27001 — list only those actually held]`

---

## Rate limits & availability

- Requests are rate limited. When a limit is exceeded the server returns **HTTP 429 (Too Many Requests)**; clients should honor the `Retry-After` response header and back off. `[CONFIRM WITH IMO: specific limits/tiers]`
- Service availability / SLA: `[CONFIRM WITH IMO]`
- Status page: `[CONFIRM WITH IMO, if available]`

---

## What this server does **not** do

To support safe deployment, the server intentionally excludes the following:

- It does **not** write to or modify electronic health records (EHRs).
- It does **not** submit insurance claims or perform billing workflows.
- It does **not** order prescriptions or interact with pharmacies.
- It does **not** provide diagnosis or treatment advice; it returns terminology and codes.

Available tools and data depend on the connected credentials and account permissions.

---

## Getting access & pricing

Access requires IMO Health credentials (Client ID and Client Secret).

- **Request credentials and technical guidance:** https://www.imohealth.com/contact-us/
- Pricing / licensing: `[CONFIRM WITH IMO]`

---

## Support

- Support: https://www.imohealth.com/contact-us/
- Email: support@imohealth.com

---

## Resources

- IMO Health: https://www.imohealth.com
- Developer portal: https://developer.imohealth.com `[CONFIRM link is live and public]`
- Solution accelerators (integration examples): https://github.com/imohealth/solution-accelerators
- Model Context Protocol: https://modelcontextprotocol.io

---