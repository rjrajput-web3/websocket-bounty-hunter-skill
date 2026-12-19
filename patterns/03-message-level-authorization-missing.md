# Message-level actions trusted without re-checking identity or ownership

## Root cause

Authorization runs at connect time and never again. Individual frames carry the actor and object: `sender_id`, `from`, `user_id`, `room`, `order_id`, and the server acts on those fields without checking they match the authenticated connection. Variants: impersonation by setting the sender field, editing or deleting another user's message by id, admin-only events accepted from a normal account, session never revalidated after logout or password change so a revoked token keeps acting.

## Detection

- Send a message with the other test account's id in every identity-shaped field; see how it renders and who the server records as author.
- Replay edit/delete/moderate frames against the other account's objects.
- Revoke the session (logout, password change, token expiry) while the socket stays open; keep sending.

## Proof bar

A state change attributed to or applied to the other test account, verified over REST from a fresh session: message authored as them, their object modified, or actions accepted after revocation. A frame echo with no server state is not enough.

## Fix

Derive the actor from the authenticated connection on every frame, ignore client-supplied identity fields, check ownership per action, and revalidate or close sockets when the session is revoked or expires.
