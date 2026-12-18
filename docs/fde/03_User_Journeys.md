# LaneSure — User Journeys

Three jobs: customer understands; executive assesses; manager decides. Journeys are illustrative, not measured LaneSure workflows.

## Customer
JTBD: When my vehicle is damaged, help me understand what my insurance covers, what I need to do, how much I may receive and what is happening with my claim.
Needs: functional coverage/status/payable; emotional certainty; financial personal expenses; transparency about decisions; convenience without repeated calls.

| Stage | AS-IS pain | TO-BE question / capability |
|---|---|---|
| Before accident | Complicated insurance language | Understand benefits (BC01, BC02) |
| Accident | Confusing coverage | Does my policy cover flood damage? (BC02, BC05) |
| Intimation | Uncertain procedure | What documents do I need? (BC05) |
| Survey | Limited visibility | Has my survey completed? (BC03) |
| Assessment | Unclear deductions | How much will insurance pay? (BC04) |
| Approval | Repeated status checks | On-demand status (BC03) |
| Settlement | Unclear final amount | Why was depreciation deducted? (BC03, BC04, BC07) |
| Grievance | Unclear complaint process | What can I do if I disagree? (BC03, BC05) |

Before → after: routine calls → self-service; complex documents → plain language; repeated updates → on-demand information; unclear deductions → breakdown; uncertain rejection → evidence-backed explanation; unclear complaint procedure → next-step guidance. Uncertainty → understanding → clarity. The assistant reduces information gaps, not settlement time by itself.

## Claims executive
JTBD: When I receive a claim, help me quickly understand the case, identify applicable rules, calculate the correct payable amount and determine the appropriate next action.
Needs: productivity, accuracy, confidence, consistency, customer communication and compliance with approval authority.

| Stage | TO-BE requirement | Capability |
|---|---|---|
| Receive case | Retrieve claim and policy | BC02, BC03 |
| Review evidence | Understand survey and damage | BC07 |
| Assess coverage | Identify applicable rules | BC01, BC02 |
| Calculate entitlement | Determine payable | BC04 |
| Identify exceptions | Check circulars and discrepancies | BC05, BC06 |
| Prepare decision | Identify approval authority | BC05 |
| Communicate outcome | Explain assessment with evidence | BC07, BC08 |

AS-IS: switches sources and manually interprets rules. TO-BE: asks to assess CL-XXXX and explain deductions and approval requirements; assistant consolidates policy, claim, survey, rates and rules; executive reviews and acts. Before → after: document search → consolidated evidence; manual rule identification → contextual rules; manual calculations → breakdown; dependence on colleagues → institutional knowledge; overlooked exceptions → relevant exception information; drafting from scratch → evidence-backed explanations. Investigate → assess → recommend.

## Claims manager
JTBD: When a claim is escalated to me, help me understand the complete case, identify risks and inconsistencies, and determine whether the proposed assessment is justified.
Needs: decision-making, governance, risk management, accountability, exception handling and financial control.

AS-IS: receive escalation; request supporting information; review documents and rules; investigate restricted findings; verify calculation and approval requirements; request more information; make and document decision.

| Stage | TO-BE requirement | Capability |
|---|---|---|
| Receive escalation | Understand case | BC03 |
| Review assessment | Verify payable | BC04 |
| Investigate exception | Review risks and inconsistencies | BC06 |
| Verify compliance | Check applicable rules | BC02, BC05 |
| Validate evidence | Inspect documents | BC07 |
| Make decision | Consolidated explanation | BC08 |

Assistant provides case/referral summary, financial assessment, inconsistencies, authorized fraud/SIU findings, clauses and approval requirements. Manager decides. Before → after: reconstruct cases → consolidated information; depend on summaries → inspect evidence; manual compliance checks → rule references; search investigations → authorized findings; collect information → review decision. Review → validate → decide.

## Integrated journey
Customer reports and understands claim → executive assesses and recommends → manager reviews only escalated/applicable cases → human operation makes decision → customer receives explanation. BC08 and BC09 support all stages. Actual claim processing remains outside the assistant.
