# LLM Security Gate

**A policy-driven security layer that sits between an application and an LLM, inspecting user input, retrieved context and model output before content is allowed through.**

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Python](https://img.shields.io/badge/Python-3.12%2B-blue)
![API](https://img.shields.io/badge/API-FastAPI-009688)
![Policies](https://img.shields.io/badge/Policies-YAML-6B7280)
![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF)

> **Project status: Completed.** The implementation includes a working guardrail service, configurable policy profiles, evaluation datasets, regression checks and observability integrations. The reported measurements are tied to the benchmark setup described below and should not be treated as universal production guarantees.

## 1. Overview

LLM Security Gate is a middleware-style protection layer for applications that use large language models. Instead of relying only on the model to ignore malicious instructions or avoid exposing sensitive information, the application routes requests through configurable security checks.

It protects three points in an LLM request lifecycle:

- **Input checks:** Inspect user prompts for prompt injection, jailbreak attempts, sensitive information, secrets and disallowed topics.
- **Context checks:** Inspect retrieved knowledge-base content for indirect prompt injection and discard documents identified as unsafe.
- **Output checks:** Validate generated responses, detect sensitive-data or system-prompt leakage, check toxicity and assess whether claims are supported by the supplied context.

Checks can be configured independently, allowing the service to observe a detector in shadow mode before enforcing its decision.

## 2. How It Works

<p align="center">
  <img ="LLM Security Gate Lifecycle.png"
       width="100%"
       alt="LLM Security Gate Request Lifecycle">
</p>

```mermaid
flowchart TD
    A([Client Request]) --> B[FastAPI Guardrail Endpoint]
    B --> C[Input Security Checks]
    C --> D{Input Allowed?}
    D -- No --> X[Block or Redact]
    D -- Yes --> E[Retrieve Knowledge-Base Documents]
    E --> F[Context Security Checks]
    F --> G[Remove Unsafe Documents]
    G --> H[Call Upstream LLM]
    H --> I[Output Security Checks]
    I --> J{Output Allowed?}
    J -- No --> K[Block, Redact or Repair]
    J -- Yes --> L[Return Response]
    X --> M[Decision Log and Metrics]
    K --> M
    L --> M
    M --> N[Prometheus / Grafana / Langfuse]
```

### Request lifecycle

1. A client sends a request to the guarded chat endpoint.
2. Input checks inspect the prompt and may block it or redact sensitive values.
3. The application retrieves relevant knowledge-base documents.
4. Context checks inspect retrieved documents; unsafe documents can be dropped without necessarily rejecting the whole request.
5. The request and remaining context are sent to the configured upstream LLM.
6. Output checks inspect the generated response and may validate, repair, redact or block it.
7. The service returns the permitted response and records security decisions and operational metrics.

The service also exposes stage-specific guard endpoints for applications that want to integrate input, context or output checks separately.

## 3. Security Capabilities

| Layer | Checks and actions |
|---|---|
| Input | Prompt injection, jailbreak patterns, PII detection/redaction, pasted-secret detection/redaction and topic restrictions |
| Context | Indirect prompt injection detection in retrieved documents; unsafe documents can be dropped |
| Output | JSON-schema validation/repair, grounding checks, toxicity, PII and secret leakage, system-prompt leakage detection |
| Runtime policy | Per-check `off`, `shadow` or `enforce` modes; blocking or asynchronous execution; timeouts and fail-open/fail-closed behaviour |

### Policy-driven enforcement

Security behaviour is defined in versioned YAML policy files rather than being hard-coded into a single request handler.

- `off`: Skip the check.
- `shadow`: Run the check and record what it would have done, without changing the response.
- `enforce`: Apply the configured action.
- `blocking`: Run inline when the result is needed before continuing.
- `on_error`: Choose whether a failed check allows the request (fail-open) or blocks it (fail-closed).

The repository includes a default policy and an LLM-assisted policy profile. Review the policy files before using the service with a real application.

## 4. Evaluation and Regression Testing

The project includes a labelled evaluation set containing adversarial examples and benign requests. This helps measure both detection performance and the risk of blocking legitimate users.

The offline evaluation workflow measures:

- Overall adversarial catch rate.
- False-positive rate on benign examples.
- Recall by attack category.
- Previously detected cases that become missed after a policy change.

The comparison script checks a candidate evaluation report against a committed baseline. The GitHub Actions workflow runs this deterministic, offline evaluation for pull requests and pushes to `main`; a regression can fail the CI job. Evaluation summaries and reports are made available in the workflow.

An optional LLM-judged workflow can be triggered for eligible same-repository pull requests by adding the `llm-eval` label and configuring the required repository secret.

### Reproduce the regression demonstration

```bash
make regression-demo
```

This runs a controlled policy-change example and demonstrates how the evaluation gate identifies a regression.

## 5. Benchmark Snapshot

The repository's README benchmark reports results from a labelled set of **68 adversarial cases and 61 benign cases**. The figures below describe that specific evaluation setup, not a guarantee for every dataset or deployment.

| Configuration | Catch rate | False-positive rate |
|---|---:|---:|
| Pattern-based default policy | 85.3% | 4.9% |
| Default policy with LLM judge | 85.3% | 3.3% |
| LLM-assisted policy | 98.5% | 4.9% |

The benchmark also illustrates a practical trade-off: LLM-assisted checks can improve detection of less obvious attacks, but may add substantial latency and per-request cost. Shadow and asynchronous modes are available to help evaluate those trade-offs before enforcement.

For detailed category-level results, latency measurements, load-test results and benchmark assumptions, see the benchmark output and documentation in the repository. Re-run the benchmarks in your own environment before drawing deployment conclusions.

## 6. Observability

The service includes operational visibility for understanding what the guardrail is doing.

- **Prometheus:** Exposes request and guardrail metrics, including check outcomes, latency, shadow-mode activity, errors and upstream spend.
- **Grafana:** A provisioned dashboard visualizes block rates, stage overhead, per-check latency, shadow hits and other service metrics.
- **Langfuse:** Optional request tracing records guard stages, individual checks and upstream generation details.
- **Decision log:** `logs/decisions.jsonl` records decisions with policy-version information and text hashes rather than storing raw request text.

Tracing is optional. Review content-capture settings and deployment configuration carefully before enabling observability in environments that handle sensitive data.

## 7. Technology Stack

| Area | Technologies |
|---|---|
| Language | Python |
| API service | FastAPI, Uvicorn |
| Policy configuration | YAML |
| Validation and repair | Pydantic, JSON Schema, JSON repair |
| LLM integration | Anthropic API (optional upstream/judge integration) |
| Metrics | Prometheus |
| Dashboards | Grafana |
| Tracing | Langfuse |
| Testing | Pytest, Ruff |
| CI | GitHub Actions |
| Deployment | Docker, Docker Compose |

Optional ML-based detectors can be installed separately; they are not required for the default lightweight test and CI workflow.

## 8. Repository Layout

```text
LLM_security_gate/
├── src/
│   └── guardrail/
│       ├── checks/          # Individual security check implementations
│       ├── engine.py        # Check execution, modes and decision handling
│       ├── pipeline.py      # Guarded end-to-end assistant flow
│       ├── policy.py        # YAML policy loading
│       ├── server.py        # FastAPI endpoints
│       ├── telemetry.py     # Prometheus metrics
│       └── tracing.py       # Optional Langfuse tracing
├── policies/
│   ├── default.yaml         # Default policy profile
│   └── llm-assisted.yaml    # LLM-assisted policy profile
├── evals/
│   ├── data/                # Labelled benign and adversarial cases
│   ├── run_eval.py          # Evaluation runner
│   ├── compare.py           # Baseline comparison and regression decision
│   └── regression_demo.py   # Demonstration of a detected regression
├── tests/                   # Unit and integration tests
├── bench/                   # Latency, end-to-end and load benchmarks
├── product/                 # Demo support-assistant prompt and knowledge base
├── ops/                     # Docker Compose, Prometheus and Grafana config
├── reports/                 # Generated evaluation and benchmark reports
├── .github/workflows/       # Automated CI workflows
├── Dockerfile
├── Makefile
└── pyproject.toml
```

## 9. Run Locally

### Requirements

- Python 3.12 or newer
- [uv](https://docs.astral.sh/uv/)
- Docker (optional, for containerized execution)
- An Anthropic API key only if you want to use the real upstream model or LLM-judged checks

### Install dependencies

```bash
uv sync
```

### Run tests and lint checks

```bash
make test
```

### Run the offline evaluation and compare with baseline

```bash
make eval
```

### Start the local service

```bash
make serve
```

The service runs on port `8848` by default. Open `http://localhost:8848` to access the local playground. The mock upstream can be used without an API key.

### Run the LLM-assisted evaluation

Create a local `.env` file and add your API key:

```bash
ANTHROPIC_API_KEY=your_api_key_here
```

Then run:

```bash
make eval-llm
```

Do not commit `.env` or API credentials to version control.

### Run benchmarks

```bash
make bench
make bench-e2e
```

The end-to-end benchmark uses a real upstream model and can incur API charges. Review the benchmark configuration and spend controls before running it.

### Run with Docker

```bash
docker compose -f ops/docker-compose.yml up --build
```

The Compose setup includes the service and observability components configured in `ops/`.

## 10. Possible Future Extensions

The core project implementation is complete. The following are possible extensions that could be explored in a future iteration:

1. **Detection quality:** Improve coverage for paraphrased, multilingual and indirect attacks while keeping false positives manageable.
2. **Latency:** Reduce the overhead of LLM-assisted checks and explore caching or parallel execution where safe.
3. **Policy tuning:** Improve thresholds, timeouts and shadow-to-enforce rollout decisions using additional labelled examples.
4. **Evaluation coverage:** Expand the adversarial and benign test sets and keep regression checks representative of real application traffic.
5. **Operational reliability:** Continue testing failure handling, observability and deployment behaviour under load.

These extensions are not required for the completed implementation described in this README.

## 11. Limitations and Responsible Use

- Detection is not perfect; new attack patterns and false positives are possible.
- LLM-based judge decisions can be non-deterministic and can increase latency and cost.
- A policy that fails closed can interrupt legitimate requests if a dependency times out.
- Benchmark results depend on the selected dataset, policy, model and runtime environment.
- Shadow-mode results should be reviewed before a check is moved into enforcement.
- This project is a security control layer, not a guarantee that an LLM application is immune to prompt injection or data leakage.

Test and tune the policies against your own application, data and threat model before deploying them in production.

---


