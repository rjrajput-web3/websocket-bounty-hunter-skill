# Socket input reaching HTML, SQL, or shell sinks unsanitised

## Root cause

Realtime input skips the validation the REST path applies. A chat or display-name frame is stored and later rendered as HTML (stored XSS in every viewer's browser), concatenated into a query, passed to a shell or template engine, or deserialised into objects. Variants: sanitiser runs on REST create but not socket edit, markdown renderer allows raw HTML only in live view, notification payloads built by string interpolation.

## Detection

- Send inert markers first, then context-appropriate probes, through the socket only; check every render surface: live view, history, notifications, admin panel, exports.
- Compare socket-created content against REST-created content; differing encoding is the tell.
- Check fields the UI never edits over socket: display name, room topic, presence status.

## Proof bar

The payload executing or the query behaviour changing in the other test account's session, reached only via the socket path. A reflected marker in your own client is not impact.

## Fix

Validate and encode at the same layer for every ingress path, render socket content with the same output encoding as REST content, parameterise queries, and treat frame fields as untrusted regardless of which client sent them.
