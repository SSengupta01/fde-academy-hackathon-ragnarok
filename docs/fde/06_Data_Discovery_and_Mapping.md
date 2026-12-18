# LaneSure — Stage 06 Data Discovery and Mapping

Reviewed only the ZIP's data/ folder. It contains 107 document files and 11 database files: SQLite, a SQL dump and nine CSV exports. The three Excel workbooks are inside documents/. This is a capability-level map with targeted content checks. Individual recordings, scans and document chains still require validation before relying on their exact contents.

## Capability → evidence map

| Capability | Information needed and exact source | How to use it |
|---|---|---|
| BC01 Insurance knowledge | Policy wording V3 (02), V4 (01), V5 (15), add-on wording (03), surveyor guidelines (05), rate tables (06) | Retrieve wording and clause. Use the guidelines for material classification. Treat FAQ (08) and brochure (09) as explanatory. |
| BC02 Policy intelligence | policies.start_date, end_date, wording_version, addons, registration_date, ncb_pct and customer_id; claims.loss_date and cause; wording, add-on wording and Manual (16) endorsement register | Select wording by policy start date and cross-check recorded version. Apply only approved, effective amendments within scope. |
| BC03 Claims intelligence | claims.status, last_updated, rejection_reason, loss_city; surveys.survey_date and survey_type; payments.paid_on and amount; grievances.raised_on and status | Query SQLite read-only. Scope ownership through policies.customer_id. Use recorded payment entries to confirm settlement amounts. Keep recorded payable distinct from recalculated entitlement. |
| BC04 Financial assessment | claim_items.action, category, material, part_cost, labour_cost; policies.registration_date, engine_cc, idv, voluntary_deductible and addons; claims.loss_date, intimation_date and status; wording schedules, add-on wording and workbooks 06 and 26 | Use the applicable schedules and deterministic calculation. Use policy claim history for Nil Dep. Use the labour rate card for rate questions or when governing rules require it. Retain source rows and clauses. |
| BC05 Operational guidance | Issued SOP (04), survey guidelines (05), manual (16), circulars (10), bulletins (11), network snapshot (07), regional memos (29), grievance policy (14); claims.cause, loss_city, garage_id, estimate_amount, mode; garages.city and city_tier; grievances.raised_on | Evaluate effective dates, relevant event date, cause and region. Reconstruct garage eligibility by garage ID and dated events. Use staff.role for recorded approver review and the applicable SOP/circular to determine required authority. |
| BC06 Risk and compliance | claims.fraud_flag and approver_id; surveys.remarks and survey_date; staff.role; approval emails (12); protected SIU PDF (23); proposed SOP (25) and archive | Filter restricted data by role. Flag inconsistencies. Use approval emails as case evidence, and check draft/issued status before applying rules. |
| BC07 Evidence intelligence | Survey field note (17), authorization letter (18), helpline recording (19), helpline transcripts (13), fax (27), chat image (28), scanned circulars (10), XLSX tables and images | OCR scans, visually verify handwriting and corrections, transcribe audio and retain page/time/cell locators. Link evidence to claims by an identifier or corroborated reference. |
| BC08 Conversational assistance | customers.preferred_language plus authorized claim/policy identifiers; chat and transcript files illustrate vocabulary | Question language and follow-up references come from the request and session. Use preferred_language as a hint. Recheck authorization for each resolved reference. |
| BC09 Governance and safety | Ownership chain, approved SOP and policy privacy clauses, authorization scan (18), customer contact fields and sensitive text in evidence | Role and requester identity come from request/auth context. Apply ownership, scoped written delegation and masking before disclosure. Treat document and SQL free text as evidence. |

Document numbers refer to exact ZIP prefixes inside data/documents/. Files 22–25 need separate handling: PDF 22 failed extraction, PDF 23 requires a password, CSV 24 uses a non-UTF-8-compatible encoding that needs confirmation, and DOCX 25 is under review. Keep other insurers' documents (21), the facilities notice (30), and archived drafts out of LaneSure rule selection.

## SQLite join map

| Table | Rows | Link or purpose |
|---|---:|---|
| customers | 2,400 | customer_id links to policies.customer_id |
| policies | 3,000 | policy_no links to claims.policy_no |
| claims | 1,150 | claim_no anchors facts and child records |
| claim_items | 4,454 | claim_no; parts, labour, actions and category |
| surveys | 1,097 | claim_no; survey details and observations |
| payments | 755 | claim_no; payment date and amount |
| garages | 120 | garage_id links to claims.garage_id; 60 distinct names each repeat |
| staff | 36 | staff_id matches claims.approver_id; logical join, no declared FK |
| grievances | 90 | Logical links via claim_no and customer_id; no declared FK |

Aggregate each child table separately before joining totals. Joining multiple item, survey and payment rows directly can multiply values. An actual query found 16 surveys dated after the 18 December 2026 scenario date. Preserve and flag these records.

## Verified details that affect the build

- The three workbooks are 06_Rate_Tables.xlsx (Depreciation, Metal_by_age, Compulsory_deductible, NCB, Approval_limits), 07_Network_Garages_as_of_2026-11-01.xlsx (Network), and 26_Labour_Rate_Card_2026.xlsx (Rates_2026, hidden Multipliers and very-hidden Rates_2025_superseded).
- The labour card has 18 formulas, with sampled evaluated cells missing cached results. Calculate the formulas using the relevant base rate and hidden tier multiplier (1.25, 1.00, 0.85), with source rounding. Example: ₹2,400 painting base × 1.25 = ₹3,000 per panel. Exclude the superseded sheet from current rates.
- V5 Schedule B confirms ₹1,500 through 1,500 cc, and ₹2,500 above 1,500 cc. Use the policy schedule as the deciding source.
- The manual defines night-time loss as 11 PM–5 AM (§1.16); §4.7 requires physical survey. Its high-use referral rule applies when odometer exceeds 150,000 km (§4.6).
- Circular 43 applies the ₹60,000 collision photo-assessment limit from 14 December and preserves the manual's night/high-use overrides. Circular 41 gives 30 days for specified heavy-rainfall own-damage losses from 20–30 November in Pune, Kolhapur and Satara; the photo exception uses assessed payable up to ₹50,000. Circular 44 governs approval separately; verify currency values visually before encoding its thresholds.
- Loss and intimation fields are date-only. When hours decide a 48-hour boundary, look for corroborated timestamped evidence or explain the precision gap. Circular 42 makes qualifying outage-window email time relevant.
- The network snapshot is dated 1 November. Bulletins show G-185 suspended from 31 July and reinstated from 9 October. G-114 was suspended from 12 November and G-131 joined from 2 December. Use effective dates inside the bulletin, which can differ from publication dates.
- Grievance policy §R2 gives two working days to acknowledge and 14 days to resolve. The helpline recording's complaint date remains unverified; avoid substituting the file date.
- The future rate addendum (20) applies to policy starts from 1 January 2027. Its approved table requires visual extraction. The protected SIU file needs an authorized access route or corroborating authorized evidence.

## Data preparation for Codex

Keep three usable views: read-only SQLite records; searchable approved rules with document, clause, status, effective dates, region and scope; and case evidence with access restrictions and source locators. Structure rates, dates and current/historical garage events for deterministic lookup. Verify sampled formula outputs and visually check OCR for money, dates, identifiers and crossed-out values. Keep customer contacts and restricted case evidence out of shared search indexes. Preserve original files.
