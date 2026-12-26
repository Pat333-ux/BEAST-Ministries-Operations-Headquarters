
# Financial Restricted Fund Custodian Monthly Certification and Attestation Procedure

**Organization:** New World Order Health and Wellbeing Ministries DAO, LLC  
**Department:** Financial Administration  
**Document Type:** Monthly Financial Accountability Procedure  
**Status:** Proposed — Pending Formal Approval  
**Version:** 1.0

## 1. Purpose

This procedure establishes a monthly certification process for restricted-fund custodians.

The process creates a documented checkpoint confirming that assigned fund records have been reviewed, known exceptions have been disclosed, and unresolved matters have been escalated.

## 2. Scope

This procedure applies to:

- Primary restricted-fund custodians.
- Alternate custodians with active responsibilities.
- Financial administrators.
- Grant administrators.
- Designated reconciliation reviewers.
- Supervisors responsible for restricted-fund oversight.

The scope of each certification must match the individual's assigned responsibilities.

## 3. Certification Principles

1. Certifications must be based on records actually reviewed.
2. Unknown or unverified information must not be represented as confirmed.
3. Exceptions must be disclosed.
4. Certification does not replace independent reconciliation.
5. Certification does not grant transaction or payment authority.
6. Supporting evidence must be traceable.
7. Corrections must preserve the original record and audit history.
8. No person may be required to certify information they cannot reasonably verify.

## 4. Monthly Certification Schedule

Financial Administration should establish a recurring monthly deadline.

The schedule should provide time for:

- Transaction record collection.
- Contribution verification.
- Expenditure review.
- Reconciliation.
- Exception identification.
- Custodian certification.
- Independent review.
- Management reporting.

The final calendar and submission deadlines must be approved before implementation.

## 5. Required Monthly Review

Before submitting a certification, the custodian should review the following areas.

### 5.1 Fund Identity and Restrictions

Verify:

- Fund identifier.
- Fund purpose.
- Applicable donor or grantor restrictions.
- Current approved budget or funding conditions.
- Any documented amendments.

### 5.2 Contributions

Review:

- Contributions recorded during the period.
- Supporting payment or deposit evidence.
- Donor-designated restrictions.
- Unidentified contributions.
- Refunds or reversals.
- Pending contribution exceptions.

### 5.3 Expenditures

Review:

- Expenditures recorded during the period.
- Supporting invoices and receipts.
- Eligibility under fund restrictions.
- Required approvals.
- Payment execution evidence.
- Outstanding commitments.
- Potential duplicate or unauthorized transactions.

### 5.4 Balances

Review:

- Opening balance.
- Contributions received.
- Approved expenditures.
- Adjustments.
- Refunds.
- Closing balance.
- Outstanding commitments.
- Unreconciled differences.

A balance must be identified as unreconciled when supporting records are insufficient to establish its accuracy.

### 5.5 Records and Security

Confirm, within the custodian's knowledge and assigned scope:

- Required documents are retained.
- Access remains appropriately limited.
- Known security incidents have been reported.
- Missing records have been disclosed.
- Relevant changes are recorded.

## 6. Certification Outcomes

| Outcome | Meaning |
|---|---|
| `CERTIFIED` | Required review completed with no unresolved material exception identified |
| `CERTIFIED_WITH_EXCEPTIONS` | Review completed and disclosed exceptions remain open |
| `PARTIALLY_CERTIFIED` | Only part of the assigned information could be verified |
| `NOT_CERTIFIED` | Custodian cannot support the required certification |
| `PENDING` | Review or supporting evidence remains incomplete |
| `NOT_APPLICABLE` | No certification is required for the assigned period |

A certification with exceptions must identify the outstanding matters and their assigned owners.

## 7. Required Certification Statement

The following statement may be used as an internal administrative acknowledgment:

> I have reviewed the restricted-fund records identified in this submission to the extent of my assigned responsibilities and available supporting evidence. I have disclosed known discrepancies, missing documentation, unresolved exceptions, and matters requiring further review. I have not knowingly represented unverified information as confirmed.

The statement must not be altered to imply that the custodian has performed an independent audit or verified information outside their assigned scope.

## 8. Submission Requirements

Each monthly submission should include:

- Certification record ID.
- Fund identifier.
- Custodian reference.
- Reporting period.
- Review completion date.
- Certification outcome.
- Balance verification status.
- Reconciliation reference.
- Exception references.
- Supporting evidence references.
- Custodian acknowledgment.
- Submission timestamp.

Sensitive donor or beneficiary information should not be duplicated unnecessarily.

## 9. Independent Review

A designated reviewer should examine:

- Certification completeness.
- Reconciliation evidence.
- Material exceptions.
- Unusual adjustments.
- Unauthorized or unsupported expenditures.
- Unresolved prior-period findings.
- Consistency with the fund register.

The reviewer must document whether the submission is accepted, returned for correction, or escalated.

Custodian certification does not replace independent financial controls.

## 10. Exceptions and Escalation

Examples of exceptions include:

- Unreconciled balances.
- Missing receipts.
- Unidentified deposits.
- Unapproved expenditures.
- Suspected duplicate payments.
- Unclear donor restrictions.
- Late financial reports.
- Unauthorized access.
- Suspected misuse.
- Incomplete supporting documentation.

Each exception should have:

- Exception ID.
- Description.
- Risk level.
- Fund reference.
- Reporting period.
- Responsible owner.
- Required action.
- Due date.
- Current status.
- Closure evidence.

Suspected fraud, unauthorized use, or security incidents must be referred through the appropriate incident-response process.

## 11. Late or Missing Certifications

When a certification is not submitted by the approved deadline:

1. Record the missed deadline.
2. Notify the custodian and supervisor.
3. Identify the reason for delay.
4. Determine whether temporary oversight is needed.
5. Escalate repeated or material delays.
6. Record the final submission or unresolved status.

A missing certification must never be treated as an implicit approval.

## 12. Correction and Resubmission

When a certification contains an error:

- Preserve the original submission.
- Identify the incorrect information.
- Record the reason for correction.
- Attach corrected supporting evidence.
- Obtain renewed acknowledgment where required.
- Record reviewer approval.
- Maintain the complete revision history.

Corrections must not erase prior financial activity or audit events.

## 13. BEAST 3.0 Workflow Support

BEAST 3.0 may support:

- Monthly certification schedules.
- Custodian reminders.
- Fund-specific review checklists.
- Reconciliation references.
- Exception registers.
- Electronic acknowledgments.
- Independent approval routing.
- Late-submission alerts.
- Historical certification records.
- Financial oversight dashboards.

Automated calculations and alerts must remain traceable to their source records.

The system must not generate a completed certification on behalf of a custodian who has not reviewed and acknowledged it.

## 14. Proposed Certification Record

Synthetic example:

```json
{
  "certificationId": "FUND-CERT-2027-000001",
  "fundReference": "RESTRICTED-FUND-000001",
  "custodianReference": "PERSONNEL-REF-000201",
  "reportingPeriod": "2027-01",
  "outcome": "PENDING",
  "balanceStatus": "NOT_YET_VERIFIED",
  "reconciliationReference": null,
  "exceptionReferences": [],
  "custodianAcknowledgment": false,
  "independentReviewStatus": "NOT_STARTED"
}
```

This is a proposed data structure using synthetic identifiers, not an implemented database record.

## 15. Records and Retention

Retain:

- Monthly certification submissions.
- Supporting evidence references.
- Reconciliation records.
- Exception reports.
- Correction histories.
- Reviewer decisions.
- Escalation records.
- Final closure evidence.

Retention must follow the approved records schedule and applicable requirements.

## 16. Performance Indicators

Financial Administration may monitor:

- Certifications submitted on time.
- Certifications accepted without correction.
- Certifications with disclosed exceptions.
- Missing or late submissions.
- Unresolved reconciliation differences.
- Average exception resolution time.
- Repeated documentation gaps.
- Independent reviews completed.

Metrics must not encourage custodians to conceal exceptions or certify information they have not verified.

## 17. Related Documents

- `FINANCIAL-RESTRICTED-FUND-CUSTODIAN-APPOINTMENT-AND-ACCOUNTABILITY-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-CUSTODIAN-PERFORMANCE-AND-ACCOUNTABILITY-REVIEW.md`
- `FINANCIAL-RESTRICTED-FUND-BALANCE-REPORTING-AND-RECONCILIATION-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-EXCEPTION-AND-UNAUTHORIZED-EXPENDITURE-RESPONSE-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-REGISTER-AND-AUTHORIZATION-STANDARD.md`
- `FINANCIAL-RECORDS-RECONCILIATION-AND-EXCEPTION-RESOLUTION-PROCEDURES.md`
- `FINANCIAL-TRANSACTION-RECORD-AND-AUDIT-TRAIL-STANDARD.md`
- `RECORDS-MANAGEMENT-AND-RETENTION-POLICY.md`

## 18. Review and Adoption

This procedure must be reviewed annually and whenever restricted-fund reporting or reconciliation requirements materially change.

**Prepared by:** Financial Administration  
**Reviewing authority:** Executive Administration and designated independent reviewer  
**Approving authority:** Authorized governing body or officer under the organization's governing documents  
**Effective date:** Pending formal approval  
**Next review:** One year after adoption

This procedure is proposed internal documentation. It does not constitute an independent audit, legal certification, or guarantee of financial accuracy.
