# Good First Issues & Starter Tasks

Active contributor issues are tracked live on GitHub Issues so you always know what is still unclaimed before starting a branch:

- **Good First Issues**: [`is:open label:"good first issue"`](https://github.com/sreejith1357/agentguard-mcp/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
- **Help Wanted & Roadmap Epics**: [`is:open label:"help wanted"`](https://github.com/sreejith1357/agentguard-mcp/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
- **Security Review Requests**: [Issue #21](https://github.com/sreejith1357/agentguard-mcp/issues/21) & [SECURITY.md](../SECURITY.md)

Every starter issue preserves the multi-tenant isolation and security invariants described in [CONTRIBUTING.md](../CONTRIBUTING.md) and maps to fast local checks (`npm test`, `PYTHONPATH=sdk/python python3 -m unittest discover -s sdk/python/tests -v`, `npm run lint`, and `npm run check:consistency`).

---

## Current Starter Queue (`good first issue`)

### TypeScript / Node.js & Testing
- **[#48](https://github.com/sreejith1357/agentguard-mcp/issues/48)** — Add unit tests confirming `scripts/check-versions.mjs` fails fast on manifest version drift (`tests/`).
- **[#49](https://github.com/sreejith1357/agentguard-mcp/issues/49)** — Add regression test for concurrent `HALF_OPEN` probe release after `reset_circuit` (`tests/circuitBreaker.test.ts`).
- **[#50](https://github.com/sreejith1357/agentguard-mcp/issues/50)** — Add `--json` summary output and `--max-errors` gate to `benchmarks/benchmark.mjs`.
- **[#51](https://github.com/sreejith1357/agentguard-mcp/issues/51)** — Add offline local-mock unit tests for `scripts/verify-action-pins.mjs` (`tests/`).
- **[#52](https://github.com/sreejith1357/agentguard-mcp/issues/52)** — Expand unit tests for `src/utils/auditHash.ts` checkpoint HMAC and tamper detection (`tests/auditHardening.test.ts`).

### Python SDK & Examples
- **[#47](https://github.com/sreejith1357/agentguard-mcp/issues/47)** — Add full 12-tool `AsyncAgentGuardClient` tests (`sdk/python/tests/test_sdk.py`) and runnable `examples/python_async_client.py`.
- **[#53](https://github.com/sreejith1357/agentguard-mcp/issues/53)** — Add `examples/python_agent_wrapper.py` showing a guarded tool execution loop with `--offline` mock mode.

### Observability & DevOps
- **[#46](https://github.com/sreejith1357/agentguard-mcp/issues/46)** — Add ready-to-import Grafana dashboard JSON (`deploy/grafana/agentguard-dashboard.json`) and Prometheus scrape guide for `/admin/metrics`.

---

## Larger Feature Epics (`help wanted` / Roadmap)

- **[#38](https://github.com/sreejith1357/agentguard-mcp/issues/38)** — Prototype inline enforcing MCP proxy mode (`agentguard proxy --upstream`).
- **[#39](https://github.com/sreejith1357/agentguard-mcp/issues/39)** — Build TypeScript `@agentguard/sdk` client & agent framework wrappers.
- **[#40](https://github.com/sreejith1357/agentguard-mcp/issues/40)** — Expand Prometheus `/metrics` & Grafana dashboard pack.
- **[#21](https://github.com/sreejith1357/agentguard-mcp/issues/21)** — Independent human security review across `ssrfGuard.ts`, `auth.ts`/`apiKeyStore.ts`, and `webhookCrypto.ts`/`webhookDispatcher.ts`.

---

## Quick Contributor Workflow

```bash
git clone https://github.com/sreejith1357/agentguard-mcp.git
cd agentguard-mcp
npm ci && npm run build
npm run lint && npm run format:check && npm run check:consistency && npm test
```

> **Note**: Earlier `v4.0.0` starter tasks (JSON demo flag `#22`, Admin CSV/JSON export `#23`, backup `EACCES` hint `#24`, histogram ranges `#27`, injection fuzz vectors `#28`, `audit:export-hash --expected-hash` `#29`, `ALLOWED_HTTP_PORTS` validation `#30`, `loopDetector` key-order tests `#31`, and `WEBHOOK_REQUIRE_V2` `#41`) were completed by community contributors and shipped in [`v4.0.1`](../CHANGELOG.md).
