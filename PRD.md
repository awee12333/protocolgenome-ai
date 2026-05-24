# ProtocolGenome — Protocol Launch Intelligence

## Executive Summary

**Tagline:** AI intelligence engine for newly launched DeFi protocols.

**One-liner:** ProtocolGenome deploys 7 specialized agents (2 Deterministic + 5 LLM) in a coordinated pipeline for protocol launch intelligence — consuming 17M tokens/day for continuous autonomous operation.

**Domain:** Protocol Launch Intelligence
**Token Target:** 17M tokens/day
**Agents:** 7 (2 Deterministic + 5 LLM)
**Models:** mimo-v2.5 and mimo-v2.5pro

---

## Problem Statement

### The Problem
Current solutions in protocol launch intelligence are fragmented, tool-centric, and not designed for persistent autonomous agent operations. Teams need systems that combine deterministic controls with reasoning-heavy agent layers, but most products still assume a human operator is manually stitching workflows together.

### Target Users
- Crypto-native operations teams
- Protocol operators and treasury managers
- Agent builders and infrastructure teams
- Funds, DAOs, and market operators
- Security and compliance stakeholders

### Current Limitations
1. Poor separation between deterministic control and reasoning-heavy analysis
2. Wallet, payment, risk, and execution policies remain too manual
3. Existing dashboards are human-first rather than agent-first
4. No consistent token tracking per agent and per workflow
5. Limited auditability and post-hoc explainability for autonomous actions

---

## Architecture Design

```
[External Data / Events]
        |
        v
[Launch Scanner] --> [Contract Snapshotter]
        |
        v
[Tokenomics Analyst] --> [Quality Reviewer] --> ... --> [Research Copilot]
```

The first deterministic layer performs filtering, normalization, routing, and hard policy enforcement. Only high-value or ambiguous events are passed to MiMo reasoning agents. This short-circuit design improves safety and keeps token consumption aligned with economic value.

---

## Agent Specifications

### Agent 1: Launch Scanner (Deterministic)

**Purpose:** Track new protocol launches, chain deployments, and liquidity bootstraps.

**Input Model:**
```python
class Agent1Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent1Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** 0 (deterministic)
### Agent 2: Contract Snapshotter (Deterministic)

**Purpose:** Collect bytecode, ABIs, docs, and deployment metadata.

**Input Model:**
```python
class Agent2Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent2Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** 0 (deterministic)
### Agent 3: Tokenomics Analyst (LLM)

**Purpose:** Interpret supply design, emissions, unlocks, and incentive structure.

**Input Model:**
```python
class Agent3Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent3Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~3,400 tokens/call
### Agent 4: Quality Reviewer (LLM)

**Purpose:** Assess product maturity, docs quality, and operational readiness.

**Input Model:**
```python
class Agent4Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent4Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~3,400 tokens/call
### Agent 5: Risk Mapper (LLM)

**Purpose:** Highlight exploit surfaces, governance concentration, and trust assumptions.

**Input Model:**
```python
class Agent5Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent5Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~3,400 tokens/call
### Agent 6: Opportunity Ranker (LLM)

**Purpose:** Score protocols by attractiveness, novelty, and fit.

**Input Model:**
```python
class Agent6Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent6Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~3,400 tokens/call
### Agent 7: Research Copilot (LLM)

**Purpose:** Generate research memos and protocol comparison summaries.

**Input Model:**
```python
class Agent7Input(BaseModel):
    payload: Dict[str, Any]
    context: Dict[str, Any]
    config: Dict[str, Any]
```

**Output Model:**
```python
class Agent7Output(BaseModel):
    result: Dict[str, Any]
    confidence: float
    metadata: Dict[str, Any]
```

**Token Consumption:** ~3,400 tokens/call

---

## Token Consumption Plan

| Agent Type | Count | Calls/Day | Tokens/Call | Daily Tokens |
|------------|-------|-----------|-------------|--------------|
| Deterministic | 2 | 250,000+ events | 0 | 0 |
| LLM (mimo-v2.5) | 2 | 1,000 per agent | ~3,400 | ~8M |
| LLM (mimo-v2.5pro) | 3 | 1,000 per agent | ~3,400 | ~9M |
| **Total** | **7** | | | **17M tokens/day** |

Projected: weekly ~119M, monthly ~510M, yearly ~6205M tokens.

---

## Technical Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Models | mimo-v2.5 / mimo-v2.5pro | cost/performance split for routine vs critical reasoning |
| Backend | Python + FastAPI | API + orchestration + async event handling |
| CLI | Click + Rich | operator workflows and replay tooling |
| Storage | SQLite | local token accounting and state snapshots |
| Frontend | Single-file HTML | grant-friendly portable prototype |
| Chain/Data | web3.py + APIs | chain ingestion and policy enforcement |

---

## Implementation Roadmap

### Phase 1 — Core schemas and event ingestion
Build models, database, token tracker, deterministic routing layer.

### Phase 2 — MiMo reasoning agents
Implement all LLM agents with structured prompts and fallback logic.

### Phase 3 — API, CLI, and dashboard
Expose workflows through operator UI, REST endpoints, and status commands.

### Phase 4 — Simulation, metrics, and launch assets
Add replay, scenario tests, proof assets, and grant-ready demo outputs.

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Event throughput | 100k+ daily normalized events | ingestion logs |
| Agent decision latency | <3s for critical paths | latency tracker |
| False positive rate | <8% on routed alerts/actions | evaluation set |
| Token accounting coverage | 100% of LLM calls | SQLite token logs |
| Operator explainability | Full trace per workflow | audit screen |

---

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Excessive token burn | High | deterministic short-circuit + budget caps |
| Wrong autonomous action | High | approval policies + simulation + circuit breaker |
| Data inconsistency | Medium | source ranking + reconciliation layer |
| UX complexity | Medium | opinionated dashboard views and agent summaries |
| Infrastructure outage | Medium | fallback routes + retries + degraded mode |

---

## Grant Narrative

ProtocolGenome is well aligned with the current AI-agent + Web3 cycle because it turns an emerging narrative into a concrete multi-agent product. It justifies MiMo token allocation through persistent autonomous reasoning, operator-facing explainability, and measurable daily token demand tied to real workflows rather than generic chat usage.
