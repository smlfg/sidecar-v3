# Sidecar v3

QA inspector for Claude Code's work behavior.

Sidecar monitors every tool call Claude Code makes and enforces documented work practices in real time — deterministically, with an optional LLM judge layer for richer evaluation.

Related: [sidecar-v1](https://github.com/smlfg/sidecar-v1) | [sidecar-v2](https://github.com/smlfg/sidecar-v2)

---

## Problem

Claude Code works fast. It also develops bad habits: re-reading the same files repeatedly, skipping research before implementation, making autonomous git commits, drifting from the original task. Standard prompting does not fix this — the instructions are forgotten within a few turns.

Sidecar sits between Claude Code's hooks and its context window and enforces work practices at the process level.

---

## Solution: Three-Layer QA

| Layer | Cost | Latency | What it does |
|---|---|---|---|
| Deterministic | $0 | ~1ms | Pattern detection, blocking gates, enforcement rules |
| Quick Judge | ~$0.0002/call | ~1-2s | LLM evaluates session behavior against coaching rules |
| Deep Judge | planned (v4) | — | Autonomous agent with knowledge base access |

**Layer 1** fires on every tool call. No LLM involved. Either a pattern is matched or it is not.

**Layer 2** (new in v3) runs selectively: when a detector fires and needs richer context, every ~6 turns as a periodic check, or when the session phase changes. A $0.05/day budget cap keeps costs negligible.

---

## What's New in v3

### LLM Judge (`llm_judge.py`, ~330 LOC)

An LLM-as-a-Judge that evaluates Claude Code session behavior against documented work practices.

**Three trigger types:**
- **Detector enrichment** — when a detector fires, the judge adds context instead of a generic warning
- **Periodic** — every ~6 turns, independent of detector state
- **Phase change** — advice when the session transitions between phases

**Providers (lazy-loaded):**
- MiniMax M2.5 — primary (fast, cheap, 8s timeout)
- Gemini Flash — fallback
- Ollama — local, no API key required

**BudgetTracker:** $0.05/day cap, resets daily at midnight. Dedup cache prevents redundant evaluations within the same session state.

### `coaching_rules.txt`

~59 lines of compressed work practices used as the judge's system prompt. Encodes the same rules as the deterministic layer, but in natural language for LLM evaluation.

### `practices.md`

Full best practices document — human-readable reference for the coaching rules.

### `llm_providers/` directory

Modular provider implementations: `minimax.py`, `gemini.py`, `ollama.py`. Swappable at runtime via `sidecar-ctl`.

### GUI updates

- Judge status, eval count, and daily budget displayed in the status tab
- `[JUDGE]` entries rendered in purple (`#cba6f7`) in the context tab

### New `sidecar-ctl` commands

```bash
sidecar-ctl judge status    # Show judge status, eval count, budget used
sidecar-ctl judge toggle    # Enable or disable the judge
sidecar-ctl judge provider  # Switch provider: minimax / gemini / ollama
```

---

## Architecture

```
Claude Code Hooks
    userpromptsubmit_bridge.py   (sync, UserPromptSubmit)
    posttooluse_bridge.py        (async, PostToolUse)
    pretooluse_bridge.py         (sync, PreToolUse — 6 gates)
          |
          v
    Unix Socket (/tmp/claude-sidecar.sock)
          |
          v
    sidecar.py  [asyncio daemon]
      |- RuleRegistry       22 rules, enable/disable/snooze
      |- PluginLoader       dynamic from rules/*.py, hot-reload via SIGHUP
      |- PhaseTracker       4 phases + tool window + phase history
      |- SessionWatcher     JSONL tailing, background thread
      |- ContextSelector    phase-based filtering
      |- SkillRecommender   keyword + phase matching, top-3
      |- LLM Judge (v3)     MiniMax M2.5 / Gemini Flash, budget-capped
          |
          v
    additionalContext -> Claude Code prompt

GUI Dashboard [GTK3, separate process]
    5 tabs + Judge status panel
```

### Detectors and Gates (v1/v2 base)

**9 PostToolUse detectors:** LOOP, READ-STORM, ERROR-CASCADE, DRIFT, YOLO, THRASH, STALL, ANTI-PATTERN, SKILL-SUGGEST

**6 PreToolUse blocking gates:** rm_rf, autonomous_git, secret_exposure, force_push, opencode_vague, wrong_provider

**5 enforcement detectors:** cli_first, autonomous_git, mcp_timeout_drift, reread_after_diff, gemini_not_first

All 22 rules can be enabled, disabled, or snoozed via `sidecar-ctl`.

### PhaseTracker

4 session phases: `exploration` → `implementation` → `testing` → `debugging`. Phase transitions trigger ContextSelector updates and (in v3) judge evaluation.

### ContextSelector

Injects ~20 lines of phase-relevant context per prompt instead of loading ~900 lines statically. Reduces permanent context overhead by ~60-80%.

### SessionWatcher

inotify-based JSONL tailing. Watches Claude Code's session file in a background thread and feeds tool call events to the daemon without polling.

---

## File Tree

```
sidecar.py              Core daemon (~1340 LOC)
llm_judge.py            LLM Judge (~330 LOC)
coaching_rules.txt      Judge system prompt
practices.md            Best practices reference
llm_providers/
  minimax.py
  gemini.py
  ollama.py
context_selector.py     Phase-aware context filtering
phase_tracker.py        4-phase tracking
plugin_loader.py        Dynamic plugin loading
rule_plugin.py          Plugin ABC
skill_recommender.py    Dynamic skill suggestions
session_watcher.py      JSONL tailing via inotify
sidecar-ctl             CLI control tool
voice_bridge.py         Voice input bridge
rules/
  research_first.py
  delegation_check.py
  git_safety.py
  session_limit.py
gui/
  main.py
  run.sh
  tabs/
services/               systemd units
```

---

## Setup

**Requirements:** Python 3.10+, GTK3 (for GUI)

**Install hooks** in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "UserPromptSubmit": [{"command": "python3 /path/to/userpromptsubmit_bridge.py"}],
    "PostToolUse": [{"command": "python3 /path/to/posttooluse_bridge.py"}],
    "PreToolUse": [{"command": "python3 /path/to/pretooluse_bridge.py"}]
  }
}
```

**Start the daemon:**

```bash
python3 sidecar.py
# or via systemd
systemctl --user enable sidecar && systemctl --user start sidecar
```

**Enable the LLM judge** (optional):

```bash
export MINIMAX_API_KEY=your_key     # primary provider
export GEMINI_API_KEY=your_key      # fallback provider
sidecar-ctl judge toggle
```

No API key needed if using Ollama as the provider.

**Start the GUI:**

```bash
bash gui/run.sh
```

---

## CLI Reference

```bash
sidecar-ctl status              # Daemon status
sidecar-ctl rules               # List all 22 rules with state
sidecar-ctl enable <rule>       # Enable a rule
sidecar-ctl disable <rule>      # Disable a rule
sidecar-ctl snooze <rule> <n>   # Snooze for n minutes
sidecar-ctl sessions            # List active sessions
sidecar-ctl findings            # Recent detector findings
sidecar-ctl dashboard           # Combined status JSON
sidecar-ctl reload              # Hot-reload plugins (also via SIGHUP)
sidecar-ctl log                 # Tail daemon log
sidecar-ctl context             # Live audit trail

sidecar-ctl judge status        # Judge status, eval count, budget
sidecar-ctl judge toggle        # Enable / disable judge
sidecar-ctl judge provider      # Switch provider
```

---

## Timeouts

| Component | Timeout |
|---|---|
| userpromptsubmit_bridge | 10s |
| pretooluse_bridge (hook) | 15s |
| MiniMax API call | 8s |

---

## License

MIT
