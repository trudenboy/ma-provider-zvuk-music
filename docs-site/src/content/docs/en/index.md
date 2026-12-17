---
title: Zvuk Music Provider
description: Documentation for the Zvuk Music provider for Music Assistant
---

<img src="/ma-provider-zvuk-music/zvuk-icon.svg" alt="Zvuk Music" style="width: 64px; float: right; margin: 0 0 1rem 1.5rem;" />

[Music Assistant](https://music-assistant.io) supports [Zvuk Music](https://zvuk.com) — a Russian music streaming service.
Contributed and maintained by [TrudenBoy](https://github.com/TrudenBoy).

Built on top of the [zvuk-music](https://github.com/trudenboy/zvuk-music) library (unofficial Zvuk Music API client).

:::caution[Disclaimer]
This is an **unofficial** implementation with no affiliation to [Zvuk](https://zvuk.com) or its owners.
:::

:::note[Subscription]
Lossless FLAC quality requires a Zvuk Music subscription. Free accounts can stream at up to 320 kbps.
:::

## Installation

The provider is distributed through the [Music Assistant Community Catalog](https://github.com/music-assistant/community-catalog) and is available in Music Assistant 2.11+ (including the beta and nightly channels).

1. Sign in to Music Assistant as an administrator and open **Settings → Marketplace**.
2. Enable the community catalog: click **Enable** on the card at the bottom of the **Discover** tab, or **Enable the community catalog** in the ⋮ menu, and confirm the warning.
3. Open the **Music sources** tab, find **Zvuk Music** (marked **Community**) and click **Add** (or use **Settings → Music → Add**).
4. Confirm the installation and follow the on-screen instructions to configure the provider.

> **Upgrading from a built-in installation.** If Zvuk Music was previously set up in Music Assistant, updating to a version that offers it in the community catalog installs the provider from the catalog automatically and keeps its settings — even when the community catalog is switched off.

## Features

| Feature | Support |
|:--------|:-------:|
| Artists, Albums, Tracks, Playlists | ✅ |
| Catalogue search | ✅ |
| Library sync (bidirectional) | ✅ |
| [Recommendations](/ma-provider-zvuk-music/en/features/recommendations/) | ✅ |
| [Lyrics](/ma-provider-zvuk-music/en/features/lyrics/) | ✅ |
| [Similar Tracks / Radio Mode](/ma-provider-zvuk-music/en/features/similar-tracks/) | ✅ |
| Browse catalogue | ✅ |
| Playlist management (create, add, remove, and reorder tracks) | ✅ |
| Maximum quality | Lossless FLAC (with subscription) |
| Login method | Token (X-Auth-Token) |

Detailed description of each feature — in the **Features** section in the sidebar.

## Configuration

A Zvuk Music X-Auth-Token is required to connect the provider.

Token acquisition instructions and full settings reference: [Configuration](/ma-provider-zvuk-music/en/configuration/).

## Known Issues

- The X-Auth-Token may expire and require entering a new one
- HTTP 418 / ServicePipe errors require Music Assistant 2.11+ and provider 1.8.14+ (`zvuk-music>=0.6.4`), plus disabling VPN/ad blockers for `zvuk.com`

Full list: [Known Issues](/ma-provider-zvuk-music/en/known-issues/).
