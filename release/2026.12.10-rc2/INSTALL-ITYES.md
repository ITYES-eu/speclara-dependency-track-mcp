# Speclara Dependency-Track Full Sandbox — 2026.12.10-rc2

Release candidate for Dependency-Track 5.1.1. The profile includes 250 tools and can exercise writes allowed by the caller's API key in a dedicated sandbox. This profile requires supporting credentials supplied locally.

## Verify and install a signed release

Before installation, verify the ZIP and its manifest separately using Minisign and a previously authenticated ITYES public key. Compare the ZIP SHA-256, version and member hashes against the signed manifest. Keep the two detached signatures beside the ZIP and manifest.

Extract a verified release to a new directory. Its Node support range is 22.6–22.x or 24.x. Run `npm ci --ignore-scripts` and copy `.env.example` to `.env`. Set `API_BASE_URL` to the Dependency-Track origin and keep `MCPFORGE_ENVIRONMENT=sandbox`. Supply `API_TOKEN` locally. Run `npm run verify`, then use the included host configuration and inspect the tool inventory. To roll back, restore the separately verified RC1 installation and its host configuration. Retain the RC1 signatures and manifest. Verification uses read-only controls and does not require repeating an import.

## Upstream diagnostics in MCP clients

D01 failures keep the existing first error message and structured MCP metadata. A second text block contains the versioned cause, phase, delivery state and HTTP status when available. For example, a blocked redirect reports `cause=redirect_denied` and `delivery=response_received`. A refused TCP connection reports `cause=connection_refused` and `delivery=unknown`. Integrations that read only the first content block still receive the legacy message.

`response_received` establishes receipt of an HTTP response. Upstream execution or commitment requires its own evidence. The runtime still blocks redirects and does not retry the request automatically.

## Consumer contract

Use `openapi_v1_runtime_5_1_1_upload_bom` for multipart upload:

```json
{
  "purpose": "Import a BOM into a verified existing project version",
  "body": {
    "project": "00000000-0000-4000-8000-000000000001",
    "autoCreate": false,
    "bom": {
      "data_base64": "<Base64 file content>",
      "filename": "sbom.cdx.json",
      "content_type": "application/json"
    }
  }
}
```

Replace the example UUID and content. For a BOM, Dependency-Track accepts an existing project UUID or the documented projectName/projectVersion pair. The generated schema exposes the fields declared by upstream. The upstream implementation validates a missing file and project selection. The VEX POST advertises a scalar `vex` part in 5.1.1. Multipart limits are 4 MiB of content per part, 8 MiB of total part content and 64 parts. The separate JSON PUT cap is 1 MiB for the serialized body, including Base64.

Upstream errors on the governed runtime carry `_meta["speclara.io/upstream-failure"]`. The version 1 object records `cause`, `phase`, `delivery` and optional `http_status`. Connection-refused, DNS, TLS, reset, timeout and unclassified network failures can have unknown delivery. `response_received` means a response was observed. It does not establish effects of a write. Redirects are denied. After an ambiguous write, read the current state before retrying.

In Dependency-Track 5.1.1, the user self-permissions route can return 401 for a team API key. Use `GET /api/v1/team/self` for team identity. The shared upstream project model requires UUID and last-import timestamp for creation through the generated client. Native creation can accept truthful minimal input. Avoid supplying invented UUIDs or timestamps.

The default call guard is 32 tool calls per 60 seconds. Spacing analysis reads by at least 2.1 s worked in the retained qualification. Findings depend on analyzer eligibility, feed scope, package identity and counting semantics. A zero policy-violation count alone cannot establish license compliance.
