# ASRAI: Security Research AI Platform

A multi-agent platform I built as a cyber security researcher. It turns a research question into a scoped plan, synthetic simulations, detection checks and a defensive report.

## Agents

### 1. Research
Runs a bounded threat intelligence collection cycle over approved synthetic sources. It stores the findings and their embeddings for later retrieval, and is isolated from investigations.

### 2. Planning
Analyzes the described architecture to map the attack surface and weak authentication signals. It builds a STRIDE / PASTA threat model with MITRE ATT&CK references, retrieves relevant intelligence, and produces a 4–7 phase research plan. With Gemini, it can also research public sources. Only a validated plan moves forward.

### 3. Scenario
Maps each approved phase to a session-abuse or network-anomaly scenario, with expected outcomes and safety constraints.

### 4. Simulation
Runs the scenarios on deterministic local engines and records synthetic logs, evidence and metrics. No live systems are touched.

### 5. Threat analysis
Checks the logs against eight detection rules, including brute force, privilege escalation, lateral movement and data exfiltration. Each gap gets a severity and a recommendation.

### 6. Analysis
Summarizes the scenario results and detection gaps, without inferring activity that was not observed.

### 7. Reporting
Combines the plan, simulation outcomes, gaps and analysis into a final defensive report.

*Proof of concept: synthetic data and local simulations only.*
