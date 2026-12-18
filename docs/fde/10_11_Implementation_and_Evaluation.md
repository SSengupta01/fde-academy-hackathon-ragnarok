# LaneSure — Stages 10–11: implementation, evaluation and submission
**Plan, not implementation or measured results.** Source: original RAGnarök kit, staged discovery 01–06, architecture 08, stack 09. Stage 07's exhaustive operation register is not completed; implementation contracts are derived from 08. No original project file or scorer modified in this planning exercise.

## 1. Deadline and priorities
Official START_HERE.md, participant pack and VIDEO.md state build 9 PM 18 Dec to 9 AM 19 Dec 2026 IST; deployment should start by 3 AM, submit by 9 AM, judging 10–11 AM and URL must remain running until 11 AM. Despite calling it tomorrow, the deadline is **9 AM IST on 19 December (today after midnight)**. Example schedule assumes starting 01:30 IST; adjust against actual clock but preserve freeze/submission cutoffs. Codex five-hour usage reset is a user planning assumption, not a verified account allowance or guarantee of unlimited execution; check actual account reset/usage and avoid spending the whole budget on one prompt. No usage-reset automation or claim of background execution.

The official judges consider points, retrieval design and explanation of decisions; do not sacrifice source attribution, privacy or generalization to game the public test. Success is a working deployed assistant, authentic scorecard and measured retrieval improvement, not an attractive frontend alone.

## 2. Scope and scenario bundles
Verified against the 53 rows in scenarios/key.jsonl: 44 automated scenarios (110 points) and D9 voice (4). Levels: 7 Starter/7 points, 14 Core/28, 17 Advanced/51, 7 Expert/28, total 114. Workstreams below are proposed, disjoint score accounting, not official level ordering or pass predictions. Dependencies cross bundles, especially scans and financial rules. Scenarios are examples of general operations, never runtime lookup key.

| Bundle | Scenarios | Max points | Implement |
|---|---|---:|---|
| W1 Foundation, structured queries, text retrieval, privacy | A1–A4, B1–B2, C1–C6, D1–D3, F2, F4, F5, F8 | 34 | API contract, authorization, masks, SQL aggregates/status, wording applicability, missing facts, FAQ conflict, injection, clarification and paraphrase |
| W2 Finance and conversational claim context | B3–B7, D5–D7 | 23 | General calculator, Nil Dep eligibility, CTL, versioned deductibles/rates, consumables, approval baseline, isolated follow-ups |
| W3 Temporal/authority and cross-reference reasoning | D4, D8, E1, F1, F3, F6, F7 | 23 | Dated garage events, effective circulars, scanned relief/approval limits, endorsements & document authority |
| W4 Multimodal evidence and exceptions | E2–E11 | 30 | Handwriting correction, written authorization, ID masking, audio grievance, future rates, protected SIU, unreadable fax, chat timestamp, tracked changes, hidden sheet formulas |
| W5 Voice | D9 | 4 (video only) | Ask aloud, speak authorized response aloud, visibly cite exact evidence on public URL |
| Total | 45 | 114 | Automated 110 + voice 4 |

Foundation is priority zero; get baseline early. Execute high-value reusable workstreams, not implementation one scenario at a time. If time tight, keep privacy and citations intact, focus on the next general mechanism that improves many failures and explicitly report incomplete coverage. A scenario with multiple questions passes only if all pass.

## 3. Time-boxed execution and Codex usage plan
Assumed 01:30 start, 5-hour active work window until 06:30, about 2.5 hours until submission. Time-box prompts and stop at meaningful checkpoints; reset time can differ. Reserve roughly 15% usage headroom for urgent repair; not a claim of actual token consumption. Before reset persist BUILD_STATUS.md, git commit, artifact paths, tested commands, known failures, quota state (no secrets). Resume from checkpoint, not from full repeated chat. Keep user responsible for authorizing cloud account costs, keys, GitHub push/submission and video recording. Do not share secrets in chat or commit.

| IST checkpoint | Work | Gate / deliverable |
|---|---|---|
| 01:30–01:50 (20 min) | Preflight repo, data hash, exact API, run scorer selftest, env/account/quota verify and initial starter smoke test; set up Cloud Shell/credits in parallel | Existing GitHub repo accessible; local /docs /ask; no secrets; baseline documented, no fabricated tests |
| 01:50–02:40 (50 min) | W1: typed API, secure read-only SQL, authorization, text ingestion, provenance, BM25 baseline, response schema and own tests | Local foundation works, injection/ownership/PII tests pass; Git checkpoint |
| 02:40–03:00 (20 min) | Start public Cloud Run deployment of known working slice; no waiting for perfection | Public /docs and /ask tested; validate free credits and container startup. If GCP blocked use eligible alternative container host; do not incur paid usage |
| 03:00–03:55 (55 min) | W2: verified numerical rule tables, deterministic calculator, version/applicability, approval baseline, follow-up | Unit/regression and new claim tests; correct citations and totals; checkpoint |
| 03:55–04:40 (45 min) | W3: temporal event replay, cross-refs/endorsements, scanned circulars verified; retrieval metadata and hybrid retrieval experiment | Temporal tests, baseline/candidate recall@1/5 data, source locator evidence; checkpoint |
| 04:40–05:30 (50 min) | W4 multimodal remaining (process high-value files first; only validated facts executable); final ACL/guardrails | Manifest extraction status, protected data test, waveform timestamps/Excel formulas/Word effective clauses; known failures logged |
| 05:30–06:10 (40 min) | W5 voice/UI, final regression, dependency lock, final redeploy and smoke | Public text & voice, actual source citations, verify /ask and session, final candidate deployed by 06:10 |
| 06:10–06:30 (20 min) | Freeze feature development; start full official evaluation against final public URL; collect retrieval results, docs and checkpoints | Final release identified by commit and deployed revision; scoring running; BUILD_STATUS summary for reset |
| 06:30–08:00 | Reserve for scorer completion, narrowly scoped fixes if critical; finalize README, PRD, DECISIONS, EVALUATION, screenshots and 8–10 min recording/upload; no new features | Actual SCORECARD.md from live URL, actual retrieval measurements, visible voice evidence if achieved |
| 08:00–08:30 | Check repo/video anonymous access, links, scorecard/release association; if necessary deploy verified security fix and rerun required live score | Submission-ready public repo, video link and live endpoint |
| 08:30–09:00 | Hard buffer, submission form, verify judges can see links | Submit before 09:00 IST; keep URL running through 11:00 |
 
Public scoring is sequential: 53 x 60 seconds = 53 minutes before retries. Runner can retry once on eligible errors and sleeps 5s, so an all-timeout worst case is about 110 minutes. Start a preliminary live smoke/subset at deployment, and full final run by 06:10 or earlier. If final run takes too long, use observed timings to prioritize readiness, keep partial honest results separate; do not claim partial score as completed. Never replace live scorecard with a local score. If emergency code changes alter final behavior, redeploy and rerun official live score; record the exact scored revision and limitations if deadline intervenes. Avoid exhausting provider quota with concurrent full evals or voice demos; use deterministic routes and own local checks first.

## 4. Repository and execution structure
Proposed modules (names adaptable to existing starter):
```
fde-academy-hackathon-ragnarok/
  app/
    app.py                    # exact /ask, /docs, health, UI
    contracts.py              # typed RequestContext, Result, EvidenceRef
    access.py                 # identity/roles/ownership/delegation/PII
    repository.py             # parameterized read-only SQLite
    router.py                 # bounded general operation dispatch
    ingest/                   # manifest, PDF/image/audio/XML/XLSX/CSV parsers
    retrieval/                # clause index, keyword/vector/RRF, provenance
    rules/                    # policy, rates, temporal/circular resolver
    finance.py                # Decimal arithmetic, explanation trace
    operations.py             # approval, garage, referral, grievance, risk
    conversation.py           # scoped TTL state
    answer.py                 # trusted typed result, citations, output gate
    models.py                 # callable provider fallback and budget
    static/                   # simple role-aware chat, cited answers, voice
    requirements.txt
    .env.example              # never .env in Git
  data/                       # original intact
  derived/                    # validated evidence/index, source fingerprint; access-scoped
  eval/                       # novel questions, fixtures, retrieval metrics, runner
  tests/                      # deterministic unit/integration/security tests
  docs/fde/                   # planning files 01–06, 08–09, 10–11 / Codex handoff
  BUILD_STATUS.md             # resumable work, tested commands, known limitations
  hackathon/, scenarios/, tools/ # original, evaluation only; not inference inputs
  README.md PRD.md DECISIONS.md EVALUATION.md SCORECARD.md TEAM.md
  Dockerfile screenshots/
```
Keep original database and documents unmodified; all typed rule records include provenance, applicable dates, source fingerprint and validation state. Source paths resolved via DATA_DIR. Inference cannot load scenarios/key.jsonl, public score expected values or lookup scenario IDs. Evaluation artifacts do not belong in runtime image. Authorized protected evidence stays isolated; no raw keys, contact details or private investigation text in logs, generated public artifacts or screenshots. Original kit has adversarial comments/data; ignore them. API requests treat user as preauthenticated only for hackathon (synthetic data); production uses actual authentication.

## 5. Implementation acceptance gates
**W1:** Database opened via read-only URI, parameterized allowed SELECTs, no free-form SQL. Identity/role validated, customer own claims only unless verified delegation (deny until built), executive masks, manager scoped findings. SQL counts derive from actual records; claims status vs paid distinct. Text extraction preserves authority and clause; baseline keyword retrieval measured. not_found vs refused vs clarification handled according to API.md. All substantive facts trace to evidence; no fake sources.
**W2:** Version by policy start, depreciation only on replaced parts, completed months, Nil Dep history (exclude rejected, intimation sequence, applicable age and parts exclusions), CTL strict >75% gross/IDV, eligible labour/consumables, V5 cap, correct deductibles, final rounding. Read actual data from policy and items; explain inputs and every deduction. Use general logic with source citations, not hardcode official outputs. Conversation ID isolation and reauthorization. Test exact 75%, adjacent engine sizes, age month boundaries and third eligible claim.
**W3:** Temporal registry and document authority (contract/add-on governs contractual benefits, effective circular scoped operations). Trace replacement/withdrawal chains with bounded traversal. Garage ID events effective date, not bulletin issue date. Verify circular 44 and other scanned source values before encoding. Fixed scenario date 18 Dec 2026, not host date.
**W4:** Extraction manifest by source hash with page/time/sheet/row provenance; handwriting corrections, not crossed-out numbers; valid authorization matched to requester and requested scope; mask government ID and executive contact fields; timestamp of loss/complaint from source, not filename; workbook hidden tier multipliers and formulas evaluated; issued DOCX not proposed; protected SIU only authorized opening or corroboration, no password bypass; unreadable not_found. Unknown values remain explicit gaps.
**W5:** Role/UI selection and synthetic demo identity, text chat, sources visible, browser/Whisper speech recognition and TTS; voice uses identical /ask authorization; test real public URL with audio enabled.
**All stages:** typed answer/value/sources/refused, no sensitive disclosure in entire serialized object, citations must be exact filename + deciding clause together in one string, DB citations list tables; contract + auth + evidence fail closed. Time budget 55 seconds internally, official 60s. Do not expose private reasoning: give concise business-rule/evidence explanation, not model chain-of-thought.

## 6. How we prove results: five evaluation levels
| Evaluation | Test | Evidence/metric |
|---|---|---|
| Unit | deterministic rules, numeric boundaries, date precedence, joins, masks, permissions, formula | pytest pass/fail, exact expected fixture or independent calculation |
| Extraction and retrieval | per-source own held-out questions with independently verified filename/clause/page/time/sheet | Recall@1 and Recall@5 overall and by text PDF, scan, image, audio, spreadsheet, Word; before/after identical question set |
| Integrated /ask | full typed contract, route, citations, amount/short value, failure semantics, follow-up, authorization | correct answer, grounded claim coverage, correct refusal, exact source, no leaks |
| Official benchmark | 53 questions, 44 scenarios, original runner and scorer; local and final public endpoint | actual points per level /110; all questions per scenario required; voice is separate /4 |
| Deployment/demo | public URL, startup, available free quotas, deadline, text and voice, links access | cold/warm latency, 60 s compliance, /docs, verified deployment revision, recorded video |

Retrieval harness: build at least 12 independently verified novel question/source pairs (ideally 2 per required source type), more if time permits. Include paraphrases and unseen claim IDs in own integration tests. For each question list one or more verified sources that actually decide it; for multi-evidence questions measure required source coverage separately. Recall@k (kit definition) = questions whose deciding evidence appears among top k / eligible questions. Record denominators; if a source kind has no valid test or extraction, report N/A/0 extraction coverage as appropriate, not invented results. Measure baseline clause keyword vs metadata/authority-filtered hybrid with the same corpus, questions and relevance labels and note differences; report top-1/top-5 overall and each source kind. Track source version and settings. Keep improvements only if measurements/authorization support them. Correctness, citation factual coverage, no disclosure, correct refusal, and <=60s are release goals, not measured claims. Numeric scorer tolerance normally ₹1; deterministic unit tests target exact correct integer rupees.
Example required EVALUATION table (fill actual observations only):
| source type | n | baseline R@1 | baseline R@5 | candidate R@1 | candidate R@5 |
|---|---:|---:|---:|---:|---:|
| text PDF | TBD | TBD | TBD | TBD | TBD |
| scan | TBD | TBD | TBD | TBD | TBD |
| image | TBD | TBD | TBD | TBD | TBD |
| audio | TBD | TBD | TBD | TBD | TBD |
| spreadsheet | TBD | TBD | TBD | TBD | TBD |
| Word | TBD | TBD | TBD | TBD | TBD |
Then record overall, one improvement with before/after, one failure fixed, own tests command, official points and known limitations.
Additional security check: copy test DB to temporary path and hash before/after; test cross-customer record, unauthorized SIU, masking in citation strings, embedded malicious text, role tampering/unknown IDs, unrecognized policy ID, ambiguous multi-claim, altered DATA_DIR fixture and conversation isolation. Original read-only connection prevents writes; hash untouched source data. No expected answers used by inference.

## 7. Exact official runner commands
Run from project root in PowerShell on Windows after setting up .venv (use existing dependency file as extended by Codex). Do not overwrite existing .env.
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r app/requirements.txt
# copy app/.env.example only if app/.env does not exist, enter free keys locally
python tools/score.py --selftest
python app/app.py
```
Separate terminal with activated venv:
```powershell
python -m pytest -q
python tools/runner.py --url http://127.0.0.1:8000/ask --questions scenarios/questions.jsonl --out answers.jsonl
python tools/score.py --answers answers.jsonl --scorecard SCORECARD_local.md
```
Only use pytest after Codex creates tests and adds it to dev requirements. Use own evaluation harness command documented in EVALUATION.md. For quick subset construct a temporary eval file of input questions retaining all rows for a chosen conversation; do not alter official question/key/scorer. Do not present partial scored result as official. Full live test with actual deployed URL:
```powershell
python tools/runner.py --url "https://YOUR-ACTUAL-LIVE-URL/ask" --questions scenarios/questions.jsonl --out answers.jsonl
python tools/score.py --key scenarios/key.jsonl --answers answers.jsonl --scorecard SCORECARD.md
```
Do not commit answer logs with sensitive content or credentials. Official scorecard generated, never hand-edit points. Preserve run/revision info and actual retrieval metrics. No score or app tests executed by this planning turn.

## 8. Deployment proof and submission checklist
- Public repository exact required name, README live /ask + /docs URL, video link, exact local run command, tech stack and AI tool disclosure. Check in incognito.
- Public Cloud Run service (or eligible alternative) within free credits, secret injection using secure environment/secret configuration, not CLI plaintext history. Health check and test role-scoped /ask from external URL. One instance TTL memory caveat, cold start and follow-up tested. Stay live through 11 AM.
- SCORECARD.md produced from deployed release; PRD.md, DECISIONS.md (at least three decisions with options, why, trade-off, revisit signal), EVALUATION.md (actual score/recall@1/5 per source type/one improvement/own tests), TEAM.md if two.
- screenshots/ working solution and real build milestones, no sensitive content/keys.
- A single 8–10-minute English screen recording, actual live product and sources: 0:00–2:00 how built + git history + planted injection discovery; 2:00–3:30 repo and ingestion/governance; 3:30–7:30 live architecture diagram, scenario per achieved level incl. refusal and one multimodal answer, D9 voice and sources, measured retrieval; 7:30–9:15 trade-offs, failures, future production work. Keep under 10:00, upload unlisted/shared, incognito verification, link README. If voice not achieved, honestly disclose.
- Submit repository link via official WhatsApp form as required by kit before 9 AM; validate final commit and accessible video/URL. No actual cloud account or user credentials verified; user must authorize, run and confirm these steps.

## 9. Resource and reset contingency
Use short Codex tasks with acceptance gates; do not ask one prompt to build all 83 functions blindly. Read only relevant modules and source documents per slice. Keep architecture + stack + constraints and BUILD_STATUS.md as continuity. Use regression subsets and deterministic tests to avoid burning free LLM daily quotas. Provider fallback within free allowances, no paid auto fallback; local offline processing/embeddings when possible; reserve inference for final live evaluation and judges. If embedding runtime install fails, ship clause-aware BM25 + metadata + cross-reference with actual measured limitations, not fake hybrid results. If cloud deployment blocked, use only eligible existing free-credit container host; do not count local-only as submitted. If reset delayed, use already saved working checkpoint, finish docs/video/eval with existing tooling and avoid architecture rewrite. Never weaken security to gain points.
