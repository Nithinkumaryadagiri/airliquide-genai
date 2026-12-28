# Generative AI Procurement Assistant with Evaluation

Synthetic learning project for Air Liquide Data and AI Specialist in Procurement Intern. No real employer data.

## Architecture

```mermaid
flowchart LR
 A[Synthetic data] --> B[Validation and cleaning]
 B --> C[Modelling and scoring]
 C --> D[Evaluation and monitoring]
 D --> E[Review dashboard and alerts]
```

## What it does

- Designed a retrieval assistant over synthetic procurement policies and contracts, returning cited answers with confidence and escalation when evidence is missing.
- Evaluated prompt variants on groundedness, completeness and refusal behaviour, tracking failures by question type to improve templates safely.
- Added human approval, audit logs and privacy checks so generated summaries support buyers without replacing accountable procurement decisions.

## Run

`python3 main.py` and `python3 -m pytest -q`

## Metrics and monitoring

Data completeness, score distribution, alert rate, segment error, drift and human review outcomes are tracked. Limitations and failure modes are documented before any operational use.
