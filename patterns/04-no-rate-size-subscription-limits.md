# No rate, size, or subscription limits (flood and amplification)

## Root cause

The socket accepts unbounded frames, oversized payloads, and unlimited subscriptions per connection. One client can flood a room, force the server to fan out each frame to thousands of subscribers, open connections until file descriptors run out, or send a frame large enough to exhaust memory in a JSON parser. Variants: limits on REST but not socket, per-IP limit only (trivially rotated), typing/presence events with no throttle amplified to every member.

## Detection

- Measure, do not attack: send a small counted burst (tens of frames) and check for throttling, warnings, or disconnects.
- Probe maximum frame size with gradually larger harmless payloads on your own channel.
- Count subscriptions one connection may hold and connections one account may open.

## Proof bar

Numbers: frames per second accepted with no throttle, largest frame accepted, subscriptions per connection, fan-out multiplier, and the arithmetic showing what one account can make the server do. Never run an actual flood against production to prove it.

## Fix

Per-connection and per-account rate limits, maximum frame size, subscription and connection caps, backpressure with slow-consumer disconnects, and cheaper handling for high-frequency presence events.
