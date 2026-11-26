# NecroKernel-OS: Devpost Submission (Kiroween 2026 — Frankenstein Category)

**Tagline:** Self-healing process supervisor for AI agents that traps fatal runtime signals in a failing worker, synthesizes a bounded AST patch under 350ms, and resumes execution under the exact same process ID (PID) without losing session state.

- **Repository:** <https://github.com/fokrulanthro16-eng/necrokernel-os>
- **Live Interactive Dashboard:** <https://necrokernel-hypervisor.vercel.app>
- **Demo Video Walkthrough:** <https://youtu.be/gKrssHOq73M>

---

## Inspiration

Long-running AI agent workers hold in-memory session state, crypto contexts, and intermediate reasoning steps. When a worker hits a fatal runtime fault (null dereference, poisoned `NaN`/`inf` operand, out-of-bounds access, or division by zero), standard supervisors kill and restart the process, wiping that state. We wanted a supervisor that treats a failing worker like a patient: inspect the crash frame, synthesize a minimal bounded patch, hot-swap it into the live worker, and resume under the exact same OS PID.

## What it does

- **Hypervisor Engine (`engine/`):** A Python stdlib HTTP/SSE server (`127.0.0.1:8000`) supervising an isolated `multiprocessing` worker process via `os.waitpid`, `multiprocessing.shared_memory`, and `Pipe` IPC.
- **Fault Capture & Same-PID Reanimation:** Trapped `SIGFPE`, `SIGBUS`, and `SIGSEGV` handlers delivered to the worker's own PID (`os.kill`), plus `ZeroDivisionError` recovery, capture a structured dump, synthesize a bounded AST patch (`def patch(state):`, max 25 LOC, 350ms ceiling), and hot-swap it in-place so the worker PID never changes.
- **Live Control Panel (`dashboard/`):** A Next.js 14 (App Router), TypeScript, and Tailwind CSS telemetry dashboard streaming live SSE events (`state`, `fault`, `hook`, `steering`, `patch`, `inspect`, `mcp`, `pulse`). When no local `127.0.0.1:8000` daemon is attached, the hosted Vercel UI automatically switches to an interactive in-browser fault-injection simulator.

## How we built it

1. **Supervisor & Shared-Memory Worker:** Separate OS worker process with a seqlock-guarded `multiprocessing.shared_memory` heap frame and `Pipe` IPC.
2. **AST Mutation Sandbox:** Validates every synthesized patch against `.kiro/steering/` limits before and inside the worker: single `def patch(state):` function, `<= 25` non-blank/non-comment LOC, `<= 350ms` trace timeout, no `import`/`while`/`lambda`/`try`/`with`/dunder access, strict call allowlist, and blocked `*`, `**`, `<<`, `%` operators.
3. **MCP Gateway & Telemetry UI:** Stdio/HTTP MCP-compatible dispatcher (`read_crash_dump`, `inspect_memory_registers`, `inject_hotpatch`, `verify_process_health`) paired with the Next.js 14 SSE dashboard.

### Real vs. Simulated (Transparency Note)

- **Real:** Isolated `multiprocessing` worker OS PID, `os.waitpid`, `multiprocessing.shared_memory`, `Pipe` IPC, in-process `SIGFPE`/`SIGBUS`/`SIGSEGV` handlers via `os.kill` to the worker's own PID, `ZeroDivisionError` recovery, and same-PID hot-patching.
- **Simulated:** Hardware memory corruption is modeled via checked-accessor fault injection on the shared heap (CPython cannot resume a genuine hardware `SIGSEGV`), crash-dump registers are derived from Python execution frames, and the hosted Vercel UI falls back to a browser simulator when no local daemon is running.

## Kiro Technology Requirement (`.kiro/` Workflow)

`.kiro/` is load-bearing across development and runtime:

- **`.kiro/specs/`** (`reanimation_contract.spec.yaml`, `patch_verification.spec.yaml`): Defines formal recovery invariants (`INV-PID`, `INV-STATE`, `INV-HEAP`, `INV-BOUND`, `INV-CONTINUITY`, `INV-PROGRESS`), `epsilon_bytes: 16` heap drift tolerance, `max_cycles: 8`, and property-based test bounds.
- **`.kiro/steering/`** (`memory_safety_invariants.md`, `patch_synthesis_limits.md`): Read directly by `engine/agent_mesh.py` at runtime to enforce `MAX_LOC: 25`, `MAX_RUNTIME_MS: 350`, `EPSILON_BYTES: 16`, and `MAX_CYCLES: 8`.
- **`.kiro/hooks/`:** Includes Kiro IDE automation (`verify_pytest_on_edit.kiro.hook`) that runs `python -m pytest -v test_reanimation_cycle.py` whenever AST, signal, or spec files change, alongside hypervisor event-bus hook specs (`on_crash_intercept.json`, `post_reanimation_verify.json`) triggered after the worker's in-process Python signal/exception handler captures a fault.
- **`.kiro/mcp/`** (`necro_telemetry_mcp.json`): Declares the 4 MCP tools exposed by `engine/mcp_gateway.py`.

## Mathematical Invariants & Proof Metrics

Let `p` be the worker PID, `H` the canonical heap frame, `M(H)` its byte length, and `K` the faulting keys:
- `INV-PID`: `p_after == p_before`
- `INV-STATE`: `forall k not in K: H_after[k] == H_before[k]`
- `INV-HEAP-DRIFT`: `|M(H_after) - M(H_before)| <= 16`
- `INV-BOUND`: `loc(patch) <= 25` and `t(patch) <= 350 ms`
- `INV-PROGRESS`: interrupted task completes on re-execution

**Test Suite (`python -m pytest -v test_reanimation_cycle.py`):** `59 passed in 5.59s` (including all 3 Hypothesis property-based invariant tests and PyYAML spec validation).

**Measured Recovery (`python scripts/measure_recovery.py 50`, raw output in [`docs/assets/measured_recovery.json`](docs/assets/measured_recovery.json)):**
- **50 / 50** crash-and-reanimate cycles succeeded (`10` each of `null`, `nan`, `segv`, `sigbus`, `div0`) with **0 container restarts**.
- Worker PID remained **106** across all 50 fault cycles.
- `/hv/reanimate` HTTP round-trip latency: **3.11 ms** median, **3.89 ms** p95, **4.08 ms** max.

## What's next

- Implement an eBPF telemetry interceptor for kernel-level fault tracing alongside the Python signal/Pipe path.
- Add authentication and scoped tokens to the MCP gateway (`engine/mcp_gateway.py`).
- Extend the supervisor to coordinate multi-worker pools with per-worker shared-memory isolation.
