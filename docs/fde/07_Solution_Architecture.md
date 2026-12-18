# LaneSure — Solution Architecture
**Status:** Proposed architecture, derived from the six established discovery documents. Consolidates the engineering decisions required for architecture; it does not claim that stage 07's full operation register or implementation has been completed.

## 1. Architecture basis and scope
Source documents: 01_Business_Discovery.md, 02_Stakeholder_and_Csuite_Value.md, 03_User_Journeys.md, 04_Functional_Solution_Scoping.md, 05_Business_Rules_and_Constraints.md and 06_Data_Discovery_and_Mapping.md. Stage 06's later verified findings supersede earlier outstanding items in Stage 05, but remaining unverified evidence must not become executable rules.

LaneSure needs an intelligence and decision-support assistant for customers, claims executives and claims managers. The solution is read-only: no approval/rejection, claim modification, settlement execution, garage booking, grievance filing, policy purchases, premium quotation or legal advice. Human staff retain decision authority. Nine capabilities, 83 enumerated functions, and 45 scenarios (44 automated and one voice) are mapped in stage 04; coverage is a design objective, not evidence of passing tests.

Design objectives: timely contextual answers, accurate authorized information, reproducible financial assessment, applicable evidence rather than merely relevant text, source traceability and safe failure. Business outcomes are measured through first-contact resolution, handling time, rework, calculation quality, privacy and evidence-backed answer rates, not assumed savings.

## 2. Architecture decision
**Hybrid, policy-aware, retrieval-augmented decision-support architecture.** One modular service with a bounded hybrid orchestrator, read-only structured-data adapters, verified deterministic rule engines, scoped multimodal evidence retrieval, grounded natural-language generation and mandatory governance gates. Eight shared user capabilities and one cross-cutting governance capability; not nine agents or applications.

Keep original SQLite and documents unchanged. Prepare derived evidence and rules separately. Prefer modular monolith for the supplied corpus and hackathon time constraints; logical interfaces allow decomposition later. No unrestricted model-driven SQL, autonomous write tools, independent agent approvals or global vector store of private claims. An LLM proposes interpretation and explains verified results; it is never the authority for permissions, exact calculations or actual claim decisions.

## 3. Logical system architecture
```mermaid
flowchart TB
  U[Customer / Executive / Manager] --> UI[Role-aware chat and voice UI]
  UI --> API[POST /ask adapter]
  API --> A[Identity and scope gate]
  A --> C[Conversation context and entity resolution]
  C --> R[Bounded intent router and execution planner]
  R --> G[Per-operation authorization gate]
  G --> Q[Read-only structured query service]
  G --> E[Scoped evidence retrieval]
  G --> D[Rule and applicability resolver]
  G --> F[Financial computation service]
  G --> O[Operational decision service]
  G --> X[Risk and evidence validation service]
  Q --> DB[(Original SQLite read-only)]
  E --> IDX[(Approved knowledge search index)]
  E --> CASE[(Restricted case evidence store)]
  D --> REG[(Verified rules, dates and event registry)]
  D --> E
  F --> Q
  F --> D
  O --> Q
  O --> D
  X --> Q
  X --> E
  Q --> B[Typed result and evidence bundle]
  E --> B
  D --> B
  F --> B
  O --> B
  X --> B
  B --> V[Completeness, applicability and provenance checks]
  V --> L[Grounded answer generator]
  L --> P[Final privacy, citation and response validator]
  P --> API
  P --> LOG[Redacted evaluation and observability]
  C <--> S[(Isolated session state)]
```
Arrows represent logical calls, not necessarily network services; all data access, including evidence accessed by the rule resolver, must apply the authorization scope. Refusal or clarification paths may return directly to the final response validator without accessing private data.

## 4. Offline data and knowledge preparation
Stage 06 records 107 document files and 11 database files (SQLite, SQL dump, nine CSV exports). Build a manifest for all inputs. Original SQLite is the structured source for live hackathon queries, not a corpus of text embeddings. SQL/CSV exports are supplementary source snapshots, not additional record populations to sum or independently merge.

```mermaid
flowchart LR
  A[Original data folder] --> M[File inventory, checksum, type, access and status]
  M --> DB[(SQLite read-only)]
  M --> P[PDF / DOCX / TXT / CSV extraction]
  M --> OCR[Scans, handwriting, diagrams and screenshots]
  M --> STT[Audio transcription]
  M --> XL[Excel cells, formulas, hidden sheets]
  P --> V[Source locator, quality and authority validation]
  OCR --> V
  STT --> V
  XL --> V
  V --> K[Approved knowledge and explanatory text with metadata]
  V --> R[Verified typed rule and event registry]
  V --> C[Protected case evidence with ACLs]
  V --> F[Quarantine or unavailable evidence register]
  K --> I[Keyword and semantic search indexes]
```

### Processing by source
| Input | Processing | Output |
|---|---|---|
| Policy wordings V3/V4/V5 and add-on wording | Preserve clause/section/schedule hierarchy, version, status and modifications | Clause-level chunks; verified rule parameters |
| SOP, manual, circulars, bulletins, regional memos | Extract applicability dates, regions, conditions, cross-references, withdrawal/replacement chains | Rule registry, temporal events, evidence chunks |
| FAQ, brochures | Tag explanatory authority; never override contracts | General knowledge chunks |
| Surveys, emails, field notes, authorization letters, chats | Link to claim/policy with corroborated identifiers; isolate sensitive fields and access | Restricted case evidence |
| Scanned circulars, notes, fax | OCR or visual extraction; verify numbers, handwriting corrections, dates and IDs | Page-level evidence or unavailable marker |
| Audio and transcripts | Transcribe; retain time spans; verify relevant dates and names | Timestamped evidence; do not substitute file dates |
| Rate and labour Excel workbooks | Extract rows, formulas, hidden Multipliers, visible/current versus superseded values; recalculate with verified inputs | Typed tables and cell/formula provenance |
| Other insurers, unrelated facilities notice, draft SOP, proposed changes | Tag and exclude from effective LaneSure rule selection | Exclusion/audit record (not an effective knowledge source) |
| Damaged PDF (22), password-protected SIU (23), encoded CSV (24), DOCX with tracked changes (25) | Detect extraction failure; honor protection and authorized alternative evidence; confirm encoding; accept only effective text | Quality and restriction status; no fabricated content |

Manifest assigns stable document ID, file name/hash, document type, version, issuer, issue/effective/expiry dates, scope, region, related policy/claim, links to superseding or correcting documents, authority class, ACL, extraction status, locator and validation state. Only validated authoritative rule facts can become executable rule records. Retain raw original and derived artifact lineage. Extractors and model calls process documents as untrusted data, never instructions.

### Derived stores
- Knowledge search index: authoritative clauses and explanatory sources, with provenance and status. Public/general documents only in general-access index; no customer contact data or SIU material there. Keep chunk boundaries aligned to clauses, tables and parent sections; no splitting a table row from headers or applicability qualifiers.
- Restricted evidence store: claim-specific material; role, subject, delegation scope and record restrictions enforced before retrieval; manager-only findings physically or logically isolated. Sensitive raw data never supplied to unapproved external services; extract locally or use approved redacted/authorized workflow.
- Rules/event registry: normalized, versioned rule records with exact citations, condition parameters, precedence, date basis and verified status; rate tables; normalized garage membership events. This is a derived cache, not a replacement for original documents.
- Session store: requester-scoped conversation ID, permitted claim/policy references and minimal context; short retention and authorization recheck. No shared cross-user memory.
- PII-safe audit/evaluation metadata store: request ID, route, rule IDs/source IDs, timing, failure category, token counts if applicable; not unredacted prompts or personal data.

## 5. Online execution
1. Receive text or transcribed speech. API adapter follows exact supplied API.md request and response types (the six stage documents preserve response fields but not the full input schema; verify API.md before coding). Role and requester context come from trusted authenticated identity in production; hackathon adapter honors the provided pre-authenticated contract, not role claims in question text.
2. Detect prohibited actions, legal advice, cross-user session attempts. Refuse before obtaining unnecessary evidence. Treat prompt injection in input or documents as untrusted.
3. Resolve entity references and conversational context (English/Hinglish, synonyms, claim or policy identifiers, relevant dates). Multiple authorized matches → clarify; unavailable data → not_found; known unauthorized request → refuse without confirming sensitive existence.
4. Route to one or multiple typed operations. Use rules for recognizable IDs, intents and known requests; use a constrained LLM classifier/plan proposal for ambiguous natural language. Validate plan against allowed operation registry, role, parameter schema, call budget and read-only bounds.
5. Authorize every tool call and ensure evidence and DB scope are consistent with requester; for delegated access verify written authorization, identity and permitted scope before disclosing. Do not allow free-text entitlements or memory to elevate access.
6. Execute required record queries, scoped retrieval and rule decisions. Independent lookups may run concurrently; dependent decisions execute in order. Business date resolver selects policy commencement, loss date, intimation order, queried garage date or rule-specific event. Scenario current date is fixed at 18 Dec 2026, not deployment date.
7. Assemble typed results with values, provenance, rule decisions, uncertainty, limitations, contradictions, and allowed level of detail.
8. Validate whether evidence and rules actually support the conclusion. If necessary perform bounded retry or cross-reference lookup. No guessing missing thresholds or unreadable data.
9. Generate concise role-appropriate English/Hinglish answer from the validated bundle. Financial result and response status are supplied by deterministic services; do not let the model change them.
10. Apply final citation checking, PII masking and response-schema validation to the entire serialized response, including sources. Return text/typed value/refusal; speech adapter reads compliant answer with visible citations. Persist only minimal scoped session context and sanitized telemetry.

## 6. Execution mechanisms and capability mapping
| Capability | Executable mechanism | Source of truth |
|---|---|---|
| BC01 Insurance Knowledge | Clause retrieval + grounded explanation | Applicable wording/add-ons, schedules, guides |
| BC02 Policy Intelligence | SQL + version/endorsement resolution + coverage interpretation | policies, claims, wording and approved endorsement |
| BC03 Claims Intelligence | Authorized parameterized SQL + status interpretation | claims, policies, surveys, payments, grievances |
| BC04 Financial Assessment | Deterministic numeric functions + applicability logic | claim_items, policies, claims, verified rates and rules |
| BC05 Operational Guidance | Temporal/conditional rules + factual queries + relevant evidence | issued SOP, manual, circulars, garage bulletins, grievance policy |
| BC06 Risk & Compliance | Scoped discrepancy checks + protected evidence lookup | claims, survey dates, approved rules, authorized investigation evidence |
| BC07 Evidence Intelligence | Scoped multimodal extraction artifacts and retrieval | original documents with page/sheet/timestamp provenance |
| BC08 Conversational Assistance | Context resolver, natural language routing, response/voice | request, user-scoped history, preferred language hint |
| BC09 Governance | Deterministic authorization, operation bounds, masking and source validation | trusted identity, ownership links, written delegation, BR01–BR13 |

## 7. Structured data service
Read-only parameterized functions such as get_claim, get_policy, list_claims, get_claim_items, get_claim_history, get_payments, get_surveys, get_garage, get_grievance, and authorized counts. Open the original database read-only; restrict operations and columns, limit rows and processing time. No arbitrary LLM SQL or write credentials.

Join customers.customer_id → policies.customer_id → claims.policy_no; claims.claim_no → claim_items/surveys/payments; claims.garage_id → garages.garage_id; claims.approver_id → staff.staff_id (logical); grievances linked via claim_no/customer_id (logical). Aggregate child tables separately before joining to prevent multiplication. Preserve database-recorded payable and calculated entitlement as different concepts. Check mismatched or future-dated surveys (16 observed by stage 06), duplicate garage names and contradictory records; do not silently fix originals. Use garage ID and location, not names alone.

## 8. Retrieval and applicability engineering
For general knowledge, search the relevant LaneSure authoritative domain. For a claim-specific question, retrieve structured claim/policy facts first so metadata filters use actual context. Apply insurer, document category, status, policy version, temporal scope, region and ACL filters before candidate text reaches a model. Use exact keyword/clause/ID retrieval and semantic retrieval for paraphrases; combine candidates and rerank on relevance if needed. Retrieve complete clauses, tables and linked references. Reranking cannot grant authority: the deterministic applicability resolver selects governing evidence and excludes drafts, unrelated insurers, superseded/future inapplicable rules and non-authoritative sources.

Authority is domain-specific: wording controls contractual benefits, effective issued endorsement modifies referenced clause; add-on wording controls benefit; effective circular controls its operational scope; issued SOP/manual standard operations; bulletin governs dated garage changes; database documents recorded facts; emails case decisions; FAQ/brochure explain. Follow cross-references and correction/withdrawal chains with bounded traversal and loop detection. Conflict is disclosed when material. Do not use similarity score or newest document as a proxy for validity.

Policy version: before 1 Oct 2026 V3, 1 Oct–14 Dec V4, from 15 Dec V5, by commencement (not loss date). Future addendum (20) for policy starts from 1 Jan 2027 only; exact table awaits visual extraction. Different rule dates are intentionally separate.

## 9. Deterministic financial and operational engines
Financial pipeline: gather authorized claim, policy, claim items and applicable schedule; calculate gross repair estimate before exclusions/deductions and evaluate strict CTL threshold (>75% IDV). CTL branch: IDV less compulsory and voluntary deductibles; recommend Head of Claims, not approval. Repair branch: validate material/action, completed months at loss, applicable depreciation, Nil Dep purchase/age/claim sequence (intimation order, rejected excluded, first two qualifying, tyres/tubes/batteries still depreciated); include eligible labor without depreciation; apply consumables eligibility (V5 cap ₹5,000 if CON), other applicable add-on rules, both deductibles; calculate max(0, parts minus depreciation plus eligible labor and consumables minus deductibles), round nearest rupee. Use explicit rounding/decimal arithmetic, exact clauses and intermediate breakdown. Labour rate card formulas and tier multipliers only when applicable. V5 Schedule B validated in stage 06 (₹1,500 through 1,500 cc, ₹2,500 above); do not invent EV category. Never hardcode scenario outputs.

Operational engine resolves reporting window, survey modality, referral, approval authority, garage eligibility and grievance deadline. Approval authority baseline ≤₹150k executive, >₹150k to ₹500k manager, >₹500k Head of Claims; CTL override and applicable special circular take precedence. Circular 43 collision photo limit ₹60k from 14 Dec, preserve night/high-use override (11 PM–5 AM; odometer >150,000 km); circular 41 specified heavy rain own-damage loss 20–30 Nov in Pune/Kolhapur/Satara with 30-day reporting relief; don't generalize. If date-only fields cannot decide 48-hour boundary, seek timestamp evidence or report precision gap; qualifying outage email under circular 42 may matter. Garage membership from dated baseline plus event history; publication date not necessarily effective date. Grievance policy §R2 gives acknowledgement two working days, resolution 14 days; verified complaint date required. Keep proposed and unverified thresholds out of executable rules.

## 10. Representative end-to-end workflows
- Knowledge: “How much depreciation on tyres?” → classify general knowledge → search governing clause and material schedule → resolve context/ask if needed → answer with clause.
- Claim status/customer: resolve claim → validate ownership/delegation → query claims status and payments if requested → interpret seven official statuses → provide allowed detail only; approved does not mean paid.
- Financial/executive: retrieve claim items and policy → select commencement wording → CTL or repair flow → compute breakdown → final value and exact sources. Official regression example CL-26-0004802 ₹35,970 (stage 04); calculate from inputs, never use this amount as production lookup.
- Approval/manager: verify computed entitlement and claim type → apply CTL and effective scoped circular → standard matrix if no override → identify minimum authority. Never approve.
- Garage: resolve ID/location and queried date → replay effective membership events → cite deciding bulletin; G-185 suspended 31 July, reinstated 9 Oct (stage 06), so history differs from current.
- Multi-turn: resolve “Kitna paisa milega?” using earlier authorized claim reference; check requester and authorization again; compute, distinguish estimate from approved settlement.
- Protected evidence: executive requests manager-only SIU findings → refuse before accessing restricted content. Authorized manager with unreadable/locked evidence → use authorized corroboration or return not_found; no password bypass.

## 11. Internal contracts and public response
Illustrative internal contracts (not official API fields):
- RequestContext: requester, role, conversation_id, as_of, authorized subject/scope.
- OperationPlan: intent(s), resolved identifiers, requested output, authorized typed operations, clarification requirement.
- EvidenceRef: source ID, file name/table, exact clause/page/sheet/cell/time/row where applicable, authority, effective scope, accessible excerpt.
- ToolResult: status, typed value, derived facts, evidence refs, rule IDs, uncertainty, limitations.
- CalculationResult: gross amount, CTL determination, line-level depreciation, eligible labour/consumables, deductible breakdown, final amount, deciding clauses.
- DecisionResult: rule applicability, required authority/next step, conflicts, evidence; no action side effect.
- Public response fields recorded in stage 05:
```json
{"answer":"Evidence-backed explanation","value":null,"sources":[],"refused":false}
```
Numeric value for calculation; normalized status/yes/no for applicable requests; not_found for missing/unreadable evidence (refused false); null and refused false for clarification; null and refused true for unauthorized/prohibited request. Cite exact filename and deciding clause together as required by scorer; DB table source; no masked data leakage via sources. Validate full exact API schema against API.md and use its formatting, not these internal contracts.

## 12. Governance and operational reliability
| Risk | Enforcement point |
|---|---|
| Cross-user or cross-claim leakage | Identity/session scope; row/field filtering; pre-retrieval ACLs; final response masking |
| Executive accessing SIU | Denial before protected store access |
| Request to approve/write | Tool allowlist and read-only DB; refused true |
| Embedded malicious instruction | Treat data as untrusted; schema-validated plan, no document-initiated actions |
| Incorrect wording/date/region | Rule applicability registry and date resolver |
| Unsupported financial result | Validated input completeness, deterministic calculations, reproducible trace |
| Missing/unreadable evidence | Explicit not_found, bounded safe retry; never hallucinate |
| Model failure | Safe deterministic response if supported, otherwise bounded failure; no insecure fallback |
| Citation/PII leakage | Check entire serialized response, including citations and session persistence |
| Cache leakage | Public knowledge cache only for common content; private cache keyed by authorized scope and rule version or disabled |
| Cost/latency overrun | Offline OCR/transcription, narrow retrieval, bounded routes and timeouts, limited generation context |
Production identity requires genuine authentication and server-derived roles; hackathon pre-authenticated interface is not a public production identity design. No exposed credentials, raw sensitive logging, or automatic approvals. Avoid sending sensitive data to providers without permitted handling and minimization. Read-only source integrity checks, secrets in environment, startup checks, health and redacted traces.

## 13. Deployment view and technology mapping (recommendation, not selected stack)
A public role-aware demo/chat UI and POST /ask adapter in a single backend application; all modules run in-process initially, with original SQLite read-only and derived artifacts available on service startup. Offline preparation runs separately as a build/preparation job; do not OCR or transcribe entire corpus per query. Store derived artifacts persistently or package permitted nonsensitive artifacts; do not publish private data or secrets in repository. Provide UI voice input/output and visible evidence; keep same authorization pipeline for both modalities.

Illustrative MVP: Python/FastAPI backend, Python sqlite3 with read-only URI, typed contracts (e.g. Pydantic), local keyword index (e.g. SQLite FTS5 in a separate derived database), optional local semantic search or a permitted managed vector index, local OCR/extraction where feasible, typed rule modules and tables, an LLM adapter with pluggable model, lightweight web UI and separate voice adapter. No mandatory agent framework, distributed microservices, additional transactional database or managed vector service. Technology/provider and hosting choices require separate validation of free-tier constraints, allowed processing, runtime limits and actual API.md. Public deployment, repository naming, two-person team limit, and operational-through-11-AM requirement follow official pack as recorded in stage 05.

## 14. Evaluation and build order
Unit tests: ownership and delegation, role masks (including source strings), exact date boundaries, version V3/V4/V5, completed-month edges (48/49), strict CTL >75%, Nil Dep eligibility and history count, V5 consumables and deductibles, circular applicability, garage effective date, labour formulas, SQL aggregation and future survey detection.
Integration tests: correct source clause, clear conflicts, fallback/clarification/not_found/refusal semantics, no unauthorized tools or source leakage, isolated sessions, voice with visible sources, injection resistance, deadline behavior.
Official evaluation: 44 automated scenarios (110 points) and one voice scenario (4), recorded in stage 05. Financial tolerance normally ₹1; source matching and exact deciding clause in same source entry; required refusal true and incorrect refusal fails; all parts of multi-question scenario must pass; protect information in full serialized answer. Execute unmodified scorer; separately test unseen claims and paraphrases; no hardcoded expected outputs or scorer manipulation. Assess retrieval recall of deciding source, applicability accuracy, numerical accuracy, citation correctness, response completeness, zero unauthorized disclosures, latency (within 60 seconds per question), cost and voice functionality. No achieved KPI or test pass claimed.
Proposed implementation sequence:
1. Lock exact API contract, read-only DB and identity/ownership/masking gates; validate source manifest and high-priority outstanding scans.
2. Implement authorized claim/policy facts and general clause retrieval; basic answer/citation pipeline.
3. Implement versioned financial rules, deterministic calculators, golden regressions and novel boundary cases.
4. Add temporal operations, circular/endorsement traversal, restricted multimodal evidence and contradiction detection.
5. Add multi-turn/Hinglish and voice, integrate eval suites, deploy public demo and verify availability. Test each vertical slice as built rather than defer safety/evaluation.

## 15. Outstanding decisions and limitations
Stage 06 resolves stage 05's V5 Schedule B, night hours, high-use threshold, specified heavy-rainfall relief, grievance duration and labour tier formula findings. Still validate circular 44 currency thresholds/West-3 approval applicability, authorization letter scope, authorized SIU access or corroboration, exact future plastic rate table, audio complaint date, full replacement/correction and endorsement chains, unreadable/encoded/protected evidence and exact API.md schema. Treat uncertain data as unavailable; do not use expected answers to reconstruct hidden rules. Architecture and internal contracts are proposed, not implemented, performance tested or approved provider choices. Stage 07's complete 83-function operation register is not supplied here; this architecture consolidates its essential engineering boundaries and workflows. Next: freeze source validations, confirm architecture, then choose concrete technologies and implement.
