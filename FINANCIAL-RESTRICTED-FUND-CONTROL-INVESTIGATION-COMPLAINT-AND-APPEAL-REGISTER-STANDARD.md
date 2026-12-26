
# Financial Restricted Fund Control Investigation Complaint and Appeal Register Standard

**Organization:** New World Order Health and Wellbeing Ministries DAO, LLC  
**Department:** Financial Administration  
**Document Type:** Register and Data Standard  
**Status:** Proposed — Requires Formal Approval  
**Version:** 1.0

---

## 1. Purpose

This standard establishes the centralized recordkeeping requirements for complaints, reconsideration requests, and appeals associated with restricted-fund control investigations.

It provides consistent identifiers, status definitions, ownership, validation rules, reporting requirements, and links to related investigation records.

## 2. Scope

The register covers:

- Complaints about investigation procedures.
- Complaints about financial control decisions.
- Factual correction requests.
- Reconsideration requests.
- Appeals under an established organizational process.
- Privacy and confidentiality complaints.
- Conflict-of-interest concerns.
- Retaliation allegations.
- Follow-up and corrective-action records.

## 3. Register Ownership

Financial Administration maintains the register.

Compliance and Privacy provides oversight for matters involving confidentiality, privacy, conflicts, or sensitive disclosures.

An independent reviewer must be assigned when required by the applicable procedure.

## 4. Unique Identifier

Assign each complaint or appeal a unique identifier.

Recommended format:

`SFR-CAP-YYYY-NNNNN`

Example:

`SFR-CAP-2026-00001`

The identifier must not include a person's name, donor information, account number, or other sensitive data.

## 5. Required Fields

| Field | Description |
|---|---|
| case_id | Unique complaint or appeal identifier |
| investigation_id | Related investigation |
| decision_id | Related original decision |
| received_at | Submission timestamp |
| case_type | Complaint, reconsideration, or appeal |
| category | Standard issue category |
| stakeholder_reference | Verified stakeholder reference |
| verification_status | Identity/authority review |
| requested_remedy | Requested action |
| assigned_reviewer | Responsible reviewer |
| independence_status | Conflict and independence review |
| priority | Assigned urgency |
| applicable_deadline | Verified deadline, if applicable |
| status | Current workflow state |
| outcome | Final determination |
| corrective_action_ids | Related corrective actions |
| notification_reference | Related communication |
| closed_at | Closure timestamp |
| audit_reference | Audit event reference |

## 6. Standard Case Types

Accepted values:

- `COMPLAINT`
- `RECONSIDERATION`
- `APPEAL`
- `PRIVACY_COMPLAINT`
- `CONFLICT_OF_INTEREST_COMPLAINT`
- `RETALIATION_ALLEGATION`
- `OTHER_REVIEW_REQUEST`

## 7. Standard Issue Categories

- `INVESTIGATION_PROCESS`
- `FACTUAL_ACCURACY`
- `EVIDENCE_HANDLING`
- `FINANCIAL_CONTROL`
- `DECISION_AUTHORITY`
- `CONFLICT_OF_INTEREST`
- `PRIVACY_OR_CONFIDENTIALITY`
- `DELAY_OR_NONRESPONSE`
- `CORRECTIVE_ACTION`
- `RETALIATION`
- `OTHER`

## 8. Status Definitions

| Status | Meaning |
|---|---|
| `RECEIVED` | Submission registered |
| `ACKNOWLEDGMENT_PENDING` | Receipt confirmation pending |
| `ACKNOWLEDGED` | Receipt confirmed |
| `VERIFICATION_PENDING` | Identity or authority review pending |
| `SCOPE_REVIEW` | Eligibility and routing assessment |
| `ASSIGNED` | Reviewer appointed |
| `INDEPENDENCE_REVIEW` | Conflict assessment underway |
| `UNDER_REVIEW` | Substantive review underway |
| `INFORMATION_REQUESTED` | Additional information needed |
| `DECISION_PENDING` | Authorized determination pending |
| `FOLLOW_UP_REQUIRED` | Corrective or administrative action outstanding |
| `RESPONSE_APPROVED` | Response approved for delivery |
| `RESPONSE_SENT` | Determination communicated |
| `CLOSED` | Closure requirements satisfied |
| `WITHDRAWN` | Submission withdrawn where permitted |
| `REFERRED` | Referred to another authorized process |
| `OUT_OF_SCOPE` | Not covered by this procedure |

## 9. Priority Levels

- `CRITICAL`: Immediate safety, active misuse, or serious privacy/security concern.
- `HIGH`: Material financial discrepancy, significant evidence, or time-sensitive obligation.
- `NORMAL`: Standard complaint or review request.
- `LOW`: Administrative or non-urgent process inquiry.

Priority must reflect urgency and potential impact, not whether the allegation is believed to be true.

## 10. Validation Rules

The register must enforce:

- Unique case identifiers.
- Valid related investigation references.
- Valid decision references where applicable.
- Approved case types and categories.
- Assigned reviewer before substantive review.
- Documented independence assessment.
- Valid status transitions.
- Required outcome before closure.
- Required notification references where applicable.
- Preserved audit history.

## 11. Related Record Linkage

Each case should link to relevant:

- Investigation record.
- Original decision.
- Revised decision.
- Evidence record.
- Stakeholder response.
- Corrective-action plan.
- Notification record.
- Audit finding.
- External referral record, where authorized.

Use references to source records instead of unnecessary duplication.

## 12. Access and Confidentiality

Apply least-privilege access.

- Intake personnel may create and route submissions.
- Assigned reviewers may access records necessary for their review.
- Compliance personnel may access records within their oversight authority.
- Governing representatives may access information as authorized.
- Stakeholders receive only approved disclosures.

Retaliation allegations and privacy complaints require appropriate restricted handling.

## 13. Register Review

Review the register at least monthly for:

- Unacknowledged submissions.
- Unverified requests.
- Unassigned cases.
- Missing independence checks.
- Overdue reviews.
- Pending determinations.
- Outstanding corrective actions.
- Unsent decisions.
- Incomplete closure records.

Escalate critical and high-priority matters without waiting for the monthly review.

## 14. Reporting Metrics

Permitted metrics include:

- Total complaints and appeals.
- Cases by category.
- Cases by priority.
- Average review duration.
- Overdue case count.
- Outcome distribution.
- Number of corrected decisions.
- Number of independent reviews.
- Corrective-action completion rate.
- Repeat issue categories.

Use aggregated reporting wherever possible.

## 15. BEAST 3.0 Data Model

The conceptual system may include:

- `InvestigationComplaint`
- `InvestigationAppeal`
- `ComplaintCategory`
- `AppealAssignment`
- `IndependenceReview`
- `ReviewEvidence`
- `ReviewDecision`
- `ReviewStatusEvent`
- `ReviewNotification`
- `ReviewCorrectiveAction`

Implementation must include authorization checks, referential integrity, audit history, and privacy safeguards.

## 16. Retention and Archiving

Retain records under the approved retention schedule, applicable agreements, and legal holds.

Archived records must remain searchable by authorized personnel and protected against unauthorized modification.

## 17. Review and Approval

Review annually and whenever investigation or complaint-handling procedures materially change.

**Standard owner:** Financial Administration  
**Oversight:** Compliance and Privacy  
**Approved by:** ____________________  
**Approval date:** ____________________  
**Effective date:** ____________________
