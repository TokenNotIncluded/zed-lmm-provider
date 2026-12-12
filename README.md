# LMM for Zed

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1432875927.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872198413&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

Model discovery and cached metadata: [Dynamic OAuth catalog](DYNAMIC_CATALOG.md). The account catalog determines availability; server metadata takes priority over public references.

<img src="./assets/icon.svg" alt="LMM for Zed" width="128" height="128" />

**0.1.5 is a preview release.** Browser login requires the LMM server to register `lmm-zed` and advertise it in authorization-server metadata as `lmm_client_ids_supported`. Before opening a browser, the bridge verifies that registration along with the issuer, endpoints, S256 PKCE, and resource metadata. An older server receives a clear Zed-specific update message; the bridge never substitutes another client's identity. Packaging and local tests do not establish live production login or model access.

Use your LMM OAuth account in Zed's native AI model selector, with account-scoped models and automatic token refresh. No LMM API key is needed.

Zed's extension API currently cannot register an AI model provider. This package runs a local authenticated OpenAI-compatible bridge and configures Zed's built-in provider support. Install the built package from GitHub Releases using npm. The command below selects the current release explicitly.

The package includes the editable LMM for Zed mark in `assets/icon.svg` and its PNG export in `assets/icon.png`. Zed currently uses a fixed generic icon for [OpenAI-compatible providers](https://github.com/zed-industries/zed/blob/main/crates/language_models/src/provider/open_ai_compatible.rs); provider settings do not support a custom logo in the model picker.

## Quick start

Requires Node.js 22.19+ and the `zed` command in PATH.

```sh
npm install -g https://github.com/TokenNotIncluded/zed-lmm-provider/releases/download/v0.1.5/tokennotincluded-zed-lmm-provider-0.1.5.tgz
lmm-zed login
# Quit all existing Zed windows first.
lmm-zed start
```

Login opens LMM in your browser. Approve the groups you want to use. `start` loads that account's catalog, adds the LMM provider to Zed's user settings, and launches Zed with a randomly generated local bridge key. Select an LMM model in Zed's AI model selector. Keep the bridge terminal running while using it; Ctrl+C stops the bridge.

`start` preserves unrelated settings and JSONC comments, saves a timestamped backup before changes, and refreshes the managed LMM model metadata from the current catalog and cached public reference. Use `--models` for explicit model limits/capabilities. A running Zed instance may ignore new environment variables, so quit it before starting.

Catalog protocol changes take effect even when you preserve custom tool/image settings. If your saved context limit is smaller than the default output allowance, the new default output is capped to that context. An explicitly saved invalid limit stops configuration before the settings file changes.

The generated provider uses only OpenAI Chat Completions or Responses models advertised by your account. Anthropic-only models are omitted. The bridge supports text, tools and images when enabled in model settings, but this release has not been verified inside a real Zed session or against live billed LMM inference.

## Model limits and capabilities

Automatic setup uses the current LMM catalog and enriches missing fields from [models.dev](https://models.dev/api.json?type=all), downloaded and cached automatically. Matching tolerates case, punctuation and provider prefixes; it does not change authorized wire IDs. Server limits and capabilities take priority. The default working context uses half the known maximum, rounded down and constrained by the input limit. Explicit model context overrides remain available. Advertised gateway output caps apply to generated settings and bridge requests. Tools and images are enabled when metadata declares support. Unknown compatible models remain visible with labeled **32,768 context / 4,096 output compatibility estimates** and unverified capabilities disabled. Parallel tool calls remain disabled unless explicitly configured.

Optional verified overrides:

```sh
lmm-zed catalog
lmm-zed start --models models.json
```

`models.json` is an array. Use the exact catalog ID (it identifies both group and model):

```json
[
  {
    "id": "COPY_EXACT_ID_FROM_CATALOG",
    "max_tokens": 128000,
    "max_output_tokens": 8192,
    "capabilities": {
      "tools": true,
      "images": false,
      "parallel_tool_calls": false
    }
  }
]
```

Explicit `--models` replaces LMM model metadata with your overrides. Models without the required OpenAI protocol are rejected. Responses-only models are configured with `chat_completions: false`.

## Commands and storage

- `login`: OAuth authorization code flow, PKCE S256, verified issuer and loopback callback.
- `catalog`: inspect the current account's models, group IDs and advertised protocols.
- `settings`: print the generated settings fragment without changing Zed.
- `configure`: update and back up Zed settings without starting the bridge.
- `start`: configure Zed, start the bridge and launch `zed`.
- `logout`: revoke the OAuth token family and remove the local credential file. Revocation failure leaves local credentials available for another attempt.

Options: `--port 7391`, `--issuer https://api.lmm.best`, `--data-dir PATH`, `--settings PATH`, `--models FILE`. The issuer must be a trusted HTTPS origin. Default settings path is `$XDG_CONFIG_HOME/zed/settings.json` (or `~/.config/zed/settings.json`); Windows uses `%APPDATA%/zed/settings.json`.

OAuth credentials are stored in `$XDG_STATE_HOME/lmm-zed/oauth.json` (or `~/.local/state/lmm-zed/oauth.json`) with 0600 permissions inside a 0700 directory. This is private local file storage, not an OS keychain. Rotating refresh tokens are fenced by a durable journal before exchange; ambiguous refresh failures require another login rather than replaying a consumed token.

The bridge binds only `127.0.0.1`, requires a random local Bearer key, verifies Host, and refuses browser Origin requests. The local key is passed through `LMM_API_KEY` only to the launched Zed process; the LMM OAuth token is never written into Zed settings. Requests use the catalog's upstream model and `X-LMM-Group`, and inference is never automatically retried. Invalid UTF-8 JSON is rejected before accessing a credential or dispatching inference. Local processes with your user permissions can inspect local files/process environments.

## Development

```sh
npm ci
npm run typecheck
npm test
npm run build
npm run pack:check
npm pack --ignore-scripts
```

## Platform references

- [Zed extension features](https://zed.dev/docs/extensions/developing-extensions)
- [Zed extension API source](https://github.com/zed-industries/zed/blob/main/crates/extension_api/src/extension_api.rs)
- [Zed OpenAI-compatible providers and generated API-key environment variables](https://zed.dev/docs/ai/use-api-access#openai-compatible-endpoints)
