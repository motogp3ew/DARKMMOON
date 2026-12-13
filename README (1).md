# ASRAI: Security Research AI Platform

A multi-agent research platform I built as a cyber security researcher to support my day-to-day work. It takes a research question written in free text and turns it into a scoped plan, synthetic simulations, detection checks and a defensive report.

> **Status:** proof of concept. It works on synthetic data and local simulations only. It does not scan, attack or connect to target systems.

## Why I built it

Security research involves many repetitive steps: collecting intelligence, defining scope, threat modeling, designing test scenarios, checking detections and writing up findings. ASRAI brings these steps into one structured, repeatable workflow, so I can spend more time on judgment and less on overhead.

## Design principles

- **Defensive by design:** no live payloads, sockets or process execution in simulations.
- **Domain separation:** intelligence collection is isolated from the investigation pipeline.
- **Code-enforced limits:** the model cannot widen the research scope.
- **Fail closed:** a plan that does not pass validation never reaches simulation.
- **Local or cloud models:** Ollama, an OpenAI-compatible server, Google Gemini, or an offline mock.

## Architecture

```mermaid
flowchart TD
    U[Researcher: web console or API] --> I[Request analysis]
    subgraph A[Domain A: Threat intelligence]
        R[Research agent] --> S[(Intel store and vector index)]
    end
    subgraph B[Domain B: Investigation pipeline]
        I --> P[Planning]
        P --> V{Plan validated?}
        V -- No --> X[Investigation failed]
        V -- Yes --> SC[Scenario generation]
        SC --> SIM[Simulation]
        SIM --> TA[Threat analysis]
        TA --> AN[Analysis]
        AN --> REP[Defensive report]
    end
    S -. read only .-> P
```

## Components

| Component | Role |
|---|---|
| Web console (DARKMOON) | Submit requests, follow the agents live, browse intelligence and explore a 3D threat entity graph |
| API (FastAPI) | Receives requests and exposes investigation and intelligence data |
| Orchestrator | Controls the order of stages, tracks status and stops on failure |
| LLM provider layer | Switches between model backends through configuration |
| Simulation engines | Deterministic session-abuse and network-anomaly simulations |
| Detection rules | Eight local rules evaluated against synthetic logs |
| Stores | In-memory intelligence, vector and investigation data (reset on restart) |

## Investigation flow

1. **Submit:** I describe the question in free text, in any language.
2. **Understand:** the request is broken into objective, target, architecture, attacker profile and scope.
3. **Plan:** a threat model and a phased research plan are built and validated.
4. **Simulate:** approved phases become synthetic scenarios and are executed locally.
5. **Detect:** the resulting logs are checked against the detection rules.
6. **Report:** evidence, detection gaps and recommendations are summarized.

The console shows the progress and status of every stage.

## The agents

### Research agent (threat intelligence)
Runs one bounded collection cycle when explicitly triggered. It processes fixed synthetic sources, optionally validates findings with a local model, and stores them with embeddings for later retrieval. It cannot start or change an investigation.

### Request analysis (intake step)
Converts free text into a structured request, including requirements and assumptions. Scope values are clamped to safe limits in code. If the model is unavailable, conservative defaults are used.

### Planning agent
- Identifies attack surfaces and weak authentication signals.
- Builds a STRIDE / PASTA threat model with MITRE ATT&CK references.
- Retrieves relevant findings from the intelligence store (RAG).
- With Gemini, can also run limited public-web research.
- Produces 4–7 phases and revises them up to three times until they pass feasibility and scope checks.

### Scenario agent
Maps each approved phase to a session-abuse or network-anomaly scenario, with expected outcomes and safety constraints.

### Simulation agent
Runs each scenario on a deterministic engine and records synthetic logs, evidence and metrics. The same scenario produces reproducible results.

### Threat analysis agent
Evaluates the logs after the run and records detection gaps with severity and recommendation.

| Detection area | Severity |
|---|---|
| Impossible travel, privilege escalation attempts | Critical |
| Anomalous login time, brute force, data exfiltration, lateral movement, session hijacking | High |
| Protocol violations | Medium |

### Analysis agent
Summarizes what the simulations actually showed, without inferring unobserved activity.

### Reporting agent
Assembles the plan, outcomes, detection gaps and analysis into a final defensive review.

## Data and privacy

| Model backend | Where prompts go |
|---|---|
| Ollama | Stay on the local machine |
| OpenAI-compatible server | To the configured server |
| Gemini | **Sent to Google** |
| Mock | Nowhere (offline) |

Do not submit sensitive or organizational data when using a cloud model. Embeddings are always generated locally, and intelligence collection is unavailable while Gemini is selected.

## Quick start

1. Copy `.env.example` to `.env` and choose a model backend. Never commit API keys.
2. Start the server: `python -m app.main`
3. Open `http://127.0.0.1:8000/` (API docs at `/api/docs`).

## Current limitations

- Intelligence sources are synthetic fixtures, not live OSINT or dark-web feeds.
- Data is not persisted across restarts.
- Detection rules are simple pattern matching, not a SIEM or Sigma engine.
- Results support a researcher's judgment and do not replace testing in a real environment.

## License

MIT. See [LICENSE](LICENSE).
