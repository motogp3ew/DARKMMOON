# Autonomous Security Research AI (ASRAI)

A modular, async-native security research platform with **strict domain separation** between threat intelligence gathering and simulation orchestration pipelines.

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Domain A: Threat Intel Scout              │
│  (Async Background Worker - Out-of-Band)                     │
│                                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │ ResearchAgent                                        │  │
│  │ • Reads configured feed adapters (currently synthetic)│  │
│  │ • Uses a dedicated local Ollama provider               │  │
│  │ • Writes findings to intel DB and vector RAG index     │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ (Read-Only Access)
┌─────────────────────────────────────────────────────────────┐
│              Centralized Threat Intel Database               │
│         (Populated by Domain A, Queried by Domain B)         │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│            Domain B: Simulation & Orchestration Pipeline     │
│                  (On-Demand Execution)                        │
│                                                             │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ Planning │→ │ Scenario     │→ │ Simulation Engine   │   │
│  │ Agent    │  │ Agent        │  │ (Deterministic)     │   │
│  └──────────┘  └──────────────┘  └─────────────────────┘   │
│       ▲              │                   │                  │
│       │              ▼                   ▼                  │
│  ┌──────────┐  ┌──────────────┐  ┌─────────────────────┐   │
│  │ Threat   │→ │ Analysis     │→ │ Reporting Agent     │   │
│  │ Analysis │  │ Agent        │  │                      │   │
│  │ Agent    │  └──────────────┘  └─────────────────────┘   │
│  └──────────┘                                              │
└─────────────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites

- Python 3.12+
- Git (for cloning)
- Optional: Ollama running locally for the isolated Research Agent (models: `llama3.2` and `nomic-embed-text`)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/asrai.git
cd asrai

# Install dependencies
pip install -e ".[dev]"
```

### Running the Platform

#### Using Mock Provider (No External Dependencies)

Perfect for development and testing:

```bash
python -m app.main run
```

This will execute a demo investigation pipeline using simulated data.

#### Using Ollama

Requires Ollama running with a model loaded (e.g., `llama3.2`, `mistral`):

```bash
# or set DEFAULT_LLM_PROVIDER=ollama in ops/.env (see below)
export DEFAULT_LLM_PROVIDER=ollama
export OLLAMA_BASE_URL=http://localhost:11434
python -m app.main run
```

#### Choosing the model backend (`.env`)

Configuration lives in **`ops/.env`** (copy `.env.example`; the file is git-ignored). Real environment variables still take precedence over the file. Change `DEFAULT_LLM_PROVIDER` and restart the server:

| value | backend | where prompts go |
|---|---|---|
| `ollama` (alias `local`) | local Ollama server (`OLLAMA_BASE_URL`, `OLLAMA_MODEL`) | stay on this machine |
| `gemini` (alias `google`) | Google Gemini (`GEMINI_API_KEY`, `GEMINI_MODEL`) | **sent to Google** |
| `mock` | deterministic offline provider | nowhere |

```ini
# ops/.env - use Gemini
DEFAULT_LLM_PROVIDER=gemini
GEMINI_API_KEY=<paste your key here>      # create one at https://aistudio.google.com/apikey
GEMINI_MODEL=gemini-2.5-flash             # a 404 "no longer available" means Google retired it: pick another model

# ops/.env - use a local model instead
# DEFAULT_LLM_PROVIDER=ollama
```

The header shows `LLM link stable · gemini · cloud` (or just the provider name when local). Never commit the key or paste it into chat; if one leaks, revoke it and create a new one. With Gemini selected, the Planning agent runs up to three Google Search research rounds and can read cited public HTTPS advisories through URL Context; Google may bill for grounded search usage. The intake, architecture details, search prompts, and research context are sent to Google; user-supplied target URLs are never fetched. Research ends when cross-checked defensive evidence is sufficient or the iteration limit is reached, and its findings/gaps are included in investigation planning metadata. Ollama/Mock do not run online research and record that limitation. Embeddings for RAG always stay local (Ollama), and the separate Research agent keeps its local-only guardrail, so `POST /api/intel/collect` returns 503 while Gemini is selected. Behind a TLS-inspecting corporate proxy (`CERTIFICATE_VERIFY_FAILED`)? Set `SSL_CERT_FILE=C:\path\to\corp-root.pem` in `.env` rather than disabling verification.

#### Using LM Studio or OpenAI-Compatible Server

```bash
export DEFAULT_LLM_PROVIDER=openai_compat
export OPENAI_COMPAT_BASE_URL=http://localhost:1234/v1
export LLM_DEFAULT_MODEL=mistral
python -m app.main run
```

### API Usage

Start the FastAPI server:

```bash
python -m app.main
```

Visit `http://127.0.0.1:8000/` for the frontend and `http://127.0.0.1:8000/api/docs` for interactive API documentation.

The dashboard follows a tactical-tile layout: a status strip (threat score and investigation counters), then four tiles — threat-intel repository search, the 3D threat cluster visualizer, the agent pipeline sandbox (process tree, activity map, live event stream) and the insights feed with an event-volume chart — above the latest investigations, quick actions and platform health. The cluster visualizer is an interactive 3D entity graph (drag to rotate, scroll to zoom, hover/click nodes to inspect, double-click to fly to a node). Everything shown is derived from the investigation API; the threat score is the weighted sum of reported detection gaps, and insights are rule-derived rather than model output. WebGL is required for the graph; the rest of the UI works without it.

The Agent flow view includes a cyber-intel hologram: a projected globe whose orbit rings are the five pipeline stages (a satellite races round the ring of a running stage, finished stages turn white, failed ones red), with threat entities from the investigation (hosts, IPs, CVEs, MITRE references, detection gaps) rising from its surface as spikes joined by pulsing arcs. Drag to rotate, scroll to zoom, hover or click a spike to inspect it. The pipeline above it is a horizontal lane (left to right); every stage the run has reached (running, finished or failed) emits red shockwaves and trembling red sparks, a stage that has just finished fires a larger burst, and pending stages stay quiet (`static/js/flowfx.js`, driven by the real stage states).

#### Threat intelligence

```bash
curl "http://127.0.0.1:8000/api/intel"                           # sources + stored findings (read-only)
curl -X POST "http://127.0.0.1:8000/api/intel/collect"           # one research cycle over the approved synthetic sources
```

`POST /api/intel/collect` runs the existing Research agent with the configured LLM provider (mock, or Ollama on loopback only), is rate limited, and the intel store is capped at 300 findings per session.

The **Intelligence** tab reads the same stored records through a filtered, paginated endpoint. Source types are normalized to `osint` or `darkweb`; severity and date bounds are optional, and the response includes whole-store KPI aggregates:

```bash
curl "http://127.0.0.1:8000/api/intelligence?source_type=darkweb&severity=high&start=2025-01-01T00:00:00Z&end=2025-02-01T00:00:00Z&search=CVE&page=1&page_size=25&sort_by=timestamp&sort_order=desc"
curl "http://127.0.0.1:8000/api/intelligence/{persistent_id}"
```

The current collector sources are synthetic fixtures and the runtime store is in-memory (capped per session); it does not ingest live OSINT or dark-web data and records do not survive a process restart.

#### Start an Investigation (free text)

The console has a single box: write the request in your own words (any language). The server answers immediately and then runs the whole chain in the background:

1. **Request analysis** (`app/intake.py`) - the LLM splits the text into requirements, target, architecture, attacker profile and scope, combined with the platform protocol (synthetic/local only, conservative limits). Scope values are clamped in code, so the model cannot widen them. If the model is unavailable or answers off-format, protocol defaults are used and the run continues.
2. **Agent chain** (`Orchestrator.PIPELINE`) - planning → scenario generation → simulation → threat analysis → analysis → reporting. A plan that fails scope validation stops the run with status `failed` and the reason in `error`.

```bash
curl -X POST "http://127.0.0.1:8000/api/investigations/submit" \
  -H "Content-Type: application/json" \
  -d '{"request": "Our staging Django 4.2 shop behind nginx may keep session tokens alive after logout. Check if they can be reused and which detections would catch it."}'
```

Poll `GET /api/investigations/{id}`: `status` moves `intake → planning → scenario_generation → simulating → analyzing → reporting → completed`; `request_analysis` holds the extracted requirements and `pipeline` the per-stage progress.

#### Start an Investigation (structured, planning only)

The older endpoint takes the fields explicitly and only runs the planning stage:

```bash
curl -X POST "http://127.0.0.1:8000/api/investigations/start" \
  -H "Content-Type: application/json" \
  -d '{
    "objective": "Validate session token integrity",
    "target_metadata": {"system_id": "prod-web-01"},
    "architecture_info": {"framework": "django", "version": "4.2"},
    "scope_constraints": {"max_concurrent_users": 50}
  }'
```

#### Get Investigation State

```bash
curl "http://127.0.0.1:8000/api/investigations/{investigation_id}"
```

## 📁 Project Structure

```
ops/
├── backend/
│   ├── app/                      # Python API and investigation pipeline
│   └── tests/                    # Backend tests
├── frontend/
│   ├── console.html              # DARKMOON Command Center UI (amber tactical HUD)
│   └── static/
│       ├── img/                  # DARKMOON logo assets (emblem, topbar mark, favicon)
│       ├── css/hud.css           # HUD theme (glass panels, scanlines, parallax)
│       └── js/                   # console.js (views/state), hud.js (graph model,
│                                 # threat score, terminal), graph3d.js (Three.js graph),
│                                 # hologram.js (cyber-intel globe for the Agent flow view),
│                                 # flowfx.js (shockwave/spark animation over the flow lane),
│                                 # vendor/three.bundle.js (tree-shaken Three.js, no build step)
├── demo.py                       # Scripted demo against a running server
├── .env.example                  # configuration template (copy to .env; .env is git-ignored)
├── pyproject.toml                # Python project configuration
├── README.md                     # This file
└── CLAUDE.md                     # Development guide
```

## 🧠 Core Components

### State Schemas (`app/schemas.py`)
Pydantic-free DTOs and state models for all data contracts:
- `InvestigationState`, `ObjectiveRequest`, `ResearchFinding`
- `SimulationScenario`, `DetectionGap`, `LLMRequest/Response`

### LLM Provider Abstraction (`app/llm_provider.py`)
Clean interface for local model execution:
- **OllamaProvider** - Production implementation using Ollama API
- **MockProvider** - Deterministic testing without external dependencies

### Simulation Engine (`app/simulation_engine.py`)
Deterministic, isolated execution environments:
- `SessionAbuseEngine` - Token hijacking, session fixation simulation
- `NetworkAnomalyEngine` - Traffic pattern and anomaly analysis
- Cryptographically-seeded deterministic randomness for reproducibility

### Detection Rules (`app/simulation/detection_rules.py`)
Real-time log evaluation engine with 8 pre-defined rules:
- Anomalous login time, impossible travel, brute force patterns
- Privilege escalation, data exfiltration, lateral movement detection

### Orchestrator (`app/orchestrator.py`)
Central coordinator maintaining strict domain separation:
```python
async def start_investigation(objective_request: ObjectiveRequest) -> str:
    """Initiate a new investigation and trigger the pipeline."""
```

### Modular Agents
Each agent has a dedicated module and a bounded `execute()` cycle. The orchestrator dispatches tasks through `app/agent_registry.py`; `app/agents.py` remains a compatibility facade for existing imports.

| Agent | Module | Responsibility |
|-------|--------|----------------|
| Research | `app/research_agent_runtime.py` | Dedicated Ollama client; writes findings to intel storage and vector RAG |
| Planning | `app/planning_worker.py` + `app/planning_agent.py` | Create and scope-validate phased plans |
| Scenario generation | `app/scenario_agent.py` | Map plan phases to synthetic simulation cases |
| Simulation | `app/simulation_agent.py` | Run local deterministic simulation engines |
| Threat analysis | `app/threat_analysis_agent.py` | Evaluate simulation logs against detection rules |
| Analysis | `app/analysis_agent.py` | Summarize observed evidence and detection outcomes |
| Reporting | `app/reporting_agent.py` | Format investigation state into a review report |

Agent loops are task-scoped, not continuously polling workers. Scenario generation and execution in the default dispatcher are constrained to synthetic local simulation data.

The Research agent owns a separate `OllamaProvider` and does not reuse the orchestrator's LLM instance. Its endpoint is restricted to loopback (`localhost`/`127.0.0.1`/`::1`); tasks cannot provide target URLs, IPs, domains, commands, or scripts. The agent accepts only a safe cycle ID and fixed synthetic source labels, performs no target access or process execution, and writes findings/embeddings to the intel store and vector index. It defaults to `http://localhost:11434`, `llama3.2` for analysis, and `nomic-embed-text` for embeddings; configure `OLLAMA_BASE_URL`, `RESEARCH_LLM_MODEL`, and `OLLAMA_EMBEDDING_MODEL` as needed. Source adapters remain synthetic placeholders, and both stores are in-memory in this POC, so they reset when the process restarts.

### Persistence Layer (`app/Persistence.py`)
Domain-separated storage interfaces:
- `ThreatIntelDatabase` - Research writes; Planning reads
- `InvestigationStore` - Long-term persistence across sessions  
- `VectorStoreInterface` - In-memory cosine-similarity index used by the Research-to-Planning RAG path in this POC

## 🔒 Domain Separation Guarantees

### Domain A (Threat Intel Scout)
- **Operational Mode**: Bounded research cycle invoked through its own agent module
- **Sources**: Feed adapters are synthetic placeholders; no external or dark-web crawling is enabled
- **LLM Usage**: Uses a private local Ollama client, separate from the orchestration provider
- **Writes**: Stores validated findings and local embeddings in `ThreatIntelDatabase` and `VectorStoreInterface`
- **Isolation**: Does not mutate investigation state or message other agents directly

### Domain B (Simulation Pipeline)  
- **Operational Mode**: On-demand execution triggered by user/API request
- **Communication**: Planning retrieves keyword and vector matches from the Research RAG stores
- **Execution**: Deterministic simulations in isolated environments
- **LLM Usage**: Strategy generation, analysis synthesis, report formatting only

## 📊 Investigation Flow Example

```python
from app.llm_provider import MockProvider
from app.orchestrator import orchestrator
from app.schemas import ObjectiveRequest

# Initialize with mock provider for testing
orchestrator = Orchestrator(llm_provider=MockProvider())

obj_request = ObjectiveRequest(
    objective="Validate session token integrity",
    target_metadata={"system_id": "prod-web-01"},
    architecture_info={"framework": "django"},
    scope_constraints={"max_concurrent_users": 50}
)

# Start investigation (triggers full pipeline)
investigation_id = await orchestrator.start_investigation(obj_request)
state = await orchestrator.get_investigation(investigation_id)

print(f"Status: {state.status}")           # 'completed'
print(f"Scenarios: {[s.type.value for s in state.scenarios]}")  # ['session_abuse']
print(f"Results: {len(state.simulation_results)} simulations executed")
```

## 🔧 Development

### Running Tests

```bash
pytest tests/ -v --tb=short
```

Tests use the mock provider by default for deterministic results.

### Code Style & Linting

```bash
# Format code
black .

# Run linter
ruff check .

# Type checking (optional)
mypy src/
```

## 🌐 Extending the System

### Adding a New Simulation Engine

```python
from app.simulation_engine import SimulationEngine, registry

class CustomEngine(SimulationEngine):
    @property
    def name(self) -> str:
        return "custom"

    async def execute(self, scenario, context):
        # Implement deterministic logic here
        pass

registry.register(CustomEngine())
```

### Adding a New Detection Rule

```python
from app.simulation.detection_rules import DEFAULT_RULES, DetectionRule

DEFAULT_RULES.add_rule(DetectionRule(
    rule_id="custom_rule",
    name="Custom Pattern Detection",
    description="Detects X pattern in logs",
    severity=DetectionSeverity.HIGH,
    conditions=[{"field": "keyword", "operator": "contains", "value": "X"}],
    min_occurrences=2
))
```

### Adding a New Agent Role

```python
from app.agents import BaseAgent, AGENT_REGISTRY
from app.schemas import AgentRole

class CustomAgent(BaseAgent):
    @property
    def role(self) -> AgentRole:
        return AgentRole.CUSTOM

    async def execute(self, investigation_id, task):
        # Implement task logic
        pass

AGENT_REGISTRY[AgentRole.CUSTOM] = CustomAgent()
```

## 📚 Documentation

- [Complete Architecture Guide](app/COMPLETE_ARCHITECTURE.md) - Full system design and data flows
- [Quick Architecture Overview](app/ARCHITECTURE.md) - High-level component summary

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes following the code style guidelines
4. Run tests: `pytest tests/`
5. Submit a pull request

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
