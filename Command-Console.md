`apps/command` is the operators' console over a Command server's HTTP API.

## What it shows

- **Every node**: online or not, version, last heartbeat, active and waiting runs.
- **Its agents**: installed, signed in, version, spend, plan usage (Codex windows), usage limits and until when.
- **Its runs and approvals.**

## What it does

| Where | Action | Command route |
|---|---|---|
| One node | Test an agent, lift a limit, cancel a run, answer an approval | `POST /v1/nodes/{id}/commands` (`harness.test`, `limits.clear`, `run.cancel`, `request.resolve`) |
| Several nodes | Test an agent, lift a limit, **push agent preferences** | the same, per node (`preferences.set` is held at each node for someone there unless its policy allows it) |
| Enrollment | Issue tokens, optionally with a provision file per token for new VMs | `POST /v1/enrollment-tokens` |
| Enrollment | List, approve, revoke nodes | `GET /v1/enrollments`, `POST /v1/nodes/{id}/approve\|revoke` |

A held command shows as **waiting at the node**, not as a failure; a denied one shows the node's reason.

## Code

| File | What it is |
|---|---|
| `index.html`, `styles.css` | The page |
| `api.js` | `CommandApi` (fetch against Command, with the operator token) and a demo API with fixed data |
| `app.js` | Rendering and actions |
| `api.test.mjs` | Tests for the API adapter |

Tokens are shown once, as Command returns them; the console keeps nothing.
