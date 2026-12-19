# Missing Origin check on the handshake (cross-site WebSocket hijacking)

## Root cause

The handshake authenticates with cookies but never validates the Origin header. WebSockets are not bound by the same-origin policy, so any website the victim visits can open a socket to the target with the victim's cookies attached and read the frames that come back. Variants: Origin checked against a substring or suffix, check present on the REST API but not the socket path, check skipped when the header is absent.

## Detection

- Handshake with your test account's cookies and a foreign Origin; then with no Origin; then with a look-alike Origin (target as subdomain or suffix).
- Confirm the socket is authenticated as your account, not anonymous: request a private channel or a whoami-style event.
- Check whether auth is cookie-based at all; a bearer token the attacker site cannot read closes this pattern.

## Proof bar

A page on a foreign origin (your own test page) opening the socket with the victim test account's cookies and receiving private data or performing an action, shown end to end. A 101 response alone is not impact.

## Fix

Validate Origin against an exact allowlist on every handshake, reject missing Origin for browser clients, and prefer token auth that a cross-site page cannot attach. SameSite cookies reduce exposure but are not a substitute for the Origin check.
