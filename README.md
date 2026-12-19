# WebSocket Bounty Hunter Skill

An agent skill for auditing WebSocket and realtime channels the
way triagers judge them: a socket that connects is a lead, not a
finding. This kit is the proof chain: who the server thinks the
socket is, which channels and actions that identity may use, and
the other user's data or state change you reached with your own
test accounts.

Most realtime reports die as "the UI never subscribes to that" or
"you need the victim's token". The ones that pay connect with a
plain client, replay the frames, and show the server trusting
them anyway.

## Quickstart

```bash
git clone https://github.com/rjrajput-web3/websocket-bounty-hunter-skill.git
cd websocket-bounty-hunter-skill
python3 -m unittest discover -s tests -v   # 6 self-tests
```

Then load `SKILL.md` into your agent, fill in
`templates/SOCKET-MAP.md` for the target, and run
`checklists/WEBSOCKET-AUDIT-CHECKLIST.md` pattern by pattern.

## What's inside

| Path | What it is |
|---|---|
| `SKILL.md` | Agent workflow: map frames, test identity, prove impact, report |
| `patterns/` | 5 WebSocket patterns: root cause, detection, proof bar, fix |
| `checklists/WEBSOCKET-AUDIT-CHECKLIST.md` | Run-before-you-report checklist |
| `templates/SOCKET-MAP.md` | Per-endpoint identity / channel / action map |
| `templates/REPORT-TEMPLATE.md` | Report shape with frame-level proof |
| `tests/` | Self-tests for kit structure |

## The 5 patterns

1. Missing Origin check on the handshake (cross-site WebSocket hijacking)
2. Channel subscription without per-channel authorization
3. Message-level actions trusted without re-checking identity or ownership
4. No rate, size, or subscription limits (flood and amplification)
5. Socket input reaching HTML, SQL, or shell sinks unsanitised

## License

MIT. Test only systems you own or are authorised to test.
Use your own test accounts, the smallest frames that prove the
point, and stop at proof: never read real users' private
channels, and never flood a production socket to prove a limit
is missing when a handful of frames already shows it.
