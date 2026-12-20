<a href="https://speclara.com/integrations/dependency-track-mcp-server"><img src="./assets/speclara.svg" width="68" height="68" alt="Speclara"></a>

# Speclara MCP server for Dependency-Track

Use your AI assistant to explore projects, components and findings in a dedicated Dependency-Track test instance. The server runs locally and connects your MCP client to the instance you configure.

[Download RC2](https://speclara.com/downloads) · [Installation](INSTALL.md) · [Known limitations](KNOWN-LIMITATIONS.md) · [Licensing](#licensing-and-support)

> **Full Sandbox permits writes.** The server can perform operations allowed by your API key without an additional confirmation for each call. Use an isolated test instance, synthetic data and a dedicated read-only key for the examples below.

## Release at a glance

| | |
| --- | --- |
| Signed release candidate | `2026.12.10-rc2` |
| Target | Dependency-Track 5.1.1 |
| Interface | 250 MCP tools generated from the API contracts |
| Distribution | [Official package](https://speclara.com/downloads) · [Release manifest](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/release-manifest.json) · [Manifest signature](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/release-manifest.json.minisig) |

This repository contains documentation. ITYES distributes the signed software through Speclara. The tool count describes the generated interface. Test coverage and known limitations are documented on the [download page](https://speclara.com/downloads).

## First read-only session

1. Download the package and its signature. Verify the archive and manifest using the [ITYES verification instructions](https://speclara.com/security) before running any code.
2. Follow the installation guide for the selected release. Configure your MCP client with the test instance and supply credentials through your local configuration.
3. Try the questions below with fictitious projects. Compare the answers with the Dependency-Track interface.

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
