[← Back to README](../README.md)

# Configuration

All settings are accessible via **Settings → Music Sources → Zvuk Music**.

## Installing from the community catalog

Zvuk Music is distributed through the [Music Assistant Community Catalog](https://github.com/music-assistant/community-catalog) and is available in Music Assistant 2.11+ (including the 2.11, beta and nightly channels).

1. Sign in to Music Assistant as an administrator and open **Settings → Marketplace**.
2. Enable the community catalog: click **Enable** on the card at the bottom of the **Discover** tab, or **Enable the community catalog** in the ⋮ menu, and confirm the warning.
3. Open the **Music sources** tab, find **Zvuk Music** (marked **Community**) and click **Add** (or use **Settings → Music → Add**).
4. Confirm the installation and follow the on-screen instructions to configure the provider.

> **Upgrading from a built-in installation.** If Zvuk Music was previously set up in Music Assistant, updating to a version that offers it in the community catalog installs the provider from the catalog automatically and keeps its settings — even when the community catalog is switched off.

## Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `token` | Secure string | — | Zvuk Music X-Auth-Token. Required for authentication. See below for how to obtain it. |
| `quality` | String (enum) | `high` | Preferred audio quality. See [Quality Options](#quality-options) below. |

### Quality Options

| Value | Label | Format | Bitrate |
|-------|-------|--------|---------|
| `high` | High | MP3 | 320 kbps |
| `lossless` | Lossless | FLAC | Lossless |

## Obtaining a Token

Zvuk Music requires an X-Auth-Token. The provider documentation at
<https://music-assistant.io/music-providers/zvuk/> explains how to obtain one.

## Actions

| Action | Description |
|--------|-------------|
| Reset authentication | Clears the stored token, allowing you to re-enter credentials. |
