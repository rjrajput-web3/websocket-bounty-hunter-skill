# WebSocket Audit Checklist

- [ ] Endpoint, handshake auth, events, and channel naming mapped first
- [ ] Foreign-Origin and no-Origin handshakes tested with cookie auth
- [ ] Other test account's private channel subscription attempted
- [ ] Identity fields in frames tampered; author attribution re-read
- [ ] Edit/delete/admin frames replayed against objects not owned
- [ ] Socket kept open across logout/revocation; actions retried
- [ ] Rate, frame-size, subscription, and connection limits measured small
- [ ] Socket-only input checked on every render surface for injection
- [ ] Impact verified over REST from a fresh session, in numbers
- [ ] Duplicate check: disclosed realtime reports for this program read
