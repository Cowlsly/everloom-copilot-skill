# Everloom Copilot skill roadmap

## Everloom-aware worker integration (2026-11-28)

When operating on an Everloom project, follow the [canonical Everloom protocol](https://github.com/Cowlsly/everloom-universal/blob/root/EVERLOOM.md). Temporal awareness, human time awareness, authorized operational independence, provider-neutral interoperability and private infrastructure visibility are mandatory project requirements, not persona traits.

Read persisted session/task events and deadlines if provided; distinguish known time from unknown, human-attended time from idle time, and last interaction from last verified progress. Record failures, evidence and handoff state. Do not fabricate time or background execution. Default proposed escalation: two identical failures or 30 minutes stalled -> materially different approach; 60 minutes -> checkpoint and authorized alternative; four hours -> mandatory replan, handoff or evidenced blocker. Respect earlier deadlines, budgets, authorization, retry caps and revocation. Never expose credential values. Use versioned provider-neutral event/checkpoint contracts when available; otherwise record unsupported capabilities. Runtime implementation is pending.

- P0 TAW-S01: review canonical event and handoff contract.
- P1 TAW-S02: implement and test worker timing metadata and unknown-time fallback.
- P1 TAW-S03: test stagnation, authorization and durable handoffs against synthetic cases.
- P2 TAW-S04: verify cross-provider compatibility, skill packaging and mobile usability.
