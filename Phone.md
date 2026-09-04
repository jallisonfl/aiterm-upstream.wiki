# Phone

The Android app is a real client of the same sessions, not a viewer. Install `aiterm-phone-<tag>.apk` from a [release](https://github.com/jallisonfl/aiterm-upstream/releases).

## Pair once
1. Desktop: Settings → Remote access → **Turn on** → **Pair**.
2. A QR appears with a countdown (single-use secret, 5-minute expiry).
3. Phone: scan it. The phone pins the desktop's certificate fingerprint before it sends anything.
4. Desktop: approve the device.

One pairing covers every road. Devices can be listed, approved, denied, revoked; the token can be rotated. Remote access is off by default and writes nothing to disk until you turn it on.

## The four roads
Independent; any set on at once; tried in an order you can reorder from either end.

| Road | When |
|---|---|
| **LAN** | same network |
| **VPN** | Tailscale / WireGuard, MagicDNS names included |
| **Relay** | blind SNI-routed relay when neither side is reachable; self-hostable from `relay/server` |
| **iroh** | peer-to-peer QUIC with relay fallback, no server of ours |

## From the phone
- Read any session as a conversation: markdown, tool cards, tappable file chips, live streaming.
- Send input, interrupt, stop, rename, answer a permission dialog, bring in a second agent.
- Start a new session in any desktop folder with engine, model, and effort.
- **Changes** (what the session produced, with thumbnails) and **Browse**; full-screen images, video, text, PDF; a live preview of a page the agent built.
- A plain desktop shell, driven from the phone.
- Search and filter the fleet, usage strip, themes, display time zone, biometric lock.

The phone never receives PTY bytes for agent sessions, never reads a transcript, never owns a process. It asks the desktop.

Full pairing and device-testing detail: [docs/remote/android-remote-testing.md](https://github.com/jallisonfl/aiterm-upstream/blob/main/docs/remote/android-remote-testing.md). The transport design: [docs/remote/remote-roads.md](https://github.com/jallisonfl/aiterm-upstream/blob/main/docs/remote/remote-roads.md).
