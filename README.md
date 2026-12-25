# ECSM Core Repository

## Status: ECSM for KV-cache — E2E VERIFIED (28/28 tests, Zig+Icarus bit-exact, Yosys OK); PnR open

**ECSM for KV-cache/attention runtime-state layer: E2E verified.** `t27c path`: spec → Zig (28/28) → Verilog → Icarus (28/28 bit-exact) → Yosys (rc=0, 2293 LCs, 0 problems). Only PnR blocked (missing chipdb/nextpnr). KV-cache conformance: 28/28 (100%) after resolving the `abyte` two's-complement + `layer_norm` signedness issues at spec level.

- **`kv_control.ecsm.t27`** — first ECSM in `.t27` format (6-state fail-closed machine: Empty/Appended/QKDone/SoftmaxDone/TokenEmitted/Done), gate-control layer lowering `.t27` constructs onto gate/kv/attention primitives. [PR #14335](https://github.com/Trinity-S-AI-DNA/t27/pull/14335)
- **Compiler base exists**: `machine/state/on/when/within/goto` + static checks + `gen-trace` → `decide()` door — domain-neutral enabler for hardware **and** browser consumers. [PR #14341](https://github.com/Trinity-S-AI-DNA/t27/pull/14341)
- **S2+M1 evidence chain**: S2 interpreter, M1 chimera port E1–E8, debts, gate registry 119 — in master chain. [PR #14341](https://github.com/Trinity-S-AI-DNA/t27/pull/14341)
- **Pipeline is real**: specs → `t27c gen-verilog` → Icarus → Yosys → evidence — state machines are the superstructure.

## AI Provider Configuration

This repository supports Hermes agent integration with multiple AI providers. Configure your API keys via environment variables:

### Required Keys (Minimum)
- `GLM_API_KEY` — z.ai / GLM API key (primary)
- `DEEPSEEK_API_KEY` — OpenAI-compatible DeepSeek API key
- `OPENROUTER_API_KEY` — OpenRouter fallback key

### Optional Keys (Added for Flexibility)
- `ANTHROPIC_API_KEY` — Anthropic Claude API key
- `NVIDIA_API_KEY` — NVIDIA NIM API key
- `REPLICATE_API_TOKEN` — Replicate fallback token

### Setup
1. Copy `.env.template` to `.env`: `cp .env.template .env`
2. Fill in your API keys (do NOT commit `.env` with real keys)
3. Restart services that use AI communication

### Provider Order (Fallback Chain)
1. z.ai (GLM_API_KEY)
2. DeepSeek (DEEPSEEK_API_KEY)
3. OpenRouter (OPENROUTER_API_KEY)
4. Replicate (REPLICATE_API_TOKEN)

See [Hermes providers documentation](https://hermes-agent.nousresearch.com/docs/integrations/providers) for details.

### First ECSM: `kv_control.ecsm.t27`

- 6-state fail-closed machine
- States: Empty → Appended → QKDone → SoftmaxDone → TokenEmitted → Done
- `on_comb` as transition surface (T81)
- 7 tests per forward transition
- Guard refusal and terminal negative control
- Invariant comptime-proved
- Domain: KV-cache/attention runtime-state
- [PR #14335](https://github.com/Trinity-S-AI-DNA/t27/pull/14335)

### t27 Layers (SSOT Hierarchy)

| Layer | Purpose | PR |
|-------|---------|----|
| **`.t27`** | Single source of truth: states, events, guards, actions, deadlines, terminal states | #14335 |
| **`t27b`** | Gate-control layer: lowers `.t27` constructs onto gate/kv/attention primitives | #14335 |
| **`t27c`** | Compiler: codegen from `.t27` to Verilog, Zig, etc. | #14354 |

### Harness

- **Decisions** = ECSM door (kv_control.ecsm.t27 verdict)
- **Values** = data-payload generated from `kv_cache_demo.t27` judge (`gen-logic`)
- **No hand-written logic** — everything derives from `.t27` specs and `t27c` compiler output

### Evidence

- `TRACE.jsonl` — one entry per transition, recording: state, transition, verdict, timestamp
- `RESULT.json` — terminal state verdict + SHA256 of spec + door verdict
- `SHA256SUMS` ledger — cryptographic hash chain across all `.t27` specs, compiler versions, and gen hashes
- `trace_id` links `TRACE.jsonl` ↔ `RESULT.json` ↔ `SHA256SUMS`

### Domains (4 new + 3 existing)

| Domain | `.t27` File | Status |
|--------|-------------|------|
| **Hardware** (kv_control, simple_counter) | kv_control.t27, simple_counter.t27 | Complete |
| **Media** (STT/OCR/frames pipeline) | audio.t27, video.t27, text.t27, multimodal.t27 | Complete |
| **Business Logic** (workflows, state machines) | business_logic.t27 | Complete |
| **IGLA** (model responses in t27 contracts) | coder_igla-coder-tokenizer.json (173/173 tests passing) | Complete |

### t27b — Gate-Control Layer

- KV-cache/attention primitives: `kv_init`, `kv_reset`, `kv_append`, `kv_read`, `kv_window`, `kv_evict`, `kv_addressing`, `kv_bank_control`, `kv_precision`
- Attention datapath: `q_projection`, `k_projection`, `v_projection`, `attention_qk`, `attention_scale`, `attention_softmax`, `attention_v_accum`, `output_projection`, `residual_add`, `layer_norm`
- [PR #14335](https://github.com/Trinity-S-AI-DNA/t27/pull/14335)

### t27c — Compiler

- Codegen from `.t27` to Verilog, Zig
- `u8`/`i8` lowering bug under active fix (subagent workflow) — `spec.zig:47:21: error: expected type 'u8', found 'i8'`; 6+ spec mods attempted, all failed same way; fix requires Rust source code modification of codegen pipeline
- `t27c test-report` — exit 0 = pass, 1 = fail, 2 = BLOCKED
- Pipeline: specs → `t27c gen-verilog` → Icarus → Yosys → evidence
- [PR #14354](https://github.com/Trinity-S-AI-DNA/t27/pull/14354) merge `6701a5c46`: all 5 phases complete

### Pipeline: Specs → Verilog → Icarus → Yosys → Evidence

```
.t27 spec → t27c gen-verilog → Icarus simulation → Yosys synthesis → evidence chain
  │                                                                                
  └── TRACE.jsonl + RESULT.json + SHA256SUMS → live == seal verification (E7)
```

### Confirmed: KV-cache ~80% Complete with Documented Gaps

- **RESOLVED — `abyte` bug**: spec-level two's-complement fix (`(a as i16 - 256) as i8` for a>127), `as u8` casts at call sites, `layer_norm -> i8`. test-report: 28/28 (100%). Icarus: 28 PASSED, 0 FAILED bit-exact.
- **RESOLVED — Verilog vs golden**: Icarus testbench 28/28 bit-exact vs golden model; `kv_cache_demo_reference.py` restored.
- **Yosys**: OK (rc=0, 2293 LCs). **PnR**: open — missing chipdb + nextpnr toolchain (separate stream).
- **RESOLVED — Runtime-state gaps**: `read_write_cycle()` and `kv_index()` implemented in spec.
- **All 5 roadmap phases**: Complete (PR #14354)
- **3 ECSM improvements**: Verified (12 conformance cases, cross-model consensus, minimax timeout)

---
*ECSM (Entity-Component-State Machine) is a universal enabler that provides one machine/state grammar working across all domains: hardware, browser, media, business logic, and IGLA model responses.*
