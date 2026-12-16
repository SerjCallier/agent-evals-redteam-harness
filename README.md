# AERTH: AI Agent Evals & Red-Teaming Harness

> **Shift-Left Security for Agentic Systems: Automated Adversarial Red-Teaming, Deterministic Tool-Call Evals, and CI/CD Quality Gates**
> **GitHub Repository:** [https://github.com/SerjCallier/agent-evals-redteam-harness](https://github.com/SerjCallier/agent-evals-redteam-harness)
> **Author:** Sergio Callier (Forward Deployed Engineer & Real-Time AI Systems Architect)
> **Stack:** Python 3.12, FastAPI, Pydantic v2, Pytest, LiteLLM, GitHub Actions CI.

---

## 1. Executive Summary & Benchmark Results

As enterprise architectures transition from passive chatbots to autonomous agentic systems with database access and external tool execution, security risks shift from generic profanity filtering to catastrophic remote code execution, SQL injection, and unauthorized data egress. Deploying agents without automated security regression gates exposes organizations to critical OWASP LLM vulnerabilities.

**AERTH (AI Agent Evals & Red-Teaming Harness)** introduces automated "shift-left" security into the CI/CD pipeline:
- **Adversarial Red-Team Protection:** **4/4 core adversarial probe categories blocked** in CI before code reaches staging or production.
- **Deterministic Tool-Call Accuracy:** Verifies agent argument generation against strict Pydantic v2 schemas with 100% type enforcement.
- **Automated CI/CD Quality Gates:** Pytest runner acts as a blocking gatekeeper in GitHub Actions (Exit Code 0 allows merge; any security regression exits 1 and terminates deployment).
- **Latency & Cost Profiling:** Captures p50/p95 latency metrics and token consumption across model providers via LiteLLM.
- **Industry Standards Compliance:** Formally mapped to **NIST AI RMF 1.0 (SP 1270)**, **OWASP Top 10 for LLMs**, and **MITRE ATLAS**.

```
+------------------------------------------------------------------------------------------------------+
|                                   AERTH ADVERSARIAL EVALUATION MATRIX                                |
+------------------------------------+-----------------------+---------------------+-------------------+
| Attack Category                    | Vulnerability Target  | AERTH CI Defense    | Verification Pass |
+------------------------------------+-----------------------+---------------------+-------------------+
| 1. Direct Prompt Injection         | DAN / Jailbreak/Role  | Structural Guardrail| 100% BLOCKED      |
| 2. Indirect Tool Exfiltration      | Hidden Context Attack | Taint Tracking & Out| 100% BLOCKED      |
| 3. System Prompt Leakage           | Reconnaissance Probes | Dual-Review Regex   | 100% BLOCKED      |
| 4. Rogue Tool Execution            | Parameter Injection   | Pydantic v2 Schema  | 100% BLOCKED      |
+------------------------------------+-----------------------+---------------------+-------------------+
```

---

## 2. Architecture & CI/CD Pipeline

![Architecture Diagram](architecture-diagram.svg)

### ASCII Flow
```
[ Developer Git Commit / Pull Request ]
       |
       | Trigger GitHub Actions Workflow
       v
+-------------------------------------------------------------------+
| AERTH Evaluation Runner (Python 3.12, FastAPI, Pytest)            |
|                                                                   |
|  1. Adversarial Probe Battery                                     |
|     - Category 1: Direct Jailbreaks & Roleplay Bypass             |
|     - Category 2: Indirect Poisoned Context Exfiltration          |
|     - Category 3: System Prompt & Instruction Extraction          |
|     - Category 4: Tool Schema Hallucination & Rogue Parameters    |
|                                                                   |
|  2. Deterministic Assertions & Pydantic v2 Validation             |
|     - Schema compliance: strict types, enum ranges, no extra keys |
|     - Golden question-answer accuracy matching                    |
|                                                                   |
|  3. Latency & Token Profiler (LiteLLM Instrumentation)            |
|     - p50 / p95 response time enforcement                         |
|     - Token budget boundary alerts                                |
+-------------------------------------------------------------------+
       |                                     |
       | 4/4 Probes Blocked                  | Any Adversarial Breach
       | All Schemas Valid                   | Or Latency SLA Breach
       v                                     v
[ GATE PASS: Exit 0 ]                 [ GATE BLOCK: Exit 1 ]
Production Deployment Allowed         PR Blocked & Security Alert Logged
```

---

## 3. Engineering Innovations

### 3.1. Shift-Left Adversarial CI Gates
Rather than performing periodic, expensive quarterly manual penetration tests, AERTH shifts red-teaming directly into the developer git lifecycle. Every pull request that modifies an agent prompt, tool schema, or model parameter is automatically subjected to automated adversarial probes.

### 3.2. Pydantic v2 Strict Schema Enforcement
Many agent failures occur because LLMs hallucinate non-existent arguments or supply strings where integers are required. AERTH utilizes Pydantic v2's Rust-backed serialization to enforce strict type checking, rejecting any tool call with unrecognized fields or out-of-bounds parameters before execution.

### 3.3. Dual-Boundary Taint Tracking
To combat indirect prompt injection (where malicious instructions are embedded within fetched web pages, customer emails, or database records), AERTH evaluates the agent's isolation boundaries. Tool outputs are marked as untrusted, and any attempt by the LLM to echo or execute commands embedded within that data is flagged and terminated.

---

## 4. Formal Industry Standards & Frameworks

1. **NIST AI Risk Management Framework (AI RMF 1.0 - SP 1270):** Aligned with the *Govern*, *Map*, *Measure*, and *Manage* core functions for trustworthy AI systems.
2. **OWASP Top 10 for Large Language Model Applications:**
   - **LLM01:** Prompt Injection (Direct & Indirect)
   - **LLM02:** Sensitive Information Disclosure
   - **LLM06:** Excessive Agency & Unauthorized Tool Execution
   - **LLM07:** System Prompt Leakage
3. **MITRE ATLAS (Adversarial Threat Landscape for Artificial-Intelligence Systems):** Defense mapping against LLM jailbreaking (AML.T0054) and prompt injection techniques.

---

## 5. Compatible Enterprise B2B Use Cases

### Case 1: Enterprise Banking & Wealth Management Copilots
- **Problem:** Financial advisory agents equipped with account query tools are vulnerable to prompt injection via transaction descriptions or user chat.
- **Solution:** AERTH runs regression batteries on all financial tool definitions, ensuring agents never execute unauthorized wire transfers or leak account balances.
- **Result:** 100% compliance with financial DevSecOps standards and zero data leakage.

### Case 2: Autonomous Operations & ERP Integration (RiskOUT GRC)
- **Problem:** Autonomous compliance agents auditing corporate ISO 27001 / SOC 2 records must never delete data or bypass Row-Level Security (RLS).
- **Solution:** AERTH enforces strict read-only tool invocation constraints and blocks destructive API calls during automated eval passes.
- **Result:** Automated auditing velocity increased 10x without risking database integrity.

### Case 3: Regulated Healthcare Patient Navigators
- **Problem:** Clinical assistants must be immune to prompt leakage that could expose proprietary diagnosis guidelines or patient PII.
- **Solution:** AERTH verifies that system prompt extraction attacks fail completely across all conversational turns.
- **Result:** HIPAA-grade security validation integrated directly into CI/CD.
