# Replay-Deck: Deterministic AI Agent Record, Replay & Fork Cassette Engine

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://python.org)
[![Dependencies](https://img.shields.io/badge/Dependencies-0%20Pip-emerald.svg)](#deliverables)
[![QA](https://img.shields.io/badge/QA%20Audit-100%25%20Pass-green.svg)](#deliverables)
[![License](https://img.shields.io/badge/License-As--Is%20Commercial-blueviolet.svg)](LICENSE)
[![Whop](https://img.shields.io/badge/Whop-Instant%20Access-cyan.svg)](https://whop.com/checkout/plan_6A9HWprxVF89a)

![Architecture Banner](banner.jpg)

> **Official Technical Specification & Architecture Hub**  
> **Instant Access & Full Uncompiled Source Code:** [Replay-Deck: Deterministic AI Agent Record, Replay & Fork Cassette Engine on Whop ($29 USD)](https://whop.com/checkout/plan_6A9HWprxVF89a)  
> **Interactive Portal & Documentation:** [https://sparkgrin-labs.github.io/articles/replay-deck.html](https://sparkgrin-labs.github.io/articles/replay-deck.html)

---

## Overview
Testing and debugging multi-step Python AI agents against live LLM APIs and external tools makes CI slow, flaky, and expensive. Non-deterministic sampling and upstream timeouts turn production bugs into Heisenbugs, ad-hoc dict mocks break on harmless timestamps or UUIDs, unscrubbed HTTP cassettes commit live Bearer/API keys to git, and debugging a failure at step 8 forces re-running steps 0-7 live. **Replay-Deck** provides deterministic record, offline replay, time-travel step forking, volatile-field canonical hashing, pre-write credential scrubbing, trajectory diffing, and SHA-256-sealed SQLite WAL & JSON cassettes in **100% Python 3.10+ Standard Library** (zero pip dependencies).

### Core Failure Modes Eliminated
| Failure Mode | Standard Live-API Tests / Naive Mocks | Replay-Deck Guarantee |
|---|---|---|
| **Heisenbug Non-Determinism & Live Token Burn** | Live CI runs flake on sampling drift and upstream errors while burning API spend on every PR | `@deck.llm`, `@deck.tool`, and `deck.call()` record responses, OpenAI/Anthropic/Ollama tokens, and raised exceptions for `~37.2 us/step` offline replay |
| **Brittle Mocks & Silent Trajectory Drift** | Static dict mocks break on UUIDs/timestamps or miss reordered/mutated tool calls | Volatile-key/UUID/ISO-timestamp hash scrubbing + 3 match modes (`STRICT_SEQUENCE`, `CANONICAL_HASH`, `NAME_SEQUENCE`) + `compare_cassettes()` & token/step budget gates |
| **Expensive Step-0 Re-Runs During Debugging** | A failure at step 8 forces re-running steps 0-7 live against LLMs and external tools | Time-travel `deck.fork(parent, from_step=k, new_cassette_id=child)` replays `0..k-1` offline, runs `k+` live (or via `step_overrides`), and seals child with `parent_sha256` |
| **Cassette Credential Leaks, Clock/RNG Drift & Tampering** | Raw cassettes commit live API keys to git; live `time.time()`/`uuid4()` break repeatability | Mandatory pre-write secret scrubbing (`sanitize_payload()`), deterministic `deck.now()`/`deck.uuid4()`/`deck.rng()`, and per-step SHA-256 chain + cassette seal verification |

### Quickstart Integration Snippet
```python
from replay_deck import ReplayDeck, DeckConfig

config = DeckConfig.from_json_file("replay-deck_config.json")

with ReplayDeck(config) as deck:
    @deck.llm("planner_llm")
    def call_llm(messages: list[dict]) -> dict:
        return {"content": "Calling fetch_order", "usage": {"prompt_tokens": 140, "completion_tokens": 32}}

    @deck.tool("fetch_order")
    def fetch_order(order_id: str) -> dict:
        return {"order_id": order_id, "status": "shipped"}

    # 1. Record once (secrets automatically scrubbed before SQLite/JSON write)
    with deck.record("order_refund_v1"):
        call_llm([{"role": "user", "content": "Check order ORD-42"}])
        fetch_order("ORD-42")

    # 2. Replay forever offline in CI (0 live calls, strict trajectory & token gates)
    with deck.replay("order_refund_v1", assert_complete=True, max_total_tokens=250):
        call_llm([{"role": "user", "content": "Check order ORD-42"}])
        fetch_order("ORD-42")

    # 3. Time-travel fork at step 1 to test a patched tool without re-running step 0 live
    with deck.fork("order_refund_v1", from_step=1, new_cassette_id="order_refund_v2"):
        call_llm([{"role": "user", "content": "Check order ORD-42"}])
        fetch_order("ORD-42")
```

### Transparent Capability Boundaries
- **What it IS:** Deterministic, zero-dependency Python 3.10+ record, replay, and step-forking cassette engine for wrapped LLM calls and agent tools, with volatile-field hashing, faithful exception replay, pre-write credential redaction, virtual clock/RNG helpers, trajectory diffing, SQLite WAL persistence, and SHA-256-sealed portable JSON cassettes.
- **What it IS NOT:** Not an LLM-as-a-judge semantic evaluator, not a kernel-level syscall or raw socket interceptor (intercepts Python callables via `@deck.llm`, `@deck.tool`, `deck.intercept()`, or `deck.call()`), and its pre-write scrubber uses deterministic key-name + regex/prefix rules rather than an ML DLP classifier.

### Empirical Benchmarks
- **Zero Pip Dependencies:** 100% Python 3.10+ Standard Library (`sqlite3`, `hashlib`, `json`, `re`, `threading`, `random`, `uuid`, `dataclasses`, `argparse`).
- **Deterministic Offline Replay (2,000 steps):** `~37.2 us/step` (`~26,900+ steps/sec`).
- **Full 5-Step SQLite WAL Record + Scrub + Seal + Verify (n=100, Windows NTFS):** `~0.59 ms` average (`~0.81 ms` p95, `~1,680+ cassettes/sec`).
- **Concurrency Safety:** 8-thread simultaneous SQLite WAL barrier stress completes 40 recorded + 40 replayed steps with 0 lock errors and verified SHA-256 step hash chains.
- **Test Suite:** 20/20 certified offline black-box assertion harness (100% pass).

---

## Deliverables in Paid Commercial Package ($29 USD)
Purchasing this standalone codebase grants perpetual, royalty-free commercial access to:
- **Full Uncompiled Source Code:** 100% Python Standard Library implementation.
- **Certified QA Test Harness:** Standalone assertion suite verifying all edge cases.
- **Schema & Configurations:** Production-ready JSON configuration schemas.
- **Lifetime As-Is Commercial License:** Modify, inspect, and embed in unlimited individual and commercial deployments.

**[Download Complete Codebase on Whop ($29 USD)](https://whop.com/checkout/plan_6A9HWprxVF89a)**

---

## Legal & License Terms
Distributed under the **As-Is (No Support Included)** Commercial License by **Open Automation Collective / Sparkgrin@Labs**.  
The software is provided 'as is', without warranty of any kind. This purchase grants lifetime source code access for individual/commercial deployment. No ongoing maintenance, feature requests, or technical support tickets are included.
