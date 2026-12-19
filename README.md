# OpenPlugins Marketplace

The first-party marketplace for OpenCode plugins from
[openplugins-io](https://github.com/openplugins-io).

## Install the marketplace plugin

```sh
opencode plugin add github:openplugins-io/opencode-marketplace
```

Then open **Settings → Marketplace** in OpenCode Desktop. The
`openplugins-io/marketplace` source is added by default and lists the plugins
below.

## Plugins in this marketplace

| Plugin | Install |
| --- | --- |
| Autocompact | `opencode plugin add github:openplugins-io/opencode-autocompact` |
| Claude Memory | `opencode plugin add github:openplugins-io/opencode-claude-memory` |
| Computer Use | `opencode plugin add github:openplugins-io/opencode-computer-use` |
| iOS Simulator | `opencode plugin add github:openplugins-io/opencode-ios-simulator` |
| OpenCode Go Usage | `opencode plugin add github:openplugins-io/opencode-go-usage` |
| Discord Presence | `opencode plugin add github:openplugins-io/opencode-discord-status` |
| HTB MCP | `opencode plugin add github:openplugins-io/htb-mcp` |
| OpenPlugins Marketplace | `opencode plugin add github:openplugins-io/opencode-marketplace` |

You can also install any listed `source` directly with `opencode plugin add`.
Plugins run with your user privileges; review a plugin before installing it.

## Add another marketplace

A marketplace is any repository (or HTTPS URL, or local directory) containing
`.opencode-marketplace/marketplace.json`. In the marketplace plugin's
**Sources** tab, add one of:

- GitHub shorthand: `owner/repo`
- Direct HTTPS URL to a `marketplace.json`: `https://example.com/plugins/marketplace.json`
- Local directory path: `~/my-marketplace`

Adding a source only fetches metadata. Nothing installs until you confirm it.

## Publish your own marketplace

1. Create a repository containing `.opencode-marketplace/marketplace.json`.
2. Add one entry per OpenCode plugin. `source` is passed verbatim to
   `opencode plugin add` (npm package spec or Git spec); use `manualInstallUrl`
   instead when a plugin needs manual setup.
3. Validate against [`.opencode-marketplace/schema.json`](.opencode-marketplace/schema.json):

   ```sh
   npx --yes ajv-cli@5 validate --spec=draft2020 \
     -s .opencode-marketplace/schema.json \
     -d .opencode-marketplace/marketplace.json
   ```

4. Push the repository. Users add `owner/repo` (or a direct URL to the raw
   `marketplace.json`) in **Settings → Marketplace → Sources**.

### Manifest reference

Required top-level fields:

| Field | Type | Notes |
| --- | --- | --- |
| `schemaVersion` | number | Must be `1` |
| `name` | string | Marketplace identifier (`^[a-z0-9][a-z0-9._-]*$`); unique across a user's added sources |
| `owner` | object | `{ "name": "Your Name", "url": "https://..." }` — `name` required |
| `plugins` | array | Up to 500 entries |

Optional top-level fields: `displayName`, `description`, `homepage` (HTTPS).

Plugin entry:

- Required: `name` (`^[a-z0-9][a-z0-9._-]*$`, unique within the marketplace)
- Exactly one of: `source` (string passed to `opencode plugin add`) or
  `manualInstallUrl` (HTTPS URL)
- Optional: `displayName`, `description`, `version`, `author`, `category`,
  `tags` (string array), `capabilities` (unique array of capability ids such as
  `server-write` or `network`), `configuration` (post-install configuration
  fields; see below), `homepage`, `repository`, `icon`, `screenshots` (array of
  HTTPS URLs). `capabilities` populates the pre-install confirmation dialog;
  OpenCode still verifies the installed package's `plugin.toml` before enabling
  it.
- `configuration`: optional object with `fields` (1–20). Each field has `name`
  (env-style identifier), `label`, optional `description`, `type`
  (`secret` or `text`), and optional `required` (default `false`). The
  Marketplace prompts for these fields after install and keeps a Configure
  button. The plugin must expose a configuration RPC with the same id as its
  plugin entry `name`; see the
  [Marketplace plugin configuration docs](https://github.com/openplugins-io/opencode-marketplace#plugin-configuration).

HTB MCP declares `HTB_TOKEN` (required) and `HTB_SESSION_COOKIE` (optional), so
its token can be entered from the Marketplace after install.

Manifests are capped at 1 MiB; unknown fields are ignored for forward
compatibility; invalid entries are skipped with a warning while valid entries
still load.

Example:

```json
{
  "schemaVersion": 1,
  "name": "acme-plugins",
  "displayName": "Acme Plugins",
  "owner": { "name": "Acme", "url": "https://github.com/acme" },
  "plugins": [
    {
      "name": "acme-formatter",
      "displayName": "Acme Formatter",
      "description": "Formats things the Acme way.",
      "source": "github:acme/opencode-acme-formatter",
      "tags": ["formatting"],
      "capabilities": ["network"],
      "repository": "https://github.com/acme/opencode-acme-formatter"
    }
  ]
}
```
