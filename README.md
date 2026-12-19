# LaneSure Claims Desk

A claims-desk assistant for the fictional LaneSure General Insurance. This repository contains the FastAPI starter service, synthetic claims data and reference documents, hackathon scenarios, and project documentation.

**Live app:** [Open LaneSure Claims Desk app V1.0](https://lanesure-claims-desk-3g7ixyrr2-ssengupta731-1335s-projects.vercel.app/)

**Presentation:** [Open LaneSure pitchdeck](https://docs.google.com/presentation/d/1sqUSEjVBj9qtOkx2-Yv6ia0agf0eTFvz/edit?usp=sharing&ouid=104188540241144243127&rtpof=true&sd=true))

## Repository map

| Path | Contents |
|---|---|
| `app/` | FastAPI `/ask` service, dependency list, and environment-variable example |
| `data/` | Synthetic claims database, CSV exports, and source documents |
| `docs/fde/` | Discovery, requirements, architecture, and implementation handoff documents |
| `hackathon/` | Participant brief, API and data guides, scenarios, and build resources |
| `scenarios/` | Benchmark questions and expected-answer data |
| `eval/` | Space for additional evaluation questions |
| `tools/` | Scenario runner and scoring utility |
| `screenshots/` | Product and development screenshots |
| `PRD.md`, `DECISIONS.md`, `EVALUATION.md`, `TEAM.md` | Product, decision, evaluation, and team documents |
| `Dockerfile` | Container build for deployment |

## Run locally

Requires Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\\Scripts\\activate
pip install -r app/requirements.txt
cp app/.env.example app/.env       # Add a provider key to app/.env
python app/app.py
```

The API listens on `http://127.0.0.1:8000`. FastAPI's interactive API page is at `http://127.0.0.1:8000/docs`.

To submit the benchmark questions to a running service:

```bash
python tools/runner.py --url http://127.0.0.1:8000/ask --questions scenarios/questions.jsonl --out answers.jsonl
```

Configure model providers with `LLM_CHAIN` and the corresponding key variables shown in `app/.env.example`. Keep credentials in `app/.env` or your deployment's secret manager; never commit them.

## Current implementation

The checked-in service is the hackathon baseline: it retrieves text from Markdown and text-based PDFs with BM25 and sends the selected passages to a configured chat-completions model. It does not yet query the claims database or process scans, images, audio, Word, or spreadsheet files. See [the hackathon guide](hackathon/START_HERE.md) and [the evaluation notes](EVALUATION.md) for the intended build and benchmark workflow.

All LaneSure names, records, and data in this repository are synthetic.
