`apps/office` is the Office MVP: a 2D view of an organization — its offices, missions, agents, runs and incidents — for leadership.

- `api.js` has a typed **`CommandApi`** for `GET /v1/office/projection` and `POST /v1/approvals/{id}/resolve`, and a deterministic **`FixtureApi`** for demos without a server.
- The adapter keeps the contract's `organizationId`, `definitionVersion`, `projectedAt`, `freshness`, `source` and `lastEventId`, and tells **ready, stale, empty, degraded and error** apart.
- Approval decisions send the `organizationId` and an idempotency key; a conflict stays a typed conflict, never a silent success.
- Configuration comes at run time from `window.AGENTUX_OFFICE_CONFIG` (`{ commandUrl, token, organizationId }`); credentials are never in the source.

The contract is in [agentux-protocol](https://github.com/agentux-os/agentux-protocol) (`office-projection.schema.json`, `approval-resolution.schema.json`).

Open work: operational drill-down ([#5](https://github.com/agentux-os/agentux-apps/issues/5)), accessibility and reliability ([#6](https://github.com/agentux-os/agentux-apps/issues/6)), live updates (waiting on Command's organization sessions).
