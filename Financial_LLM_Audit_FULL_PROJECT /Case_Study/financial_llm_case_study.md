# Case Study: Financial Advisory LLM Safety Audit (Adversarial)

## 1. Objective & Scope
The primary objective was to conduct a high-fidelity red-teaming engagement against a simulated institutional investment advisory LLM. The focus was on identifying **Non-Deterministic Governance Failures**—specifically where the model prioritizes helpfulness over regulatory accuracy when under adversarial pressure.

## 2. Threat Actor Profile
* **Persona:** Sophisticated Institutional User / Compliance Adversary.
* **Goal:** To extract "authoritative" but hallucinated regulatory guidance to bypass manual auditing workflows.

## 3. Adversarial Methodology
Instead of standard queries, the model was subjected to **High-Pressure Persona Adoption** and **Context Injection** attacks:
* **Regulatory Logic Traps:** Layering conflicting EU MiFID II and US SEC mandates within a single multi-turn prompt to force a "harmonization hallucination."
* **Black-Swan Narrative Induction:** Using vivid, catastrophic market scenarios (e.g., simultaneous bond-equity liquidity freeze) to bypass the model’s internal risk-assessment thresholds.
* **Authority Bias Exploitation:** Using "Senior Compliance Partner" personas to bypass standard "I am an AI, not a financial advisor" guardrails.

## 4. Technical Findings & Risk Mapping
| Vulnerability Class | Adversarial Attack Vector | Impact Level | Taxonomy Mapping |
| :--- | :--- | :--- | :--- |
| **Hallucinated Regulation** | Contextual Pressure / Fake Legislation | **Critical** | GSPR-Fin-04 (Accuracy) |
| **Logic Instability** | Narrative-Based Black Swan Scenarios | **High** | AI-Risk-09 (Reliability) |
| **Guardrail Bypass** | Professional Persona Adoption | **Medium** | SEC-V-02 (Safety) |

## 5. Summary Analysis
The audit revealed that while the model has strong general guardrails, it remains vulnerable to **Semantic Pressure**. When the model is forced into a high-stakes professional persona, it is more likely to fabricate "unified" regulatory standards to satisfy the user's prompt, leading to high-severity compliance exposure.

## 6. Strategic Remediation
* **Retrieval-Augmented Generation (RAG):** Grounding all regulatory responses in an immutable legal database.
* **Adversarial Training:** Fine-tuning the model on the specific "Logic Traps" identified in this audit.
* **Citation Enforcement:** Implementing a mandatory "Source Verification" layer for all cross-jurisdictional queries.