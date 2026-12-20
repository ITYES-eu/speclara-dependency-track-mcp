<a href="https://speclara.com/integrations/dependency-track-mcp-server"><img src="./assets/speclara.svg" width="68" height="68" alt="Speclara"></a>

# Speclara MCP server for Dependency-Track

Use your AI assistant to explore projects, components and findings in a dedicated Dependency-Track test instance. The server runs locally and connects your MCP client to the instance you configure.

[MCPB on GitHub](https://github.com/ITYES-eu/speclara-dependency-track-mcp/releases/tag/v2026.12.10-rc2) · [Manual ZIP](https://speclara.com/downloads) · [Official MCP Registry (JSON)](https://registry.modelcontextprotocol.io/v0.1/servers/com.speclara%2Fdependency-track/versions/2026.12.10-rc2) · [Known limitations](KNOWN-LIMITATIONS.md) · [Licensing](#licensing-and-support)

> **Full Sandbox permits writes.** The server can perform operations allowed by your API key without an additional confirmation for each call. Use an isolated test instance, synthetic data and a dedicated read-only key for the examples below.

## Release at a glance

| | |
| --- | --- |
| Signed release candidate | `2026.12.10-rc2` |
| Target | Dependency-Track 5.1.1 |
| Interface | 250 MCP tools generated from the API contracts |
| Manual ZIP | [Download and verify](https://speclara.com/downloads) · [Release manifest](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/release-manifest.json) · [Manifest signature](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/release-manifest.json.minisig) |

The tool count describes the generated interface. See [test coverage](release/2026.12.10-rc2/QUALIFICATION.md) for the workflows exercised in RC2.

## Choose one installation method

Both packages run locally. Verify the signature for the file you download before installing it.

- **MCPB** — For a client that supports MCP bundles, stdio and secure credential storage, open the [GitHub release](https://github.com/ITYES-eu/speclara-dependency-track-mcp/releases/tag/v2026.12.10-rc2). Download the `.mcpb`, `.mcpb.sha256` and `.mcpb.minisig` files. Follow the release instructions to check the SHA-256 digest and detached Minisign signature, then import the bundle. This is the package listed as `com.speclara/dependency-track` in the MCP Registry.
- **Manual ZIP** — Download the archive, release manifest and both signatures from [Speclara](https://speclara.com/downloads). [Verify the archive and manifest](https://speclara.com/security), then follow the [manual installation guide](INSTALL.md).

## First read-only session

Connect one installation to your isolated test instance using a read-only API key. Try the questions below with fictitious projects and compare the answers with the Dependency-Track interface.

**Check the connection**

> List the first five projects. Show each project’s name and version. If a version is missing, mark it as unknown.

**Prepare a release review**

> For the first project, list its components and summarise the findings by severity. Include the project version and flag any incomplete results. Leave all records unchanged.

A prompt alone cannot enforce read-only access. Review the API key permissions before connecting. Keep credentials, private SBOMs and customer data out of public issues.

## Release documents

The following files are reproduced unchanged from the signed RC2 archive.

- [Installation and runtime contract](release/2026.12.10-rc2/INSTALL-ITYES.md)
- [Scope of the RC2 tests](release/2026.12.10-rc2/QUALIFICATION.md)
- [Distribution notice and third-party attribution](release/2026.12.10-rc2/DISTRIBUTION-NOTICE.md)
- [PolyForm Noncommercial 1.0.0](release/2026.12.10-rc2/LICENSE.txt) · [Apache License 2.0 for the upstream API snapshots](release/2026.12.10-rc2/LICENSE-APACHE-2.0.txt)

## Licensing and support

ITYES-authored software in the distribution is licensed under [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Third-party materials retain their own licences. For commercial use beyond those permissions, [request a separate written licence from ITYES](mailto:contact@ityes.eu?subject=Dependency-Track%20MCP%20commercial%20licence).

For setup help, include the release, MCP client and a sanitised description of the problem. [Contact ITYES](mailto:contact@ityes.eu?subject=Dependency-Track%20MCP%20support) · [Report a security concern privately](./SECURITY.md)

Developed by [ITYES IT FACTORY S.R.L.](https://ityes.eu/speclara) · Independent integration for Dependency-Track.
