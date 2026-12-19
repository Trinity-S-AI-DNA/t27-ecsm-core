# Unified Agent State Machines (ECSM Core)

All agent states and transitions are described in `.t27` specifications.
The harness (`t27-agents-harness`) and ladder (`t27os-ladder`) use these
`.t27` specs as the single source of truth — no state machine logic is
duplicated in JS.

## State machines in t27-ecsm-core (SSOT)

| File | Machine | States | Terminal |
|------|---------|--------|----------|
| `kv_control.machine.t27` | kv_control | Empty → Appended → QKDone → SoftmaxDone → TokenEmitted → Done | Done |
| `kv_control.ecsm.t27` | kv_control_ecsm_conformance | conformance test cases (Full / Rejected / Truncated) | — |

## State machines in t27-agents-harness (reference t27-ecsm-core patterns)

| File | Machine | States | Terminal |
|------|---------|--------|----------|
| `specs/mesh/task_lifecycle.ecsm.t27` | task_lifecycle | Pending → Assigned → Working → Blocked → Done / Failed | Done, Failed |
| `specs/mesh/presence.ecsm.t27` | presence | Idle → Working → Blocked → Done / Offline | Done, Offline |

## State machine in t27os-ladder (ladder-reallm-head.mjs)

| Component | Behaviour | Fail-closed rule |
|-----------|-----------|------------------|
| `components/ladder/config/ladder-reallm-head.mjs` | NVIDIA → Zen → RealLM chain via OpenTrace `:4000/v1` | When all providers refuse → honest fail-closed error (never mask), circuit breaker 60 s after 2 refusals, concurrency cap 4 |

## Rule

No agent state or transition may be implemented in JS. All state machines are
`.t27` specs compiled by `t27c`. The harness and ladder reference the `.t27`
specs; they do not re-implement `on/when/do/within/goto/terminal` logic in
JavaScript.
