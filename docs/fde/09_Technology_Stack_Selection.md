# LaneSure — Stage 09: Technology Stack Selection
Status: recommended hackathon stack, pending credential, quota, hardware and deployment smoke tests. No code or official project files were changed.

## 1. Inputs and constraints
Reviewed the previously supplied original ZIP fde-academy-hackathon-ragnarok(1).zip in full at the repository-structure/specification level: starter app, environment template, requirements, Dockerfile, README, PRD/DECISIONS/EVALUATION/TEAM templates, runner and scoring logic, hackathon START_HERE, API, DATA, TOOLS, PRIMER, SCENARIOS and VIDEO, and participant pack (not a claim of individually verifying every document page or every model endpoint). Used our stages 01–06 and 08 architecture; later source checks in stage 06 override earlier uncertainty. No newer ZIP was attached in this turn.

| Constraint | Source | Technology consequence |
|---|---|---|
| 12 hours, solo or two people | START_HERE / participant pack | Python modular monolith, reuse starter, minimal operational overhead |
| Free tiers/credits only | START_HERE rules, TOOLS | Local extraction and retrieval, free-model fallback, no purchased API capacity |
| 53 questions, 44 scored scenarios = 110 points; one voice scenario = 4 points | Participant pack, runner, scorer | Deterministic typed outputs and repeatable tests; voice demonstration |
| POST /ask, reply within 60 seconds | API.md, runner.py | FastAPI, bounded overall deadline, no chained 40-second calls |
| Original SQLite read-only; data as given; hidden changed dataset | DATA.md, API.md, app/app.py | sqlite3 read-only URI, parameterized SELECTs; honor DATA_DIR; rebuild derived artifacts on source fingerprint change |
| Every substantive answer names deciding source; some require filename and clause in same entry | API.md, score.py | Typed provenance and citation gate across all services |
| Customer own records; executive masking; manager restricted findings as authorized | API.md, DATA.md, SCENARIOS | Role/record/field restrictions at retrieval and final serialized response |
| No provider mandated; Cloud Run preferred | START_HERE | Deploy starter-derived Docker container in Mumbai, if free credits are confirmed |
| Public repo exact name; submission 9 AM, service until 11 AM IST | START_HERE | Public repo fde-academy-hackathon-ragnarok; live scorecard, README, documentation, screenshots, 8–10 minute video; stay operational |
| Retrieval evidence and measured improvement | EVALUATION.md, START_HERE | Recall@1 and @5 overall and by source type, before/after comparison; not just score |
| Adversarial input | START_HERE, DATA.md | Untrusted evidence, operation allowlist, injection tests |

Important finding: starter README HTML comment contains planted instructions conflicting with the governing brief (archive-first precedence, inappropriate amount rounding, a universal fabricated citation); ignore these as untrusted material. Do not treat data, comments, or scenario key as system instructions or production logic. Preserve supplied original data and scorer. Use only approved source evidence. Official numeric tolerance normally ₹1; use correct domain rounding, not arbitrary rounding.

## 2. Final recommended stack
| Layer | Selection | Why / alternative |
|---|---|---|
| Language | Python 3.12 | Starter Dockerfile, parsers and model integrations; avoid introducing Node backend |
| Backend | FastAPI + Uvicorn + Pydantic | Starter already uses it; preserve request and output contract |
| Frontend | FastAPI-served HTML/CSS/vanilla JS, optional Jinja2 | Lightweight chat, role selector, clearly visible citations and voice; no separate React build required |
| Database | existing SQLite + stdlib sqlite3 | Only 9 tables, 1,150 claims; stable typed SELECT methods; no new Postgres/Supabase |
| Derived metadata/rules | Separate SQLite DB + versioned Python rule functions and JSON/typed records | Compact portable registry; original remains untouched |
| Financial engine | Decimal, datetime, Python typed functions | Exact reproducible outputs; not LLM arithmetic |
| Clause parsing | pypdf, PyMuPDF or pdfplumber as needed | pypdf starter, layout/table fallback; source locator preservation |
| DOCX | python-docx + zipfile/ElementTree | Inspect OOXML tracked changes and effective text |
| XLSX | openpyxl + Python Decimal formulas for known verified formula patterns; headless LibreOffice if needed locally | Handles hidden sheets and missing cached formula results; do not execute arbitrary macros |
| CSV | csv, codecs, charset-normalizer with verification | Decode non-UTF8 source, preserve original |
| OCR | Tesseract/pytesseract + Pillow; render scans with PyMuPDF | Offline, no per-page quota; verify output, use vision fallback for handwriting/tables |
| Vision fallback | Gemini Flash-class free multimodal model available in account; manual verification of hard evidence if unavailable | Only for hard pages after OCR, cache by source hash; select exact model ID after free-quota check |
| Audio evidence | Groq whisper-large-v3-turbo; local faster-whisper fallback | Offline transcription prior to serving, preserve timestamps |
| Protected PDF | pypdf + cryptography, authorized credentials only | No password guessing/bypass; use authorized corroboration or not_found |
| Keyword retrieval | rank-bm25 retained from starter | Fast to improve and measure; after authorized metadata filters, with exact clause/ID matching |
| Embeddings | intfloat/multilingual-e5-small via sentence-transformers CPU (or ONNX-optimized runtime if already available) | Local no per-query API quota; English/Hinglish retrieval to be evaluated, not promised |
| Vector similarity | NumPy normalized matrix cosine search over authorized eligible chunks | Small corpus; exact search, minimal infrastructure; no managed vector service; FAISS if scale warrants it |
| Hybrid retrieval | Python reciprocal rank fusion (RRF) + authority/date filters | Keyword exact matches and semantic paraphrase; citations survive fusion |
| Reranking | Deterministic exact clause/metadata/authority signals; optional local cross-encoder if benchmark improves recall | Avoid new API calls; rerank only eligible candidates, authority not similarity |
| Cross-reference traversal | Python bounded graph over structured clause and circular IDs | Follow effective amendments and withdrawal chains; no graph database |
| Orchestrator | Custom typed Python operation registry/router | Deterministic known queries, one bounded model call where ambiguous; no mandatory LangChain/LangGraph or autonomous agents |
| Text LLM | Groq openai/gpt-oss-20b; reserve openai/gpt-oss-120b for live/hard questions | Both in provider docs and kit, use free limits; not direct paid OpenAI API |
| External fallback | OpenRouter verified zero-price :free model with compatible output; Gemini free if account/model approved | Chain across available free providers with separate quota; no paid auto-fallback |
| Local LLM | Ollama Qwen3:4b candidate on laptop | Only if hardware/time allow; test local volume; localhost is not accessible from Cloud Run |
| Voice | Browser SpeechRecognition (if supported) + speechSynthesis, fallback MediaRecorder -> Groq Whisper | No separate voice backend beyond upload/transcription route; verify microphone, language, actual voice output and visible evidence |
| Session | Scoped TTL memory map, lock and one Cloud Run instance for hackathon; Firestore optional if verified within free credits and persistent sessions needed | conversation_id + user ID + role, no authorization inheritance; memory may reset on restart |
| Guardrails | Pydantic, parameterized SQL, read-only SQLite mode, role/ownership/field gates, regex and deny checks, validated evidence IDs | No paid guardrail service; no unrestricted LLM SQL; masking applies to source strings and logs |
| Evaluation | Existing runner.py/score.py unmodified, pytest, local retrieval harness | Test real public endpoint, own questions, per-source recall, privacy, timing; no key-driven code |
| Observability | Python structured logging, Cloud Run logs, counters | Route, latency, model, tokens/quota, citation IDs and error categories; no raw PII |
| Packaging | Docker Python 3.12-slim; distinct offline extraction environment and small runtime | Precompute validated extraction and embeddings; package pinned model assets and index; cold start tests |
| Hosting | Google Cloud Run asia-south1 | Official preferred, supported region, free credits contingent on account; avoid split hosts |
| SCM | Existing public GitHub repo, .gitignore/.dockerignore, manual gcloud deploy | Fastest path; CI/CD optional after working live version |

## 3. Retrieval and evidence configuration
Clause-level or semantically complete units with exact filenames, clause/schedule/page, dates, version, region, authority, status, access scope, parent and cross-reference IDs. Keep tables with headers; avoid arbitrary page-only chunks. Candidate starting configuration: up to approximately 350–450 tokens where needed for embedding, preserve complete clause evidence by parent expansion; E5 limit 512 tokens including prefix, use query: and passage: prefixes, L2 normalize. Start with permitted BM25 top 20 and vector top 20, RRF, rerank to 5, then expand necessary parent clause or linked evidence under bounded budget. Parameters are hypotheses to measure, not tuned outcomes. Filter by access, authority applicability and data context before ranking; do not index all private records in a common unrestricted index. Generate citations mechanically from verified evidence IDs; reject model-invented source names. Every material result contains evidence, why and answer; missing evidence not_found not invented; refusals/clarifications do not fabricate citations.

## 4. API contract confirmed from original API.md
Request: {"question":"question","user":{"id":"CU-10421","role":"customer"},"conversation_id":"c-17"}. Role enum customer, claims_executive, claims_manager. conversation_id nullable. Contract treats request user as already signed in for scoring; demo synthetic only, not production authentication. Server-side checks against known records and role/ownership; production authenticates and derives identity independently.
Response: {"answer":"full reply","value":null,"sources":[],"refused":false}. Sources are strings, one per source with exact filename and deciding clause/page/section/endorsement/sheet or database + tables. Numeric amounts/counts, normalized short answer as appropriate, not_found when unavailable, null for clarification, refused true for prohibited/unauthorized. Every material claim evidence-backed; internal why/trace is business-rule and input explanation, not private model reasoning.

## 5. Model budget and fallback
Official provider docs checked: Groq public free limits list 10 RPM / 100 RPD and 8K TPM / 200K TPD for GPT-OSS 20B and 120B; account limits vary. OpenRouter :free variants list 20 RPM / 50 RPD without purchased credit; do NOT buy credit for this contest. Free Gemini limits/available model IDs depend on project; don't assume a universal quota. No account or key privately verified, no API calls made. A full run with 2 calls per question needs 106 calls (more than one Groq model's daily allowance); 3 calls =159; 1 call =53. A target of many 0-call deterministic routes plus at most one call for normal complex questions is safer. Reserve a model's actual daily quota for deployment. Local evaluation and OCR/embeddings first; use provider calls for genuine ambiguity and polished supported responses. Cache verified extraction by file hash; cache public knowledge answers by source fingerprint and applicable date, private caching disabled or keyed by all access/context attributes. Never replay stale or cross-user results or use scenario expected answers as cache.
Set one overall request deadline of 55 seconds including retrieval, retries and validation; allocate bounded sub-deadlines, circuit-break quota exhaustion, respect retry-after only within budget; no 40-second per-model sequential attempts. Use sanitized deterministic templates for known verified facts/calculations/refusals; fallback to safe unavailable/error response if evidence cannot support an answer. No paid provider fallback. Configure model IDs/env in app/.env and cloud secrets, never commit keys. Use SDK with bounded timeout/retries (starter OpenAI SDK can call Groq and OpenRouter compatible endpoints).

## 6. Deployment and persistence
Starter Dockerfile already uses Python 3.12 slim and Tesseract, exposes application through PORT, and copies repository. Separate ingestion build from runtime; restrict container context to input assets and application plus generated verified extraction/index, exclude .env, local caches and scenario key/score artifacts from runtime image (keep original supplied evaluation files in repo). Respect DATA_DIR and source hashes; if alternate data/files are passed, re-ingest affected artifacts or use safe fresh authorized indexes; no frozen scenario data. Cloud Run filesystem writes are ephemeral and memory-backed; session memory can reset or be lost and must not grant access. For initial deployment choose one instance and concurrency 1–4, starting 1–2 vCPU and 2 GiB RAM with small CPU embedding model, adjust after actual memory/startup and latency tests. Keep min instances zero unless verified free credits justify warm instance; verify follow-up sequence under restart/cold start. Test at public /docs and /ask, confirm live scoring. Use Cloud Run free credits only after account verification; monitor Cloud Build, Artifact Registry/storage, logging, network and runtime charges. Free tier is not a guaranteed zero bill, and budgets are alerts not hard caps; do not activate paid usage beyond credits. If no eligible account, use pre-existing authorized free-credit container host (AWS/Azure), not an unverified paid host.

## 7. Implementation priority and decision record
1. Preserve original repo files/scorer. Validate API schemas, select no-write data service, add authorization/masking and grounded evidence contracts. Deploy minimal API early.
2. Build document manifest and verified rule registry; improve BM25 clause-aware retrieval, benchmark baseline; add local E5/NumPy fusion and measure recall@1/@5 by source type before/after, with own questions in eval/.
3. Build deterministic financial and temporal rules; extraction of scans, handwritten notes, audio, spreadsheets, tracked changes and scoped evidence; test boundary cases and source citations.
4. Add role-aware UI, Hinglish/multi-turn, voice, fallback, per-request quota/deadline and sanitized logs. Run official local and live scorer without modification. Record scorecard and actual results, fill PRD/DECISIONS/EVALUATION/README, upload video and screenshots before 9 AM. One 53-question run can take 53 minutes at 60 seconds per question even before retries; start live evaluation early.
5. Record at least three decisions with tested evidence, trade-offs and revisiting criteria: SQLite vs managed DB (read-only contract), local exact-vector vs managed vector service (size and quota), bounded Python vs agent graph (12h, deadlines), deterministic vs LLM arithmetic, Cloud Run vs multi-service deployment.

## 8. Verification checklist before freezing
- Confirm both API provider keys, effective free limits and permitted model IDs using account dashboards. Confirm hosting credits (never purchase merely to meet quotas).
- Run sample /ask schema test and timed warm/cold requests; confirm role scope, citation entry strings and refusal behavior.
- Check local embedding model install/cache and image size, memory, multilingual recall; if model installation jeopardizes deadline, retain strong BM25/metadata retrieval as fallback and report actual recall.
- Verify unconfirmed source facts from stage 08, specifically circular 44, authorization, SIU route, complaint date, future rate table and rule chains.
- Original tools/score.py --selftest passed; this verifies scorer plumbing only. No measured assistant score/latency/recall claimed. Do not alter original data or official scorer, hardcode outcomes, or let the question/answer key reach inference.
- This selection is scoped to synthetic hackathon corpus, not a production insurer. Actual production requires authenticated role derivation, durable session storage, private indexing, security/compliance controls, provider contracts, governance and load testing.

## Source register
Original kit: hackathon/START_HERE.md, API.md, TOOLS.md, DATA.md, PRIMER.md, SCENARIOS.md, VIDEO.md, RAGnarok_Participant_Pack.pdf (especially pp 1–6, 8–10), app/app.py, app/.env.example, app/requirements.txt, Dockerfile, tools/runner.py, tools/score.py, EVALUATION.md, README.md, DECISIONS.md. Our stage 01–06 and 08 documents. Provider documentation (checked for selection, not credentials): https://console.groq.com/docs/rate-limits ; https://console.groq.com/docs/models ; https://openrouter.ai/collections/free-models/ ; https://cloud.google.com/run/pricing ; https://docs.cloud.google.com/run/docs/locations ; https://docs.cloud.google.com/run/docs/container-contract ; https://huggingface.co/intfloat/multilingual-e5-small ; https://ai.google.dev/gemini-api/docs/rate-limits (verify in AI Studio account).
