<div align="center">

<img src="assets/trae.svg" alt="Trae" width="56" />

# Magpie Agent for Trae CN

Use Magpie models and routing groups right from the Trae CN model picker.

This repository is based on [lmy414/magpie-agent-trae](https://github.com/lmy414/magpie-agent-trae) (MIT). It fixes first-time import and `invalid ak` errors on newer Trae CN builds on macOS.

[中文](README.md) | [English](README.en.md)

[![CI](https://img.shields.io/github/actions/workflow/status/xuanyi883-sudo/magpie-agent-trae/ci.yml?branch=main&label=CI)](https://github.com/xuanyi883-sudo/magpie-agent-trae/actions/workflows/ci.yml)
[![Node](https://img.shields.io/badge/Node-%3E%3D20-339933)](package.json)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-0078D4)](#compatibility-and-credential-verification)
[![License](https://img.shields.io/github/license/xuanyi883-sudo/magpie-agent-trae)](LICENSE)

[Overview](#overview) · [Differences from upstream](#differences-from-upstream) · [Compatibility](#compatibility-and-credential-verification) · [Install and use](#install-and-use) · [How it works](#how-it-works) · [Configuration](#configuration-and-environment-variables) · [CLI](#cli-reference) · [Diagnostics](#diagnostics-and-state-files) · [Security](#security-and-privacy-boundaries)

</div>

## Overview

The plugin runs a loopback bridge on `127.0.0.1` and forwards Trae model requests to the Magpie gateway. On supported Trae CN builds it also writes the Magpie catalog into the Trae account service, so models appear in Trae's model picker. Synced entries end in `· Magpie`.

| Capability | Behavior |
| --- | --- |
| Model catalog | Syncs Magpie models and routing groups for selection in Trae |
| Model capabilities | Syncs image support, context length, output length, and reasoning effort levels |
| Request forwarding | Preserves streaming, images, tool calls, and reasoning parameters |
| Catalog updates | Writes to the Trae account catalog and reads it back. Trae re-reads it when you reopen the picker, switch projects, or restart |
| Removal and disconnect | Deletes unedited entries the plugin created and restores the previous configuration of entries it adopted |
| Library | Syncs selected rules, skills, and MCP servers from Magpie Library. On macOS only rules and skills sync automatically |
| Update check | A notify-only version check plus the manual `magpie-trae update` command |

Image support, tool calls, and reasoning depend on the upstream model. Upstream errors such as expired plans, rate limits, and insufficient balances are passed through unchanged.

## Differences from upstream

This repository starts from upstream `lmy414/magpie-agent-trae` v0.4.5. The changes target macOS and the evergreen `3.4.x` channel:

1. Fixes `invalid ak` on macOS. When the single-library scanner reads `libharness.dylib`, the 94-character credential material can follow a hexadecimal character, as with `type` in Trae CN 3.4.36. The old code started matching at that character, shifted the material by one byte, and derived a wrong key and AAD. The scanner now enumerates every overlapping candidate between the two markers. It accepts only a unique candidate, or only the candidate that ends at the trailing marker. Any other ambiguity fails.
2. Cold start on an empty catalog. An unverified single-library build (macOS 3.4.32 and later) now writes models with `empty_catalog_provisional` instead of failing with `trae_credential_empty_catalog_unverified`.
3. No self-verification from the plugin's own writes. Only entries not managed by this plugin, or the original `ak` saved before adoption, can prove the build key. A single-library build stays provisional. It is neither promoted after reading back its own `ak` nor written to `verified-builds.json`.
4. Credential cache self-heal. When `local-credential.json` matches the current profile but its old `ak` cannot be decoded, the plugin regenerates it with the current key instead of stalling sync.

All other behavior, state files, and error codes match upstream.

## Compatibility and Credential Verification

The plugin scans the installed Trae CN libraries read-only and encodes the local bridge token and empty SK with AES-256-GCM. Windows 3.4.33 reads all parameters from `harness.dll`; older Windows builds also use `ai_agent.dll`. macOS 3.4.32 and later need only `libharness.dylib`. On older builds that include `libai_agent.dylib`, the plugin checks both libraries. The plugin reads the encoding parameters at runtime.

Credential verification has two channels. Both finish before anything is written to the cloud.

| Channel | Builds | Evidence | `trust` value |
| --- | --- | --- | --- |
| Channel 1: verified whitelist | The fixed builds below | The library layout and SHA-256 hashes match the recorded build | `verified` |
| Channel 2: evergreen `3.4.x` | Other `3.4.x` builds | The library structure matches and an independent account `ak` authenticates; empty catalogs may write provisionally | `evergreen` → `cryptographically_verified` / `cached`, or `empty_catalog_provisional` on a cold start |

### Verified builds

| Platform and version | Build | Validation |
| --- | --- | --- |
| Windows 3.4.18 | — | Catalog sync and DeepSeek chat verified in 0.3.x |
| Windows 3.4.20 | — | Model creation, updates, deletion, and readback verified in 0.3.x |
| Windows 3.4.24 | — | Credentials and sign-in session verified in 0.4.0. A temporary model was added, listed, and deleted with a real account, then cleaned up |
| Windows 3.4.25 | 2.3.108162 | Background sync and account catalog readback verified for four existing models |
| Windows 3.4.28 | 2.3.110868 | Both DLL SHA-256 hashes, local session reading, catalog readback for four models, and `ak` decryption verified |
| Windows 3.4.33 | 2.3.116726 | Harness SHA-256, agreement with the native encoder, local credential decryption, and a read-only account catalog query verified |
| macOS 3.4.20 | — | A reviewer verified model addition and removal, confirmed unchanged client files, and checked the app code signature |
| macOS 3.4.28 | — | Both dylib SHA-256 hashes, credential derivation, catalog readback for four models, and one chat request verified |
| macOS 3.4.32 | — | The plugin checks the SHA-256 hash of `libharness.dylib`. Automated tests cover single-library parsing and install detection in strict mode |

macOS 3.4.36 is not in the whitelist. It was tested through the evergreen `3.4.x` channel: credential derivation matched the native library, 249 models synced, and a chat request in Trae completed.

macOS native sync requires a standard install at `/Applications/Trae CN.app` or `~/Applications/Trae CN.app`. Use manual setup for other macOS locations.

### The three checks on the evergreen channel

1. Check the library structure. In a dual-library layout, the two libraries must agree on the encoding parameters. A Windows harness-only layout requires a recognizable key block and a unique AAD instruction sequence in `harness.dll`. A macOS single-library scan enumerates every matching 94-character candidate between the two markers in `libharness.dylib`. It accepts a unique candidate, or the unique candidate that ends at the trailing marker. It fails on any other ambiguity, including a repeated copy of the same candidate.
2. Authenticate an existing independent `ak` from the account catalog. One successful decryption verifies the build's encoding parameters. Only entries not managed by this plugin, or the original `ak` saved before adoption, count as independent evidence.
3. After creating a model, read the catalog back and check that the stored `ak` decrypts to the local bridge token. A dual-library build records its fingerprints after this readback. A single-library build does not use its own write readback as proof; it is recorded only after an independent `ak` verifies.

### Cold start and circuit breaker

| Situation | Behavior |
| --- | --- |
| The account has independent `ak` values, none decrypt | Throws `trae_credential_key_unverified`; no model is written |
| The account catalog is empty and provisional writes are allowed | Writes provisionally as `empty_catalog_provisional`. A dual-library build is recorded after the first model reads back. A single-library build stays provisional and is not written to `verified-builds.json`. |
| The account catalog is empty and provisional writes are disabled | Throws `trae_credential_empty_catalog_unverified` before writing models |
| An independent `ak` verifies the build | Saves its build fingerprints in `~/.config/magpie-trae/verified-builds.json` |

Each cache entry contains `version`, `platform`, `harness`, `legacy`, and `verifiedAt`. The `harness` and `legacy` fields hold their respective library hashes. For a single-library layout, `legacy` is `null`. A cache hit requires the same version, platform, and library fingerprints.

### Strict mode

The evergreen channel is on by default. With `MAGPIE_TRAE_STRICT_BUILD_GUARD=1` or the `"strictBuildGuard": true` plugin option, only whitelisted builds use native sync and everything else falls back to manual setup. This suits environments pinned to known builds.

When `applicationName` exists and is not `trae-cn`, the client is treated as a non-Trae CN install and uses manual setup without reading the native libraries.

## Install and Use

Install and sign in to Trae CN, configure a working model in Magpie, then install this repository's plugin:

```sh
magpie plugin add "github:xuanyi883-sudo/magpie-agent-trae"
```

This repository ships from the `main` branch and has no separate Release. The plugin's built-in update check still queries GitHub Releases in the upstream `lmy414/magpie-agent-trae` repository. If `magpie-trae update` installs a newer upstream release, that release replaces this repository's fixes. To return to this repository's version, run the `magpie plugin add` command above again. Set `MAGPIE_TRAE_NO_UPDATE_CHECK=1` or the `"updateCheck": false` plugin option to turn the check off.

### Turning it on

Enable Trae CN on Magpie's Agents page. If Trae CN is hidden, expand the remaining agents at the bottom of the list. The plugin uses `dir: '~/.trae-cn'` for discovery on Windows and macOS. That is Trae CN's cross-platform product data directory.

After the initial sync, open Trae's model picker and select an entry ending in `· Magpie`. No Trae restart is required. **An already-open picker keeps its current list**: after adding or removing models in Magpie, wait for sync, then close and reopen the picker, or switch projects, or restart Trae.

On a first sync with an empty account catalog, the status may show `empty_catalog_provisional`. This is a normal provisional state and the models work. Once the account has an independent `ak`, the plugin verifies the build and records it automatically.

### Manual setup

Run `magpie-trae setup` for the bridge URL and local token, and `magpie-trae models` for model IDs. From a source checkout use `node cli.mjs setup` and `node cli.mjs models`.

Under **Settings → Models** in Trae, add an OpenAI Chat Completions custom model, enable the full URL option, and enter the bridge URL, local token, and model ID. Manage those entries in Trae's settings afterwards. [Trae model settings](https://docs.trae.cn/work_models)

Keep Magpie running and Trae signed in. Restart Magpie after moving or upgrading Trae so the plugin detects the installation again. Install only one copy of this repository or a community package on a computer, so two runtimes never manage the same configuration.

## How it works

The diagram shows chat routing, catalog sync, and credential use.

![Magpie and Trae chat routing, catalog sync, and credential use](assets/architecture.zh-CN.svg)

### How models reach Trae

`connect()` returns the Magpie gateway URL, key, and selected model capabilities; the Magpie host writes them to `~/.config/magpie-trae/connection.json`. Trae's discovery directory is separate, so clearing the model selection leaves it in place. [`trae.agent.js`](trae.agent.js)

The sync process converts selected models to Trae custom model entries and writes them to the Trae account service. The entries point at the local bridge. The plugin calls the model management API with the existing local Trae session and never writes Trae's SQLite model cache. [`sync.mjs`](sync.mjs), [`trae-api.mjs`](trae-api.mjs)

Credential verification completes before the local token and empty SK are encoded into the native format. [`trae-local-token.mjs`](trae-local-token.mjs)

### How chat requests are forwarded

Trae's cloud still orchestrates TraeWork sessions. Model requests reach the local bridge through Trae's reverse tunnel, then Magpie calls the upstream according to its provider and routing configuration.

The bridge listens on `127.0.0.1:3498` by default and accepts only local requests. It rejects browser `Origin` headers and checks the local `Host`, local token, and selected model ID. It forwards with the Magpie gateway key and preserves the request body and response stream. If the downstream connection closes early, the bridge closes the corresponding upstream request. [`bridge.mjs`](bridge.mjs)

### Sync and rollback

![Model sync, when Trae reads the catalog, and disconnect rollback](assets/lifecycle.zh-CN.svg)

The sync process checks the connection configuration every 5 seconds. While the configuration stays the same it rechecks the Trae account catalog every 60 seconds. API requests and readback take additional time, so the check interval is not the sync duration.

The plugin records each pending write before calling the API, then verifies it with a readback. If a response is lost, the next sync reads the catalog before deciding whether to retry. On removal or disconnect it acts only on journaled entries. It preserves user-edited entries and reports `model_edited_in_trae`. If the account changes, the plugin stops using the old account's journal.

## Configuration and Environment Variables

Plugin options live in Magpie's plugin configuration; environment variables belong to the environment that starts Magpie. Options take precedence over environment variables.

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `port` | option | `3498` | Bridge port; listens on `127.0.0.1` only |
| `strictBuildGuard` | option | `false` | Accept only whitelisted builds, disabling the evergreen `3.4.x` channel |
| `allowUnverifiedEmptyCatalog` | option | `true` | Allow evergreen builds to write provisionally to an empty catalog |
| `updateCheck` | option | `true` | Enable the notify-only version check |
| `TRAE_APP` | env | — | Resources directory containing `product.json` for a non-standard install |
| `MAGPIE_TRAE_PORT` | env | `3498` | Port the `magpie-trae` CLI queries on `/health` |
| `MAGPIE_TRAE_STRICT_BUILD_GUARD` | env | unset | `1` equals `strictBuildGuard: true` |
| `MAGPIE_TRAE_REQUIRE_EXISTING_AK` | env | unset | `1` equals `allowUnverifiedEmptyCatalog: false` |
| `MAGPIE_TRAE_NO_UPDATE_CHECK` | env | unset | `1` disables the built-in version check |
| `MAGPIE_BIN` | env | — | Magpie executable used by `magpie-trae update` |

On macOS, `TRAE_CN_APP_ROOT` can also point at the resources directory.

Default options in `package.json`:

```json
{
  "magpie": {
    "options": {
      "port": 3498,
      "strictBuildGuard": false,
      "allowUnverifiedEmptyCatalog": true,
      "updateCheck": true
    }
  }
}
```

## CLI Reference

| Command | Purpose |
| --- | --- |
| `magpie-trae status` | Print `/health`: connection, sync state, `trust` channel, and the last request |
| `magpie-trae models` | Print the models the bridge currently serves |
| `magpie-trae setup` | Show platform, version, mode, `trust` channel, and the manual setup URL and token |
| `magpie-trae update [--check]` | Check GitHub Releases; without `--check`, hand the latest release tag to `magpie plugin add` |
| `magpie-trae serve` | Run only the bridge, without native sync, for troubleshooting |
| `magpie-trae restore-client` | Clean up only the 0.3.x Windows client loader |

`update` prints JSON. `action` is one of `checked`, `up_to_date`, `updated`, `failed`, or `error`. Only `failed` and `error` set exit code 1. A failed install includes a `hint` you can run by hand.

## Diagnostics and State Files

Run `magpie-trae status` for bridge and sync state, and `magpie-trae models` for the model list. `~` is the current user's home directory, `%USERPROFILE%` on Windows.

| File | Location | Contents |
| --- | --- | --- |
| Connection | `~/.config/magpie-trae/connection.json` | Magpie gateway URL, key, and selected models; may contain credentials |
| Recovery journal | `~/.config/magpie-trae/managed-models.json` | Sync journal used to roll back on disconnect; may contain credentials |
| Sync status | `~/.config/magpie-trae/sync-status.json` | State, model count, error code, `trust` channel |
| Credential cache | `~/.config/magpie-trae/local-credential.json` | Encoded local bridge token, bound to the current build |
| Build cache | `~/.config/magpie-trae/verified-builds.json` | Library layout, SHA-256 hashes, and verification time |
| Update status | `~/.config/magpie-trae/update-status.json` | Current version, latest version, source, and check time |

The state directory is `0700` and files are `0600`.

| Error code | Meaning | Action |
| --- | --- | --- |
| `trae_credential_version_unsupported` | Version is outside the whitelist and does not qualify for evergreen `3.4.x` (or strict mode is on) | Upgrade the plugin, or use manual setup |
| `trae_credential_build_unsupported` | Library layout or hashes differ from the verified build | Check the Trae installation and reinstall if needed |
| `trae_credential_layout_unsupported` | A required library is missing or the layout is unsupported | Check the installation or use manual setup |
| `trae_credential_key_unverified` | The account has `ak` values, none decrypt with the local key | No model is written. Upgrade the plugin and retry |
| `trae_credential_empty_catalog_unverified` | The account catalog is empty and provisional writes are disabled | Allow provisional writes, or create a custom model in Trae first |
| `trae_credential_profile_unknown` | Credential structure is missing, candidates are ambiguous, or cross-library checks failed | Check the installation and upgrade the plugin |
| `trae_credential_self_check_failed` | An encoded value does not decode back | Upgrade the plugin and report the logs |
| `model_edited_in_trae` | An entry was edited by hand in Trae | The plugin keeps it and stops overwriting |
| `trae_account_changed` | The signed-in account differs from the journal | The plugin stops using the old journal; confirm the account and resync |
| `trae_journal_scope_changed` | The enterprise tenant or API origin changed | Return to the recorded scope to finish withdrawal, or disconnect and reconnect |

For issue reports, share the plugin and Trae versions, error codes, and status information with credentials removed. Connection and recovery files may contain credentials; do not upload them.

## FAQ

| Symptom | Action |
| --- | --- |
| No `· Magpie` entry in the model picker | Run `magpie-trae status` and wait for sync state `synced`. Close and reopen the model picker, switch projects, or restart Trae |
| Chat fails with `invalid ak` | Confirm Trae is 3.4.x and installed in a standard location. Restart Magpie so the plugin reads the native library again. If it still fails, the current build may need adaptation; use manual setup in the meantime |
| Status shows `empty_catalog_provisional` | This is the provisional state for a first auto-import into an empty catalog. Models work. The build upgrades and caches after the account has an independent `ak` |
| Sync status is `pending` | Check `code` in `sync-status.json` and the Magpie log. Common causes are a signed-out Trae client, a version outside `3.4.x`, or a changed library layout |

## Rollback, Uninstall, and Legacy Cleanup

- Manual setup: disable Trae CN in Magpie, remove unwanted manual entries under **Settings → Models** in Trae CN, then uninstall the plugin.
- Native sync: disable Trae CN in Magpie, wait for the sync status to become `disconnected`, then uninstall. Keep `managed-models.json` until rollback finishes.
- Return to upstream v0.4.5: `magpie plugin add "github:lmy414/magpie-agent-trae#v0.4.5"`. Older upstream versions are on [upstream Releases](https://github.com/lmy414/magpie-agent-trae/releases).

### Legacy 0.3.x cleanup

The plugin modifies Trae client files only when you run the cleanup command.

Older Windows installs may have a loader appended to `out/main.js`. For a standard Windows install, run `node cli.mjs restore-client` from a source checkout. It removes the loader only if it exactly matches the old version, and deletes `out/magpie-model-refresh.cjs`. On macOS the command reports `not_needed`.

`restore-client` only cleans 0.3.x leftovers; it does not restore model configuration.

## Security and Privacy Boundaries

| Boundary | Constraint |
| --- | --- |
| Network | The bridge listens on `127.0.0.1`, rejects browser `Origin`, and validates the local `Host` |
| Local auth | `Authorization` must equal the public local bridge marker, which is not an upstream key |
| Upstream key | The Magpie gateway key lives only in `connection.json`, is used only when forwarding, and never reaches logs or `/health` |
| Trae sign-in | Only the existing local session is read; no login, renewal, or modification |
| Native libraries | Read-only scans; the package ships no Trae client files and no embedded keys |
| Key material | Read at runtime. The build cache holds library fingerprints and the verification time |
| Cloud writes | Only entries this plugin created or adopted; Trae's SQLite cache is never written |
| Update check | Queries only GitHub Releases API (with ETag caching), and only notifies; it never installs |

## Development and Validation

Node.js 20 or later is required. No npm dependencies are needed.

```sh
npm test              # unit tests
npm run acceptance    # requires a local Magpie and its Bun host
npm pack --dry-run    # inspect the package contents
```

`npm test` covers credential channels, single- and dual-library scanning and hash verification, the circuit breaker, cold start, the sync journal, rollback, bridge authentication, and update checks. It also includes the regression tests added in this repository: candidate shifting when a hexadecimal character precedes the material, single-library cold start, independent `ak` evidence filtering, and credential cache self-heal. `npm run acceptance` uses a temporary home and local test servers to check Agent registration, catalog changes, forwarding, and Library restoration without calling real model accounts.

### Known issue

The long-session `3003 / SSE finish` error remains open. Diagnostics observed a failed continuation after a tool result was submitted, and HTTP 500 responses from Trae's cloud. The root cause is unconfirmed.

## License and Acknowledgments

The project uses the MIT license and ships without Trae client files.

This repository is based on [lmy414/magpie-agent-trae](https://github.com/lmy414/magpie-agent-trae). The original author and contributors are recorded in the upstream repository. The login-state decoder comes from a community implementation, and icon attribution is documented separately. See [LICENSE](LICENSE), [THIRD_PARTY.md](THIRD_PARTY.md), [ASSET_NOTICE.md](ASSET_NOTICE.md).

Windows multi-drive discovery follows CN-P5's [Magpie Trae Evergreen](https://github.com/CN-P5/magpie-trae-evergreen). The adapter uses Magpie's Agent interface and references the community plugins. See [Magpie Agent docs](https://usemagpie.ai/docs/plugins#agents) and [Magpie community plugins](https://github.com/magpie-community/plugins).
