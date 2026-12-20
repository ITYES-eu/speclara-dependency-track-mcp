# Known limitations

**Speclara Dependency-Track Full Sandbox · 2026.12.10-rc2**

## Scope of verification

- The target is Dependency-Track 5.1.1. The server exposes 250 generated MCP tools. Only selected workflows were exercised. Production use requires a separate assessment.
- The final signed package was tested with Codex CLI 0.163.0, Claude Code 2.1.337 and Hermes Agent v1.0.0 for paginated synthetic reads and selected error cases. Earlier RC2 checks included authenticated sandbox reads with Codex and Claude. Live sandbox reads with Hermes remain unverified.
- Eleven SBOM files were transferred to a synthetic receiver to check filenames and content. This exercise did not import the files into a live Dependency-Track instance.

## Runtime behaviour

| Situation | What to check |
| --- | --- |
| A team key receives HTTP 401 on the user permissions route | Use `GET /api/v1/team/self` to check team identity. |
| Project creation requests a UUID and last import date | The generated schema requires `uuid` and `lastBomImport`. Avoid fabricated values. Use an existing project version for the documented BOM example. |
| An upload exceeds the size limit | Multipart accepts up to 4 MiB per part, 8 MiB total part content and 64 parts. The separate JSON PUT limit is 1 MiB including Base64. |
| Calls are throttled | The default guard allows 32 calls per 60 seconds. Leave at least 2.1 seconds between analysis calls. |
| A write times out or returns an unclear result | Check the upstream state before retrying. An HTTP response alone does not establish that a change was committed. Redirects are blocked. |
| Findings differ between runs | Check analyzer eligibility, component identity, feed coverage and synchronization. Zero policy violations alone cannot establish licence compliance. |

**Earlier release:** In RC1 a VEX export retained triage state but omitted the investigation comment. This is a historical observation. The RC2 transport tests do not establish whether that behaviour changed.

[Qualification scope](release/2026.12.10-rc2/QUALIFICATION.md) · [Release notes](https://speclara.com/downloads) · [Security contact](SECURITY.md)
