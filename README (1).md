# ASRAI: Security Research AI Platform

A multi-agent platform I built as a cyber security researcher. It turns a research question into a scoped plan, synthetic simulations, detection checks and a defensive report.

## Agents

### 1. Research
Runs a bounded threat intelligence collection cycle, isolated from investigations.

- **Controlled collection:** processes approved synthetic sources and rejects tasks containing targets, commands or payloads.
- **Finding validation:** optionally validates findings with a local model.
- **Intelligence indexing:** stores findings and embeddings for later retrieval.

### 2. Planning
Turns the research question into a validated research plan.

- **Attack surface mapping:** analyzes the described architecture for attack surfaces and weak authentication signals.
- **Threat modeling:** applies STRIDE and PASTA with MITRE ATT&CK references.
- **Research and validation:** retrieves relevant intelligence (with optional public research via Gemini) and checks each plan for scope and viability.

### 3. Scenario
Maps each approved phase to a session-abuse or network-anomaly scenario, with expected outcomes and safety constraints.

- **Attack hypothesis generation:** forms diverse hypotheses about how an attacker could exploit a threat or capability to achieve malicious goals.
- **Attack scenario development:** builds detailed scenarios describing attacker actions, required conditions, permissions and objectives.
- **Attack path analysis:** identifies and builds possible attack paths, including entry points, attacker progression, access expansion and goal achievement.

### 4. Simulation
Runs the scenarios safely, without touching live systems.

- **Session abuse simulation:** tests fixation, hijacking and concurrent-session conflicts with synthetic tokens.
- **Network anomaly simulation:** generates normal and anomalous traffic patterns.
- **Evidence collection:** records reproducible logs, evidence and metrics.

### 5. Threat analysis
Checks the simulation logs for detection gaps.

- **Rule evaluation:** applies eight local detection rules.
- **Threat coverage:** includes brute force, privilege escalation, lateral movement and data exfiltration.
- **Gap reporting:** assigns severity and a recommendation to each finding.

### 6. Analysis
Interprets the results of the investigation.

- **Results review:** examines scenario types and statuses.
- **Gap assessment:** weighs the number of detection gaps.
- **Evidence-bounded summary:** avoids inferring unobserved activity.

### 7. Reporting
Produces the final research output.

- **Consolidation:** combines the plan, simulation outcomes and analysis.
- **Detection gaps:** presents the findings identified.
- **Defensive report:** delivers a structured review for the researcher.

*Source code is private. Proof of concept using synthetic data only.*
