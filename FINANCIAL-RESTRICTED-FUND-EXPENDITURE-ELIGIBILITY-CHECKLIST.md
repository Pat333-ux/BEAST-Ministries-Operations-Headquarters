
# Financial Restricted Fund Expenditure Eligibility Checklist

**Organization:** New World Order Health and Wellbeing Ministries DAO, LLC  
**Department:** Financial Administration  
**Document Type:** Operational Checklist  
**Status:** Proposed — Pending Formal Approval  
**Version:** 1.0

## 1. Purpose

This checklist provides a standardized review process for determining whether a proposed expenditure is eligible for payment from a restricted fund.

It supports consistent decision-making, donor stewardship, grant accountability, financial transparency, and prevention of unauthorized spending.

## 2. Transaction Information

Complete the following information for every applicable review.

| Information | Entry |
|---|---|
| Transaction ID | |
| Restricted fund ID | |
| Program or project | |
| Requesting department | |
| Request date | |
| Payee reference | |
| Expenditure description | |
| Requested amount | |
| Currency | |
| Proposed payment date | |
| Requesting person or role | |
| Reviewing person or role | |
| Supporting record references | |

Sensitive banking or personal information must be maintained separately in an authorized system.

## 3. Fund Identification

- [ ] Restricted fund identifier has been verified.
- [ ] Fund exists in the authorized register.
- [ ] Fund status is `ACTIVE`.
- [ ] Original funding source is documented.
- [ ] Applicable restriction is available for review.
- [ ] Authorized program or purpose has been identified.
- [ ] Funding period is valid.
- [ ] No unresolved hold or suspension prohibits spending.

## 4. Purpose Eligibility

- [ ] Expenditure directly supports an authorized purpose.
- [ ] Expenditure is consistent with donor or grantor restrictions.
- [ ] Expenditure complies with applicable funding agreements.
- [ ] Expenditure is within the approved program scope.
- [ ] Expenditure does not primarily serve an unauthorized purpose.
- [ ] Any required interpretation has been reviewed.
- [ ] Required external permission has been obtained where applicable.

A program benefit alone does not establish expenditure eligibility.

## 5. Financial Availability

- [ ] Available restricted balance has been verified.
- [ ] Outstanding commitments have been considered.
- [ ] Requested amount is within the eligible funding balance.
- [ ] Currency and amount have been confirmed.
- [ ] Expected contributions have not been treated as cleared funds without authorization.
- [ ] No duplicate commitment exists.
- [ ] Applicable budget limits have been reviewed.

**Proposed amount:**

```text id="c7am4s"
____________________________
```

**Verified available balance:**

```text id="5hf1bq"
____________________________
```

**Projected remaining balance:**

```text id="rw4m6e"
____________________________
```

Projected remaining balance is calculated only after confirming the transaction amount and avoiding double-counting existing commitments.

## 6. Supporting Documentation

Verify that applicable supporting records exist.

- [ ] Purchase request or expenditure request.
- [ ] Invoice, quotation, or other appropriate evidence.
- [ ] Program justification.
- [ ] Applicable funding agreement.
- [ ] Payee verification.
- [ ] Required contract or purchasing approval.
- [ ] Applicable donor or grantor permission.
- [ ] Previous approval references.
- [ ] Required financial classification.
- [ ] Relevant conflict-of-interest disclosure.

Incomplete documentation must be returned or escalated according to its risk.

## 7. Authorization Review

- [ ] Requesting person is authorized to initiate the request.
- [ ] Reviewing person has appropriate responsibility.
- [ ] Approving authority is valid.
- [ ] Applicable monetary limits have been checked.
- [ ] Required dual approval has been obtained.
- [ ] Separation of duties has been evaluated.
- [ ] Conflicts of interest have been addressed.
- [ ] Approval is documented before payment or commitment, unless a separately authorized emergency procedure applies.

An approval must not be backdated to conceal a control failure.

## 8. Payee and Payment Verification

- [ ] Payee identity or organization has been verified.
- [ ] Payment destination has been reviewed through an authorized process.
- [ ] Payment method is permitted.
- [ ] Duplicate invoice or payment checks are complete.
- [ ] Payment instructions are supported by appropriate documentation.
- [ ] Changes to payment instructions receive independent verification.
- [ ] Required payment security controls are satisfied.

Do not include full bank account numbers, credentials, or payment secrets in this checklist.

## 9. Restricted Fund Risk Indicators

Escalate or place the transaction under review if any of the following apply.

- [ ] Expenditure appears unrelated to the restriction.
- [ ] Required donor or grantor permission is missing.
- [ ] Available balance is insufficient.
- [ ] Supporting documents are inconsistent.
- [ ] Transaction exceeds delegated authority.
- [ ] Duplicate payment is suspected.
- [ ] Related-party involvement is present.
- [ ] Payment instructions changed unexpectedly.
- [ ] Fund is expired, suspended, or under investigation.
- [ ] Transaction may affect urgent beneficiary assistance.
- [ ] Suspected fraud or misuse exists.
- [ ] Accounting classification is uncertain.

Checking a risk indicator does not establish misconduct. It requires appropriate review.

## 10. Decision Outcomes

Select one outcome.

- [ ] **APPROVED:** All applicable requirements satisfied and authorized approval obtained.
- [ ] **RETURNED:** Additional information or corrections required.
- [ ] **ON_HOLD:** Payment or commitment paused pending review.
- [ ] **ESCALATED:** Higher-level financial, executive, or independent review required.
- [ ] **REJECTED:** Expenditure is not authorized or eligible.
- [ ] **CANCELLED:** Request withdrawn or no longer applicable.

**Decision reason:**

```text id="2ntd9p"
__________________________________________________

__________________________________________________

__________________________________________________
```

## 11. Corrective Actions

When a transaction cannot proceed:

- [ ] Identify missing documentation.
- [ ] Notify the requesting department.
- [ ] Preserve the original transaction record.
- [ ] Assign corrective action.
- [ ] Establish follow-up date.
- [ ] Obtain external clarification where necessary.
- [ ] Escalate unresolved restrictions.
- [ ] Update the exception register where applicable.

A rejected expenditure must not be resubmitted under a different description to bypass controls.

## 12. Payment Release Verification

Before payment release:

- [ ] Eligibility review is complete.
- [ ] Required approvals are recorded.
- [ ] Payment amount matches the approved request.
- [ ] Payee matches the verified record.
- [ ] Funding source is correctly assigned.
- [ ] No new hold exists.
- [ ] Payment execution authority is valid.
- [ ] Transaction reference has been recorded.
- [ ] Post-payment reconciliation has been assigned.

Payment execution remains governed by the applicable payment authorization and verification procedures.

## 13. BEAST 3.0 Eligibility Workflow

Proposed workflow:

```text id="y4v2nc"
Expenditure Request
        |
        v
Restricted Fund Lookup
        |
        v
Restriction Verification
        |
        v
Available Balance Check
        |
        v
Documentation Validation
        |
        v
Authority and Conflict Review
        |
        v
Risk Evaluation
        |
        +----> Exception / Escalation
        |
        v
Authorized Human Approval
        |
        v
Payment Release Workflow
        |
        v
Reconciliation and Audit Record
```

BEAST 3.0 may automate preliminary validation, calculations, reminders, and routing.

It must not independently:

- Waive donor restrictions.
- Override a suspended fund.
- Create unauthorized spending authority.
- Conceal failed validation.
- Modify historical approvals without traceability.
- Release restricted funds without required authorization.

## 14. Proposed Eligibility Record

Synthetic example:

```json id="xk8v9e"
{
  "reviewId": "ELG-2027-000001",
  "transactionId": "TXN-2027-000001",
  "fundId": "NWO-RF-2027-000001",
  "purposeVerified": true,
  "fundStatusVerified": true,
  "balanceVerified": true,
  "documentationComplete": true,
  "authorityVerified": true,
  "conflictReviewComplete": true,
  "exceptionDetected": false,
  "decision": "APPROVED",
  "approvalReference": "APP-2027-000002",
  "reviewedAt": "2027-01-15T14:00:00Z"
}
```

This is a conceptual record using synthetic information. It does not represent an actual approved expenditure.

## 15. Review and Sign-Off

| Role | Name or reference | Date |
|---|---|---|
| Requester | | |
| Financial reviewer | | |
| Program reviewer | | |
| Authorized approver | | |
| Independent reviewer, if required | | |

Electronic approvals must use the organization's authorized authentication and audit controls.

## 16. Related Documents

- `FINANCIAL-RESTRICTED-FUND-REGISTER-AND-AUTHORIZATION-STANDARD.md`
- `FINANCIAL-RESTRICTED-FUND-EXPENDITURE-REVIEW-AND-APPROVAL-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-EXCEPTION-AND-UNAUTHORIZED-EXPENDITURE-RESPONSE-PROCEDURE.md`
- `FINANCIAL-TRANSACTION-REVIEW-AND-APPROVAL-CHECKLIST.md`
- `FINANCIAL-TRANSACTION-AUTHORIZATION-AND-APPROVAL-WORKFLOW.md`
- `FINANCIAL-PAYMENT-EXECUTION-AND-VERIFICATION-PROCEDURE.md`
- `CONFLICT-OF-INTEREST-POLICY.md`

## 17. Adoption and Maintenance

This checklist must be reviewed before operational adoption and updated when authorization requirements, funding restrictions, accounting procedures, or applicable requirements change.

**Prepared by:** Financial Administration  
**Reviewing authority:** Executive Administration  
**Approving authority:** Authorized governing body or officer  
**Effective date:** Pending approval  
**Next review:** One year after adoption

This checklist is a proposed operational control. It does not independently authorize financial transactions or establish regulatory compliance.
