# Socket Map

| Endpoint | Handshake auth | Origin checked | Channels / rooms | Client events | Server checks per frame |
|---|---|---|---|---|---|
| wss://.../ws | cookie / token / first frame | ? | private-user-{id} | subscribe, message, edit | ? |

## Identity notes

- Anonymous connect allowed? Identity assigned: ...
- Expired/revoked token behaviour mid-connection: ...
- Channel name format and where ids leak: ...
