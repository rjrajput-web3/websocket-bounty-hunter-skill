# Channel subscription without per-channel authorization

## Root cause

The server authenticates the connection once, then lets any connected client subscribe to any channel or room by name: `private-user-123`, `order-456`, `admin-feed`. Channel names are guessable or enumerable, and no per-channel ACL runs at subscribe time. Variants: authorization checked for the first channel only, presence channels leaking member lists, history replay on join exposing past messages.

## Detection

- With account A, subscribe to account B's private channel using the naming pattern from your own subscription.
- Enumerate id formats: sequential, UUID in a URL elsewhere, room names from public pages.
- Check join-time history: does subscribing replay old messages, and how far back?

## Proof bar

Frames from the other test account's private channel received by your socket, with content only that account should see. Public-channel data and your own data prove nothing.

## Fix

Authorize every subscription server-side against the connection's identity, use unguessable channel names as defence in depth only, and scope history replay to members who were present or entitled.
