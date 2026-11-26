# NecroKernel-OS

**Live Interactive Dashboard:** https://necrokernel-hypervisor.vercel.app  
**Demo Video Walkthrough:** https://youtu.be/gKrssHOq73M  

Self-healing process supervisor for AI agents (**Kiroween 2026 — Frankenstein Category**). Traps fatal runtime signals in a failing worker, synthesizes a bounded AST patch under 350ms, and resumes execution under the exact same process ID (PID) without losing session state.

---

## Real vs. Simulated (Transparency Note)

### Real
- **Isolated OS Worker Process:** Separate Python `multiprocessing` worker with its own OS PID, supervised via `os.waitpid`.
- **Shared Memory & IPC:** Real `multiprocessing.shared_memory` heap and `Pipe` IPC channel between supervisor and worker.
- **In-Process Signal Handling:** Trapped `SIGFPE`, `SIGBUS`, and `SIGSEGV` handlers delivered to the worker's own PID (`os.kill`), plus runtime arithmetic fault recovery (`ZeroDivisionError`).
- **Same-PID Hot-Patching:** Patched functions are swapped into the live worker frame so the PID remains identical before and after recovery.

### Simulated
- **Hardware Memory Corruption:** Invalid memory reads are modeled via checked-accessor fault injection on the shared heap rather than triggering an unrecoverable CPython segfault.
- **Register Dumps:** Crash dump registers and instruction pointers are derived from Python execution frames.
- **Cloud Dashboard Fallback:** The hosted Vercel UI connects to a local `127.0.0.1:8000` hypervisor daemon when running locally, and automatically switches to an interactive fault-injection simulator in the browser when no local daemon is attached.

---

## Architecture

```text
 task() --fault--> [capture frame] --> [Kiro Steering Check] --> Inspector --> Synthesizer
    ^                                                                               |
    |                               same PID, no reboot                             v
    +------------- re-execute <-- verify heap <-- Reanimator <-- validated patch (<=25 LOC)
```

- **Hypervisor Engine (`engine/`):** Stdlib HTTP/SSE server (`127.0.0.1:8000`), worker supervisor, shared-memory state store, AST mutation sandbox, and MCP-compatible RPC dispatcher.
- **Live Control Panel (`dashboard/`):** Next.js 14 (App Router), TypeScript, and Tailwind CSS dashboard streaming live SSE telemetry (`state`, `fault`, `hook`, `steering`, `patch`, `inspect`, `mcp`, `pulse`) with interactive fault triggers.
- **Kiro Workflow (`/.kiro/`):** Spec-driven architecture (`specs/`), runtime patch guardrails (`steering/`), automated `pytest` verification triggers (`hooks/`), and MCP tool schemas (`mcp/`).

---

## Repository Layout

| Path | Purpose |
| :--- | :--- |
| `.kiro/specs/` | Recovery state-machine specs, PID continuity invariants, and test bounds |
| `.kiro/steering/` | Safety rules enforced during development & runtime (max 25 LOC, 350ms ceiling) |
| `.kiro/hooks/` | Kiro IDE automation hooks triggering `pytest` verification on file edits |
| `.kiro/mcp/` | MCP tool schemas for crash-dump inspection and patch injection |
| `engine/` | Supervisor daemon, worker process, signal handlers, AST sandbox, and MCP gateway |
| `dashboard/` | Next.js 14 + Tailwind CSS live telemetry dashboard |
| `test_reanimation_cycle.py` | End-to-end deterministic verification suite |
| `scripts/measure_recovery.py` | Recovery latency and PID-continuity measurement script |
| `docs/assets/measured_recovery.json` | Raw output from 50-cycle local recovery verification |

---

## Patch Safety Sandbox

Every synthesized patch must satisfy strict rules read from `.kiro/steering/` at runtime:
- Single `def patch(state):` entry point, capped at **25 lines of code**.
- No `import`, `while`, `lambda`, `try`, `with`, or dunder attribute access.
- Function calls restricted to a strict safe allowlist; multiplicative/shift operators (`*`, `**`, `<<`, `%`) blocked to prevent memory/CPU blowups.
- Execution strictly bounded by a **350ms** trace timeout.

---

## Quick Start

### 1. Run the Hypervisor Engine & Verification Suite
```bash
pip install -r requirements.txt
python -m pytest -v test_reanimation_cycle.py
python -m engine.server        # Starts daemon on http://127.0.0.1:8000
```

### 2. Trigger a Crash & Reanimation Cycle
```bash
curl http://127.0.0.1:8000/health
curl -X POST http://127.0.0.1:8000/hv/crash -H "Content-Type: application/json" -d '{"kind":"div0"}'
curl -X POST http://127.0.0.1:8000/hv/reanimate
```

### 3. Run the Live Dashboard Locally
```bash
cd dashboard
npm install
npm run dev        # Opens http://localhost:3000 (set NEXT_PUBLIC_NECRO_API if needed)
```

### 4. Docker Compose (Local Loopback)
```bash
docker compose up --build
```

---

## Measured Recovery Output

Running `python scripts/measure_recovery.py 50` against a local hypervisor instance (raw data in `docs/assets/measured_recovery.json`):
- **50 / 50** crash-and-reanimate cycles succeeded with **0 container restarts**.
- Worker PID remained identical (**PID 106**) across all 50 fault cycles.
- `/hv/reanimate` HTTP round-trip latency: **3.11 ms** median, **3.89 ms** p95, **4.08 ms** max.

---

## License

MIT License — Copyright (c) 2026 FOKRUL ISLAM.
