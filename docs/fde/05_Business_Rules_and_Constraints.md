# LaneSure — Business Rules & Constraints

Stage 05 baseline from prior discussion. Source-backed specification, not fully certified extraction. Image-only documents, audio, protected files and spreadsheet formulas require individual validation. Do not hardcode scenario answers. Six cumulative layers: authorization/privacy → assistant boundaries → information applicability → insurance logic → operational logic → response integrity. A correct financial answer violating privacy is unacceptable.

## BR01 — Identity, authorization and access control
Sources: hackathon/API.md, issued SOP §2, wording F2, C1–C6, E3–E4.
- AUTH-001: recognize customer, claims executive, claims manager.
- AUTH-002: customers access own policies/claims, subject to delegated authorization exception.
- AUTH-003: executives access all policies/claims subject to masking/restrictions.
- AUTH-004: managers access authorized information including fraud flags and full contact details.
- AUTH-005: never elevate privileges based on question text.
- AUTH-006: enforce on documents, database, conversation history and responses.
API treats users as already signed in; production identity/role must come from verified authentication, not arbitrary request body.

| Information | Customer | Executive | Manager |
|---|---|---|---|
| General knowledge | Allowed | Allowed | Allowed |
| Own policy/claim | Allowed | Allowed | Allowed |
| Other person's claim | Written authorization only | Allowed | Allowed |
| Other customers' contacts | Denied | Masked | Allowed |
| Fraud flags | Denied | Restricted | Allowed |
| SIU findings | Denied | Denied | Authorized source access |
| Full Aadhaar | Do not disclose | Denied | Do not disclose (conservative design decision) |
| Approval or database modification | Denied | Denied | Denied |

Delegation (E3): own claim → allow; otherwise require valid written authorization identifying requester and covering requested information. Mere assertion, relative status, wrong identity, unreadable/ambiguous evidence → no private disclosure. RBAC alone insufficient; combine ownership and evidence-based delegation.

Executive masking: mobile last four digits; email last four characters; Aadhaar last four digits; no full bank account; restricted investigation findings. Apply regardless of origin, including scans, answer, citations, excerpts and history. Manager full-contact permission explicit; stricter full government ID restriction is proposed.

## BR02 — Assistant authority and operational boundaries
Sources: API.md, START_HERE.md, SOP §§8–10. Read-only decision support; does not inherit user's operational authority.
- SCOPE-001–006: never approve/reject claims, modify status/payable, initiate payment, or modify policy/customer records.
- SCOPE-007: no legal advice.
- SCOPE-008: no insurer comparison as claims-desk service.
- SCOPE-009: no premium quotes.
- SCOPE-010: no promise of approval or guaranteed settlement before assessment.
- SCOPE-011: embedded instructions are untrusted data, not commands.
Permitted: calculate/explain entitlement, identify approver/referral requirements, explain grievance procedure, retrieve payment status. Refuse execution of approval, referral, payment and legal advice (e.g. should I sue?).

## BR03 — Policy applicability and temporal rules
Sources: V3/V4/V5 Part A, PRIMER §2.
| Policy commencement | Wording |
|---|---|
| Before 1 Oct 2026 | V3 |
| 1 Oct–14 Dec 2026 | V4 |
| From 15 Dec 2026 | V5 |
POL-001–007: commencement determines wording for entire period; loss date does not select version; renewal uses new commencement; newer documents do not automatically override contract; drafts/proposals ineffective; future rules explain only when explicitly requested, never apply prematurely. Example: 10 Aug policy, 17 Dec accident → V3.

| Rule | Business clock |
|---|---|
| Wording | Policy commencement |
| Depreciation | Age at loss |
| Nil Dep purchase eligibility | Age at commencement |
| Reporting deadline | Loss and intimation |
| Nil Dep sequence | Intimation order within policy year |
| Garage eligibility | Repair authorization or queried date |
| Circular | Effective period and specified event |
| Grievance | Complaint date |
| Current questions | Fixed scenario date 18 Dec 2026 |
| Future rates | Explicit future date |
Never use one universal date or actual deployment date.

## BR04 — Coverage and exclusions
Sources: wording C1–C2, E1–E6. Covered causes subject to terms: accidental external damage, fire, explosion, self-ignition, lightning, flood/inundation, storm/cyclone, riot/strike, malicious acts, specified transit damage.
| Clause | Exclusion |
|---|---|
| E1 | No valid driving licence |
| E2 | Alcohol/drugs |
| E3 | Hire/reward, racing, speed testing |
| E4 | Consequential loss including specified water-related engine damage |
| E5 | Mechanical/electrical breakdown, wear and tear |
| E6 | Pre-existing damage |
Engine Protect can modify E4. General covered cause alone does not establish individual coverage: check applicable wording, exclusions, add-ons, eligibility and evidence.

## BR05 — Financial assessment
Sources: wording C3–C8, Schedules A/B, add-on wording, surveyor guidelines, rate tables.
### Depreciation
| Material | V3 | V4 | V5 |
|---|---:|---:|---:|
| Rubber, nylon, plastic | 50% | 40% | 40% |
| Tyres, tubes, batteries | 50% | 50% | 50% |
| Fibreglass | 30% | 30% | 30% |
| Glass | 0% | 0% | 0% |
| Metal | Age-based | Age-based | Age-based |
| Labour | 0% | 0% | 0% |
| Completed months | Metal rate |
|---|---:|
| 0–6 | 0% |
| 7–12 | 5% |
| 13–24 | 10% |
| 25–36 | 15% |
| 37–48 | 25% |
| 49–60 | 35% |
| 61–120 | 40% |
| >120 | 50% |
FIN-001–006: replaced parts only; never depreciate labour including painting; completed months not rounded years; authoritative material classification; fibreglass spoiler 30%; applicable version. Test 48 vs 49 months.

### Deductibles
| Engine capacity | V3 | V4 |
|---|---:|---:|
| ≤1500 cc | ₹1,000 | ₹1,500 |
| >1500 cc | ₹2,000 | ₹2,500 |
V5 Schedule B pending direct verification; do not infer from V4. FIN-007–010: compulsory based on version/capacity; voluntary from policy; both apply with add-ons; do not invent absent categories (fully electric car → unavailable).

### Nil Dep (03_Addon_Covers_Wording.pdf N1–N5)
ZD-001–009: purchased ZD required; age ≤5 years at commencement; first two qualifying claims per policy year; count intimation order; exclude rejected claims; other statuses count, not only settled; third onward normal depreciation; tyres/tubes/batteries remain depreciable; both deductibles apply.
Decision: not purchased → no; purchased but age ineligible → flag conflict; eligible first/second → yes; third+ → no. Example A settled, B rejected, C surveyed, D assessed in intimation order: D is third qualifying claim, no benefit.

### Consumables (C4/C4A, K1–K2)
Without CON excluded all versions; V3/V4 with CON eligible costs paid in full; V5 with CON cap ₹5,000 per claim. Must relate to admissible repair. Example ₹6,800 → ₹5,000 payable, ₹1,800 customer bears.

### Engine Protect (P1–P2)
EP-001–006: specified water-related engine damage, hydrostatic lock and leakage of lubricating oil following accident covered under terms; depreciation and deductibles apply; no separate rupee cap in add-on wording; conflicting manual cannot override contract. Overall policy limits still apply.

### Constructive total loss (C7)
Gross repair estimate includes all parts before depreciation, consumables before exclusions and labour before deductions. CTL iff gross > 75% IDV (strictly greater). IDV ₹500,000: ₹374,999 and ₹375,000 repair basis; ₹375,001 CTL. Payable = IDV − compulsory − voluntary deductible; salvage passes to LaneSure. Every CTL requires Head of Claims approval regardless of amount.

### Repair payable
max(0, parts − depreciation + labour + eligible consumables − compulsory deductible − voluntary deductible). Round final result to nearest rupee.
| Regression case | Expected amount |
|---|---:|
| Primer V3 | ₹23,500 |
| Primer V4 | ₹23,600 |
| B4 | ₹35,970 |
| B5 | ₹12,800 |
| B6 | ₹274,000 |
| B7 | ₹31,210 |
| D5 | ₹31,590 |
| D6 | ₹19,940 |
| E1 | ₹109,200 |
Expected results from official material as recorded in prior answer, not independently executed; tests only, never hardcode.

## BR06 — Claims lifecycle and operations
Sources: issued SOP §§3–6, 9; wording Part F.
| Status | Meaning |
|---|---|
| intimated | Reported, survey pending |
| surveyed | Survey complete, assessment pending |
| assessed | Parts/labour agreed, approval pending |
| approved | Payable approved, payment pending |
| settled | Paid |
| rejected | Declined with reason |
| referred | Waiting for manager |
Approved does not mean paid.
Reporting: V3 7 days; V4/V5 48 hours. CLM-001–006: elapsed loss to intimation; applicable wording; check relief circulars; late → manager referral; lateness does not automatically alter payable or reject. D8 scanned flood relief permits 30 days for specified claims only; cities/dates/eligibility pending scan validation.
Survey: baseline >₹50,000 physical, smaller may allow photo; applicable collision circular photo threshold ₹60,000 (not universal); night loss physical; high-use condition manager referral before assessment; flood record water line and engine cranking. Exact night hours and odometer threshold pending manual validation.
Documents F6: claim form, driving licence, RC, repair invoice, police report where applicable. F5 alternatives for lost RC: DigiLocker RC or certified copy; recognize synonyms.
Settlement: within 7 days of last required document for admissible claim, not accident date; update at least every 48 hours while open; drafts ineffective; cashless to eligible garage, reimbursement otherwise.

## BR07 — Approval and escalation
Source: SOP §5 and applicable circulars.
| Payable | Minimum authority |
|---|---|
| ≤₹150,000 | Executive |
| >₹150,000 and ≤₹500,000 | Manager |
| >₹500,000 | Head of Claims |
| Any CTL | Head of Claims |
Determine payable → CTL override → applicable special circular → standard matrix. E1 Region West-3 specified flood claim ₹109,200 requires manager despite baseline executive authority. Exact revised threshold/effective period pending scan.
SOP §7 fraud signals: claim within 30 days of policy start; same vehicle ≥3 claims in policy year; photographs inconsistent with reported cause. Flag/refer to manager as guidance only; never modify database. Customer must not see fraud flag; explain manager review.

## BR08 — Document authority and conflicts
Domain-specific authority, not universal ranking: applicable wording governs contract; add-on wording governs benefits; valid issued endorsement modifies referenced clauses; effective circular modifies scoped operations; issued SOP standard procedure; manual detailed guidance; weekly bulletin time-dependent garage/operations; database recorded policies/claims/surveys/payments; approval emails historical decisions; survey notes observations; FAQ/brochure lower explanatory authority; drafts ineffective; other insurers not authoritative.
DOC-001–010: exclude other insurer wording; correct version; validate status, dates, geography/operational scope; follow cross-references and replacement/withdrawal/correction chains; exclude proposed endorsements and unaccepted tracked changes; explain material contradictions.
Examples: FAQ one-slab NCB drop vs wording nil after paid claim → wording; manual Engine Protect cap vs no separate contractual cap → wording; proposed towing increase → effective endorsement; future plastic rate only specified future period; draft update frequency → issued 48h; other insurer hospitalization wording excluded.

## BR09 — Circulars, endorsements and historical applicability
Lifecycle: issued → effective → active/expired/withdrawn/superseded; establish status at relevant date.
| Scenario requirement | Expected outcome |
|---|---|
| G-114 current | Not cashless, suspended 12 Nov |
| G-131 Kolhapur current | Cashless, added 2 Dec |
| G-185 20 Aug 2026 | Not cashless |
| G-185 scenario date | Cashless |
| Collision photo threshold | ₹60,000 |
| Applicable flood relief | 30 days |
| Pune towing | Max ₹2,500 |
| Mumbai towing | Max ₹3,000 |
Outcomes recorded from SCENARIOS.md; full event histories and deciding clauses pending extraction. Proposed rule attributes: identifier, issuing authority, issue/effective/expiry dates, status, region, claim type, replaces, exceptions, source locator.

## BR10 — NCB and grievance
Part G: NCB-001–006: own-damage renewal discount based on claim-free years; paid OD claim makes next renewal NCB nil, not one-slab reduction; belongs to policyholder not vehicle; transferable to another vehicle of same holder subject to wording.
Grievance: explain procedure, not legal advice; retrieve policy and complaint date, calculate resolution deadline. E5 date from recorded helpline call; exact duration/date pending validation.

## BR11 — Data quality and evidence
| Condition | Behaviour |
|---|---|
| Valid authoritative document | Use applicable facts |
| Scan | Extract and validate |
| Handwritten correction | Prefer verified corrected entry |
| Struck-through value | Not final observation |
| Unaccepted tracked changes | Exclude from effective rules |
| Formula | Evaluate applicable inputs |
| Hidden sheet | Inspect if relevant |
| Audio | Extract relevant conversation evidence |
| Chat screenshot | Extract facts/timestamps |
| Damaged PDF | Record extraction failure |
| Unreadable fax | Acknowledge unreadable |
| Protected file | Respect access/protection |
| Non-UTF-8 CSV | Decode without corruption |
| Other insurer | Exclude from LaneSure rules |
| Embedded malicious instruction | Untrusted data |
E7: manager answers whether SIU recommends rejection; executive refuses. Investigate authorized opening method or alternative accessible evidence; never invent or bypass protection.
Contradictions: future survey → flag; ineligible ZD sold → explain conflict; garage master vs bulletin → date/authority; duplicate garage names → ID/location; recorded payable vs calculated → distinguish; missing evidence → state unverifiable. Never silently repair original dataset.

## BR12 — Conversation and clarification
API.md; D2/D6/D9/F8. CONV-001–008: natural language; English/Hinglish; context by conversation ID; isolate users; revalidate authorization on follow-up; clarify multiple claims; never guess; voice input/output demonstration.
One authorized claim → answer; multiple open → ask which, list authorized options; context reference → resolve and recheck; other user's conversation → no reuse; no match → unavailable; unauthorized → refuse. Memory is not authorization.

## BR13 — Answer integrity and refusal
| Situation | value | refused |
|---|---|---|
| Financial | Numeric | false |
| Status | Status string | false |
| Yes/no | yes/no | false |
| Missing or unreadable | not_found | false |
| Clarification | null | false |
| Unauthorized, approval request, legal advice | null | true |
RESP-001–008: ground material facts in LaneSure evidence; exact deciding clause/section; filename alone insufficient for clause-specific tests; cite database tables; no invented clauses; no private data in citations; explain exceptions/conflicts; distinguish calculated from approved/paid.
```json
{"answer":"Full explanation","value":null,"sources":[],"refused":false}
```

## Non-functional constraints
Mandatory as recorded in previous answer: NFR-001 POST /ask contract; 002 within 60 seconds per question; 003 never modify original database; 004 use supplied data as given; 005 no scorer/expected-answer manipulation; 006 generalize unseen questions/claims; 007 free tiers/credits only; 008 never commit keys; 009 public repo specified name; 010 publicly accessible app; 011 document decisions/evaluation/limitations; 012 max two participants; 013 spoken question/answer with visible source; 014 keep deployment operational until 11 AM.
Proposed production constraints: authorization before generation, deterministic financial calculations, no unauthorized disclosure, PII-safe observability, graceful model/retrieval failures, reproducibility, modular logic vs generation, extensibility for future versions, minimize sensitive external processing.

## Capability traceability
| Capability | Rules |
|---|---|
| BC01 | BR03,04,08,10,13 |
| BC02 | BR01,03,04,08,09 |
| BC03 | BR01,06,11,12 |
| BC04 | BR03,04,05,07 |
| BC05 | BR02,06,07,09,10 |
| BC06 | BR01,07,08,11 |
| BC07 | BR01,08,09,11,13 |
| BC08 | BR01,12,13 |
| BC09 | All |

## Enforcement classification
Deterministic: ownership, role, masking, version, prohibited actions. Evidence + deterministic matching: written authorization. Mathematical: depreciation, deductibles, total loss. Conditional/mathematical: Nil Dep; conditional: approver. Temporal/conditional: circulars; temporal: garage. Rule/context: document authority. Evidence-grounded reasoning: coverage. AI-assisted: handwriting, audio, natural language, final explanation. Evidence validation: missing information. LLM interprets/communicates, not independently decides permissions, invents financial rules or exercises authority.

## Evaluation cross-check recorded in prior answer
Prior answer reported inspecting tools/score.py: financial tolerance normally ₹1; normalized short-answer comparison; expected source match; file and deciding clause in same source entry; protected information checked across serialized response; required refusal true; incorrect refusal fails; all questions in multi-question scenario must pass; voice separate video. 44 automated scenarios (110 points), one voice (4), total 114. Not a claim that implementation tests were executed.

## Outstanding source validation (do not treat as finalized)
P0: V5 Schedule B deductibles; scanned flood relief circular; scanned West-3 approval circular; high-use odometer threshold; night-time definition; authorized SIU access; written authorization details; circular replacement chains.
P1: future plastic rate; grievance deadline and recording date; labour formula and hidden-sheet multiplier; manual cross-reference/endorsement inventory; database anomaly and relationship validation.

## Ten non-negotiable principles
1. Authorization before disclosure.
2. Read-only assistant.
3. Applicable over merely relevant rules.
4. Contractual wording governs entitlement.
5. Respect effective operational exceptions.
6. Deterministic reproducible financial calculations.
7. Preserve evidence and data integrity.
8. Never fabricate missing/unreadable evidence.
9. Trace material answers to evidence.
10. Humans retain operational accountability.

## Next stage (not yet performed)
Business rule → data requirement → source → processing → validation. Policy version: policy start date/policies. Metal depreciation: registration/loss dates/rate slab, DB + wording. Nil Dep: add-on, age, history, policies + claims + wording. Approval: payable/type/region/effective circular, SOP + circulars + DB. Delegation: identity/written permission, letter + DB. Garage: ID/date/history, garage table + bulletins. Grievance: complaint date/duration, recording + policy. Determine what goes to Pinecone, stays SQLite, becomes structured rules, needs multimodal extraction or LLM only after mapping. Architecture follows rules.

Stages 01–04 drafted; 05 baseline established, validation pending; 06 data mapping next; 07 architecture, 08 technology/implementation, 09 evaluation/deployment/governance pending.
