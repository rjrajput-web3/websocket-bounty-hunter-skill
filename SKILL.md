---
name: websocket-bounty-hunter
description: Audit WebSocket and realtime channels (handshake origin, channel authorization, message-level trust, flood limits, socket injection) with frame-level proof.
---

# WebSocket Bounty Hunter

## When to use

Any target with realtime features: chat, live notifications,
collaboration, trading feeds, presence, multiplayer state,
Socket.IO / Pusher / Ably / raw `ws` endpoints, and GraphQL
subscriptions over WebSocket.

## Workflow

1. **Map the socket first.** Endpoint, handshake auth (cookie,
   token in query, first-frame auth), every client-to-server
   event, every channel or room name pattern, and which REST
   checks the socket path skips. Fill `templates/SOCKET-MAP.md`
   before sending anything odd.
2. **Test identity at the handshake.** Connect with no auth,
   with a second test account, with an expired or revoked token,
   and from a foreign Origin. Note exactly which identity the
   server assigns in each case.
3. **Test authorization per channel and per message.** Subscribe
   to the other test account's private channel; send actions
   naming objects you do not own; set sender/from fields to the
   other account. Handshake auth is not message auth.
4. **Read server state, not just frames.** A delivered frame is
   a lead. Re-fetch the message, balance, or document over REST
   from a fresh session and record before/after.
5. **Check the mitigation layers.** Origin allowlist, per-channel
   ACLs, token expiry mid-connection, rate and size caps,
   output encoding on render. If another layer stops it, say so
   and lower or drop the claim.
6. **Report with frames.** Handshake headers, exact frames
   sent, frames received, and the REST-side state afterwards.
   Use `templates/REPORT-TEMPLATE.md`.

## Rules

- Own test accounts only; smallest frames that prove it.
- Never join or read a real user's private channel; prove with
  two accounts you control.
- Flood patterns: prove the missing limit with a small burst
  and arithmetic, never an actual denial of service.
- "The client never sends that frame" is never a mitigation;
  "the server rejects it" is. Test with a raw client, not the UI.
