---
title: Known Issues
description: Common problems with the Zvuk Music provider and their solutions
---

## X-Auth-Token stopped working

**Symptoms:** The provider stops working after some time without any apparent configuration errors.

**Cause:** The X-Auth-Token has expired or was revoked.

**Fix:** Get a new X-Auth-Token and enter it in the provider settings: remove the current configuration or reset authentication, then add the provider again with the new token.

---

## HTTP 418 / ServicePipe / "Bot detected by Zvuk" errors

**Symptoms:** Library sync, search, recommendations, or playback stop working. Logs contain `HTTP 418`, `ServicePipe Forbidden`, `Bot detected by Zvuk`, or an HTML page saying "Something is blocking the loading".

**Cause:** Zvuk uses ServicePipe anti-bot protection, which may block requests from VPN, proxy, or ad-blocker networks.

**Fix:**
- Update Music Assistant to `2.11` or newer (it ships provider `1.8.12` with HTTP `418` handling), and update the provider to `1.8.14` with `zvuk-music==0.6.4`, where REST requests send the correct `Referer` and avoid ServicePipe errors on profile, lyrics, and editorial endpoints.
- Disable VPN, proxy, and ad blockers for `zvuk.com`, and verify that the site opens in a browser from the same device.
- If the error persists, attach your Music Assistant and provider versions plus debug logs containing the error to a new issue.

---

## Connection drops during long sessions

**Symptoms:** Playback is interrupted or tracks fail to load after several hours of use.

**Cause:** The Zvuk Music API closes long-lived connections. This is service-side behaviour.

**Fix:** Restart Music Assistant or reconnect the provider. The error resolves itself on the next request.

---

## Geo-blocking of playlists and tracks

**Symptoms:** Some playlists or tracks are unavailable, even though they open in the Zvuk Music app.

**Cause:** Some content is restricted by geography or subscription type.

**Fix:** Content unavailable due to geo-blocking or subscription restrictions cannot be played through the provider. This is a Zvuk Music limitation.

---

## Multiple accounts

**Symptoms:** Adding a second account seems to stop the first one from working.

**Cause:** An old limitation from early provider versions. The provider now supports multiple instances (`multi_instance: true`).

**Fix:** Add a second Zvuk Music instance in Music Assistant and enter the X-Auth-Token of the other account. If the issue persists on a current version, report it in an issue.
