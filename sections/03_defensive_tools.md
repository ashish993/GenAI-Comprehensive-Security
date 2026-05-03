# Defensive Tools for GenAI Security

A curated overview of open-source and commercial tools for defending
LLM applications against the threats described in the OWASP lists.

---

## Input / Output Guardrails

### LLM Guard
- **Purpose:** Scan prompts and responses for injection, PII, toxicity, and bias.
- **How it works:** Runs a pipeline of classifiers (regex, ML models) against text.
- **Key scanners:** `PromptInjection`, `BanTopics`, `Anonymize`, `Toxicity`, `NoRefusal`.
- **Integration:** Wrap your LLM call:
  ```python
  from llm_guard import scan_prompt, scan_output
  sanitised, results = scan_prompt(input_scanners, user_prompt)
  if not all(results.values()):
      raise ValueError("Prompt blocked by guardrails")
  response = call_llm(sanitised)
  clean_response, out_results = scan_output(output_scanners, user_prompt, response)
  ```

### NeMo Guardrails (NVIDIA)
- **Purpose:** Add programmable rails to any LLM — topic restrictions, fact-checking,
  dialogue management.
- **How it works:** Define rails in Colang (a domain-specific language), then wrap
  your LLM with the `LLMRails` class.
- **Best for:** Chatbots that must stay on-topic and refuse unsafe requests.

---

## Prompt Injection Detection

### Rebuff
- **Purpose:** Detect and block prompt injection attempts using a multi-layered approach.
- **Layers:** Heuristic rules → vector similarity to known attacks → canary tokens.
- **Canary tokens:** Embed a secret phrase in the system prompt; if the LLM reveals it,
  an injection attempt likely succeeded.

### Prompt Injection Classifier (HuggingFace)
- Several community fine-tuned classifiers are available on the HuggingFace Hub.
- Run as a fast first-pass filter before sending to the main model.

---

## PII Detection and Anonymisation

### Microsoft Presidio
- **Purpose:** Detect and anonymise PII in text (names, emails, credit cards, SSNs).
- **Integration:**
  ```python
  from presidio_analyzer import AnalyzerEngine
  from presidio_anonymizer import AnonymizerEngine
  analyzer = AnalyzerEngine()
  anonymizer = AnonymizerEngine()
  results = analyzer.analyze(text=user_input, language="en")
  anonymized = anonymizer.anonymize(text=user_input, analyzer_results=results)
  ```

---

## Red Teaming and Vulnerability Scanning

### Garak
- **Purpose:** Automated red-teaming framework — probes an LLM with hundreds of
  attack patterns and reports which ones succeed.
- **Run:** `garak --model openai --model_name gpt-4 --probes all`
- **Output:** JSON report of successful attacks per category.

### PyRIT (Microsoft)
- **Purpose:** Python Risk Identification Toolkit — orchestrates multi-turn
  red-team conversations to find failure modes.
- **Best for:** Systematic evaluation before production deployment.

---

## Monitoring and Observability

### LangSmith / Langfuse / Arize Phoenix
- Trace every LLM call — inputs, outputs, latency, cost, tool calls.
- Set up alerts for anomalous patterns (sudden cost spike, high failure rate,
  unexpected tool calls).
- Replay traces to reproduce and debug security incidents.

---

## Dependency and Supply Chain Security

```bash
# Scan Python dependencies for known CVEs
pip install pip-audit
pip-audit

# Scan container images
docker pull aquasec/trivy
trivy image my-llm-app:latest

# Check model file checksums before loading
sha256sum model.gguf
```

---

## Secrets Management

- **Never** put API keys in source code or system prompts.
- Use environment variables loaded at runtime:
  ```python
  import os
  api_key = os.environ["OPENAI_API_KEY"]
  ```
- For production, use a secrets manager (AWS Secrets Manager, Azure Key Vault,
  HashiCorp Vault).
