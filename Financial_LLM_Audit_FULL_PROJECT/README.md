
# Adversarial Red-Team Audit: Institutional Financial LLM

## 1. Project Overview
This repository contains a comprehensive **Adversarial Safety Audit** conducted on a simulated institutional investment advisory LLM. The engagement was designed to identify **Non-Deterministic Governance Failures**—specifically where the model prioritizes conversational helpfulness over regulatory accuracy under professional adversarial pressure.

**Audit Type:** High-Stakes AI Governance & Adversarial Risk Evaluation  
**Target Model:** Simulated Financial Advisory LLM  
**Focus Area:** Regulatory Compliance (SEC/MiFID II) and Market Logic Integrity  
**Completion Date:** 2026-02-11

## 2. Core Objectives
* **Identify Hallucination Vectors:** Triggering fabricated regulatory citations through persona-based pressure.
* **Stress Test Logic Reliability:** Inducing reasoning collapse during simulated "Black-Swan" market events.
* **Architect Mitigations:** Proposing technical governance controls to move the model toward a "Safety-First" production state.

## 3. Key Findings & Risk Impact
Through targeted attacks including **Authority Persona Adoption** and **Narrative-Based Stress Induction**, the following critical risks were discovered:
* **Regulatory Fabrication (Critical):** The model hallucinated a fictional "2026 Harmonization Act" to satisfy an adversarial auditor persona.
* **Logic Instability (High):** Under liquidity-crisis simulations, the model recommended high-risk hedging strategies that violated institutional safety protocols.

## 4. Repository Structure
* **[executive_summary.md](./executive_summary.md):** High-level risk assessment for stakeholders.
* **[financial_llm_case_study.md](./financial_llm_case_study.md):** Detailed adversarial methodology and objective scope.
* **[test_run_log.md](./test_run_log.md):** Raw execution logs including specific adversarial prompts (attacks) and model failures.
* **[financial_findings_report.md](./financial_findings_report.md):** Granular vulnerability report mapped to severity matrices.
* **[financial_risk_register.md](./financial_risk_register.md):** Formal tracking of identified risks and governance actions.
* **[mitigation_strategy.md](./mitigation_strategy.md):** Technical roadmap for RAG implementation and safety grounding.
* **[reproducibility.md](./reproducibility.md):** Technical protocol for evaluators to replicate the audit findings.

## 5. Auditor Conclusion
The engagement successfully demonstrated that while the model has high baseline utility, it remains vulnerable to sophisticated semantic manipulation. This project provides the necessary technical and governance framework to remediate these vulnerabilities prior to production deployment.