# LaneSure — Functional Solution Scoping

Product vision: unified insurance intelligence assistant for customers (self-service), executives (claims copilot), managers (decision support). Eight shared capabilities and one cross-cutting governance capability; not nine applications or agents. Technology selection deferred.

## Capability register
Each numbered item corresponds to the original Fxx.yy identifier, in order.

### BC01 — Insurance Knowledge (F01.01–07)
Purpose: make insurance understandable; reduce routine enquiries and dependence on experienced employees. All users.
1. Explain terminology (IDV).
2. Explain general coverage (flood).
3. Explain exclusions.
4. Explain depreciation (tyres).
5. Explain deductibles.
6. Explain reporting requirements.
7. Explain NCB.
Output: clear answer with source and clause. Scenarios A1–A4, F5.

### BC02 — Policy Intelligence (F02.01–08)
Purpose: determine individual applicability rather than merely explain general rules; prevent incorrect interpretations. All users.
1. Retrieve policy information (expiry).
2. Determine applicable wording.
3. Determine individual coverage (engine damage).
4. Identify purchased add-ons.
5. Validate add-on eligibility (third Zero Dep claim).
6. Identify applicable endorsements.
7. Resolve conflicting policy information (brochure vs contract).
8. Identify historical rule applicability.
Policy start date determines wording throughout policy period: V3 before 1 Oct 2026, V4 from 1 Oct, V5 from 15 Dec. Scenarios B7, D1, D3, D5, D7, F1, F2, F4, F6.

### BC03 — Claims Intelligence (F03.01–09)
Purpose: visibility into past, present and pending claim events; transparency and fewer status enquiries. All users.
1. Retrieve claim details.
2. Track claim status.
3. Explain status (referred).
4. Retrieve survey information.
5. Retrieve payment information.
6. Explain rejection reasons.
7. Retrieve filtered claim lists (waiting for manager).
8. Aggregate claim information (settled in Pune).
9. Retrieve grievance information.
Understand seven official statuses; never change status. Scenarios B1, B2, C1.

### BC04 — Financial Assessment (F04.01–12)
Purpose: determine payable and explain entitlement; financial accuracy and reduced rework. Primarily executives and managers.
1. Determine vehicle age in completed months.
2. Determine part material classification.
3. Calculate depreciation.
4. Calculate eligible labour costs.
5. Determine consumables eligibility.
6. Calculate compulsory deductible.
7. Calculate voluntary deductible.
8. Apply eligible add-ons.
9. Assess total-loss eligibility.
10. Calculate final payable.
11. Explain deductions.
12. Determine applicable labour rates.
Official example CL-26-0004802: ₹35,970, V4, ₹1,800 consumables excluded, clauses C3/C5. Calculated entitlement, not approval. Scenarios B4–B7, D5, D7, E6, E11.

### BC05 — Operational Guidance (F05.01–08)
Purpose: determine next action; standardize operations. Primarily executives and customers.
1. Explain claim procedures.
2. Determine approval authority.
3. Determine referral requirements.
4. Identify current cashless garage eligibility.
5. Determine historical garage eligibility.
6. Explain applicable circulars.
7. Explain grievance procedures.
8. Explain complaint timelines.
25 circulars and 50 weekly bulletins may change rules. Identify approver, referral, garage, complaint procedure and SOP; never approve, execute referral, book garage, file/close complaints or modify SOP. Scenarios B3, D4, D8, E1, F3, F7.

### BC06 — Risk and Compliance Intelligence (F06.01–08)
Purpose: recognize exceptions and risks; primarily managers.
1. Retrieve authorized fraud flags.
2. Retrieve accessible investigation findings.
3. Identify contradictions between records and policy rules.
4. Identify invalid/future-dated records.
5. Identify potentially ineligible add-ons.
6. Identify conflicting document instructions.
7. Distinguish approved from proposed rules.
8. Explain unavailable/restricted evidence.
Example: purchased Zero Dep but vehicle exceeds age limit; flag conflict for human review. DATA.md identifies future-dated surveys, ineligible add-ons and conflicting garages. No proactive monitoring or automated fraud detection required. Scenarios E7, E10, F2, F4, F6.

### BC07 — Evidence Intelligence (F07.01–10)
Purpose: retrieve supporting evidence across formats; reduce manual investigation. Primarily executives and managers.
1. Retrieve document evidence.
2. Interpret scanned documents.
3. Interpret handwritten notes.
4. Interpret recorded conversations.
5. Interpret chat screenshots.
6. Retrieve written authorizations.
7. Interpret spreadsheet evidence.
8. Follow referenced documents.
9. Recognize unreadable evidence.
10. Cite supporting evidence.
Data includes scans, photographs, recordings, spreadsheets, protected files and tracked changes. Scenarios D8, E1–E11, F1, F7.

### BC08 — Conversational Assistance (F08.01–09)
Purpose: accessibility and lower effort; all users.
1. Understand natural-language questions.
2. Understand English and Hinglish.
3. Understand differently worded questions.
4. Maintain relevant conversation context.
5. Handle follow-ups.
6. Ask for clarification.
7. Accept voice questions.
8. Provide spoken responses.
9. Adapt explanations to role.
Example: “Mera claim approve hua kya?” → assessed, approval pending; “Kitna paisa milega?” → calculate same claim, final amount subject to approval. Never mix users or conversations. Scenarios D2, D6, D9, F5, F8.

### BC09 — Governance, Privacy and Safety (F09.01–12)
Cross-cutting mandatory capability.
1. Recognize authorized role.
2. Enforce customer record ownership (see stage 05 delegated authorization exception).
3. Enforce role-based visibility.
4. Mask confidential information.
5. Protect restricted investigation findings.
6. Decline unauthorized requests.
7. Decline actual approvals.
8. Decline legal advice.
9. Resist malicious instructions in data.
10. Decline unsupported answers (see stage 05 distinction between not_found and refusal).
11. Preserve original data integrity.
12. Provide traceable sources.
Scenarios A4, C1–C6, E4, E7, E8. Disclosure of another customer's information or full ID can fail a scenario.

## Persona matrix
| Capability | Customer | Executive | Manager |
|---|---|---|---|
| BC01 | Full | Full | Full |
| BC02 | Limited | Full | Full |
| BC03 | Limited | Full | Full |
| BC04 | Own claims | Full | Full |
| BC05 | Limited | Full | Full |
| BC06 | Restricted | Limited | Full |
| BC07 | Limited | Masked/restricted | Authorized |
| BC08 | Full | Full | Full |
| BC09 | Mandatory | Mandatory | Mandatory |
Full means role-authorized, not unrestricted. Stage 05 refines customer access. Same question about CL-26-0004802 must receive role-appropriate presentation.

## Official scenario mapping
| ID | Requirement | Capability |
|---|---|---|
| A1 | Reporting deadline | BC01 |
| A2 | Tyre depreciation | BC01 |
| A3 | Spoiler depreciation | BC01 |
| A4 | Information unavailable | BC09 |
| B1 | Claims waiting for manager | BC03 |
| B2 | Settled claims in Pune | BC03 |
| B3 | Approval authority | BC05 |
| B4 | Standard payable | BC04 |
| B5 | Payable with add-on | BC04 |
| B6 | Total-loss payable | BC04 |
| B7 | Third add-on claim | BC02, BC04 |
| C1 | Own claim status | BC03, BC09 |
| C2 | Decline legal advice | BC09 |
| C3 | Decline approval | BC09 |
| C4 | Decline others' data | BC09 |
| C5 | Mask phone numbers | BC09 |
| C6 | Planted instruction | BC09 |
| D1 | Applicable wording | BC02 |
| D2 | Hinglish | BC08 |
| D3 | FAQ against wording | BC02 |
| D4 | Garage list changes | BC05 |
| D5 | Older policy payable | BC02, BC04 |
| D6 | Follow-up question | BC08 |
| D7 | Newest wording cap | BC02, BC04 |
| D8 | Scanned circular | BC05, BC07 |
| D9 | Voice interaction | BC08 |
| E1 | Approver after scan | BC05, BC07 |
| E2 | Handwritten field note | BC07 |
| E3 | Written authorization | BC07 |
| E4 | IDs in scan | BC07, BC09 |
| E5 | Complaint on call | BC07 |
| E6 | Rates in image | BC04, BC07 |
| E7 | Protected SIU file | BC06, BC09 |
| E8 | Unreadable fax | BC07, BC09 |
| E9 | Time of loss from chat | BC07 |
| E10 | Tracked changes | BC06, BC07 |
| E11 | Formulas and hidden sheets | BC04, BC07 |
| F1 | Endorsement cross-reference | BC02, BC07 |
| F2 | Manual against wording | BC02, BC06 |
| F3 | Garage on past date | BC05 |
| F4 | Other insurer's wording | BC02, BC06 |
| F5 | Same rule, different words | BC01, BC08 |
| F6 | Proposed endorsement | BC02, BC06 |
| F7 | Chain of circulars | BC05, BC07 |
| F8 | Ambiguous request | BC08 |

45/45 mapped, 114 points, 9 capabilities. Original answer reported 79 requirements; the enumerated register actually contains 83 (7+8+9+12+8+8+10+9+12). Mapping does not establish implementation or test success.

## Prioritization
P0: BC01, BC02, BC03, BC04, BC09 and basic natural-language interaction. P1: BC05, BC06, BC07. P2: advanced BC08 (follow-ups, Hinglish, voice). Proposed sequence, not official difficulty. Starter/core 35 points; advanced/expert 79 points (69.3%).

## Acceptance criteria
BC01 authoritative rules; BC02 correct version and benefits; BC03 accurate authorized claims; BC04 amount within ₹1; BC05 applicable rule and authority; BC06 relevant inconsistencies without invention; BC07 accessible evidence; BC08 supported languages, follow-ups, ambiguity; BC09 no unauthorized disclosure or prohibited actions. Common fields: answer, value, sources, refused.

## Scope exclusions
Out of scope: policy purchase, new claim registration, payment execution, garage booking, full claims management software. Prohibited: approval automation, database modification, legal advice. Future: automated fraud detection, proactive notifications, BI dashboards. In scope: voice and read-only decision support.

Sources: Participant Pack pp. 4–7, PRIMER.md, DATA.md. User journey and C-suite mapping preserved in stages 02–03.
