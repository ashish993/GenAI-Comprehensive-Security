# Regulatory and Compliance Landscape for GenAI

Deploying an LLM application means navigating a growing set of laws,
standards, and frameworks. This section provides a practical overview.

---

## EU AI Act (2024)

The EU AI Act is the world's first comprehensive law specifically governing
artificial intelligence.

### Risk tiers

| Tier | Definition | Examples | Requirements |
|------|-----------|---------|-------------|
| **Unacceptable** | Prohibited uses | Social scoring by governments, real-time biometric surveillance | Banned entirely |
| **High risk** | Critical infrastructure, employment, education, law enforcement | CV screening, credit scoring, medical diagnosis | Conformity assessment, human oversight, transparency, robustness testing |
| **Limited risk** | Chatbots and deepfakes that interact with humans | Customer service bots | Disclose that the user is interacting with AI |
| **Minimal risk** | All other AI | Spam filters, recommendation engines | No mandatory requirements |

### Key obligations for high-risk AI
- Maintain technical documentation (architecture, training data, performance metrics).
- Implement a risk management system.
- Ensure human oversight mechanisms.
- Log all system operations for traceability.
- Register in the EU AI database before deployment.

### GPAI (General-Purpose AI) provisions
Large foundation models (>10^25 FLOPs training compute) must:
- Publish a summary of training data.
- Comply with copyright law.
- Conduct adversarial testing.

---

## NIST AI Risk Management Framework (AI RMF)

Published by the US National Institute of Standards and Technology, the AI RMF
provides a voluntary framework with four core functions:

| Function | Description |
|---------|-------------|
| **Govern** | Establish accountability, policies, and culture for responsible AI |
| **Map** | Identify risks in context (who is affected, what could go wrong) |
| **Measure** | Quantify risks using metrics and testing |
| **Manage** | Prioritise and treat identified risks |

**Practical takeaway:** Use the AI RMF as a checklist when preparing for
regulatory audits or customer due diligence questionnaires.

---

## ISO/IEC 42001 — AI Management System Standard

A certifiable management system standard (like ISO 27001 for information security)
specifically for AI. Covers:
- AI risk assessment
- Responsible AI development lifecycle
- Supplier management (addressing supply chain risks)
- Incident response for AI systems

---

## GDPR and Data Privacy

Even if your LLM application is not classified as "high risk" under the AI Act,
data protection law still applies wherever personal data is involved.

Key obligations:
- **Lawful basis:** You need a lawful basis to process personal data in training or inference.
- **Data minimisation:** Collect only the data needed.
- **Right to erasure:** If a user's data appears in training, they may request deletion — a hard technical challenge.
- **Transparency:** Inform users when automated decisions are made about them.

**Practical tip:** Use synthetic or fully anonymised data for training wherever
possible to reduce GDPR exposure.

---

## US Executive Order on AI (October 2023)

Key provisions relevant to AI security:
- Requires developers of powerful models to share safety test results with the US government.
- Directs NIST to develop standards for AI red-teaming and safety evaluation.
- Establishes disclosure requirements for AI-generated content (watermarking research).

---

## Industry Standards and Benchmarks

| Standard | Scope |
|---------|-------|
| OWASP LLM Top 10 | Application-layer security for LLM apps |
| MITRE ATLAS | Adversarial threat landscape for AI systems |
| ISO/IEC 27001 | Information security management (applies to AI infra) |
| SOC 2 Type II | Cloud service security (customers often require this) |
| CBOM (Cryptography BOM) | Track cryptographic dependencies in AI systems |

---

## Compliance Checklist

- [ ] Classify your AI system under the EU AI Act risk tiers
- [ ] Document your training data sources and data processing activities
- [ ] Implement logging and audit trails for all model interactions
- [ ] Conduct red-team testing before go-live and at regular intervals
- [ ] Establish an incident response plan specific to AI failures
- [ ] Appoint an AI Risk Owner accountable for the system
- [ ] Review third-party model and plugin licences for commercial use restrictions
- [ ] Implement a model card / system card and make it available to users
