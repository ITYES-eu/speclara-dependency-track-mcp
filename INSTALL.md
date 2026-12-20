# Install Speclara for Dependency-Track

**Release 2026.12.10-rc2 · Dependency-Track 5.1.1 · Full Sandbox**

Use a dedicated test instance and a team key with read-only permissions. Full Sandbox permits writes allowed by that key without additional per-call confirmation. Use fictitious data for the first session.

## 1. Obtain and verify the release

Download the [ZIP](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/speclara-dependency-track-full-sandbox-2026.12.10-rc2.zip), [ZIP signature](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/speclara-dependency-track-full-sandbox-2026.12.10-rc2.zip.minisig), [manifest](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/release-manifest.json) and [manifest signature](https://speclara.com/downloads/dependency-track/2026.12.10-rc2/release-manifest.json.minisig) into a new folder.

Follow the [ITYES verification guide](https://speclara.com/security). Authenticate the signing key through a trusted channel on first use. With Minisign installed and your verified key saved locally as `ityes.pub`, run both checks from the download folder.

```sh
minisign -Vm release-manifest.json -p ityes.pub
minisign -Vm speclara-dependency-track-full-sandbox-2026.12.10-rc2.zip -p ityes.pub
```

Stop if either verification fails. Check the release identifier and ZIP SHA-256 against the signed manifest. Extract into a fresh permanent directory and compare the extracted file hashes with the manifest before modifying anything.

## 2. Configure the local server

Use Node.js 22.6–22.x or 24.x. In the newly extracted `speclara-openapi-contract-set` directory, run the following in a POSIX shell.

```sh
node --version
npm ci --ignore-scripts
cp -n .env.example .env
```

Set these values in the private local `.env` file.

| Variable | Value |
| --- | --- |
| `API_BASE_URL` | Origin of the dedicated Dependency-Track instance |
| `API_TOKEN` | Team API key for the test instance |
| `MCPFORGE_ENVIRONMENT` | Keep `sandbox` |

Keep credentials out of Git and chat. Run `npm run verify` in the installation directory. Resolve any errors before configuring a client.

## 3. Connect one client

**Codex CLI** — Use the entry in the package’s `host-configs/codex.toml`. Set absolute paths for `command` and `cwd`. Preserve existing settings and check registration with `codex mcp list`.

**Claude Code or Hermes Agent** — Save this POSIX launcher outside the installation as `speclara-rc2`. Replace both example paths, then make the launcher executable with `chmod +x speclara-rc2`.

```sh
#!/bin/sh
set -eu
cd "/absolute/path/to/verified/speclara-openapi-contract-set"
exec "/absolute/path/to/node" --env-file=.env --experimental-strip-types bootstrap.mjs
```

For Claude Code, run from the project that needs the integration.

```sh
claude mcp add --transport stdio --scope local speclara-rc2 -- /absolute/path/to/speclara-rc2
claude mcp list
```

For Hermes Agent, merge the entry below into the existing `mcp_servers` section of `config.yaml`. Paths must resolve inside the container if Hermes runs in one.

```yaml
mcp_servers:
  speclara_rc2:
    command: "/absolute/path/to/speclara-rc2"
    args: []
```

Check the connection with `hermes mcp test speclara_rc2`. See [client test boundaries](KNOWN-LIMITATIONS.md) before interpreting the result.

## 4. Check the connection

Try the [first read-only session](README.md#first-read-only-session). To switch releases, retain the previous verified installation and host configuration. Install and verify each release separately before switching the host path.

[Original installation notes and BOM example](release/2026.12.10-rc2/INSTALL-ITYES.md) · [Official downloads](https://speclara.com/downloads)
