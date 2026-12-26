
# Financial Restricted Fund Expiration and Renewal Procedure

**Organization:** New World Order Health and Wellbeing Ministries DAO, LLC  
**Department:** Financial Administration  
**Document Type:** Operational Procedure  
**Status:** Proposed — Pending Formal Approval  
**Version:** 1.0

## 1. Purpose

This procedure establishes how the organization monitors restricted-fund expiration dates, evaluates renewal requests, obtains required permissions, and manages funds approaching the end of an authorized funding period.

It is designed to prevent missed grant deadlines, unauthorized spending after expiration, loss of funding opportunities, and improper treatment of unused balances.

## 2. Scope

This procedure applies to:

- Restricted donations with time limitations.
- Grants with defined performance periods.
- Program-specific funding.
- Campaign-designated contributions with expiration conditions.
- Restricted projects and initiatives.
- Funding agreements requiring renewal or extension.
- Funds approaching completion or closure.

## 3. Governing Principles

1. Every applicable funding period must be recorded.
2. Expiration dates must be supported by the controlling agreement or documented restriction.
3. Renewal must not be assumed.
4. Spending after expiration requires a valid basis and appropriate authorization.
5. Donor and grantor restrictions remain controlling.
6. Unused balances must be handled under applicable agreements and law.
7. Renewal decisions must be documented and auditable.

An internal administrative renewal does not extend an external funding agreement.

## 4. Expiration Date Registration

At fund registration, Financial Administration must record:

- Fund identifier.
- Funding source.
- Agreement reference.
- Funding start date.
- Funding end date.
- Spending deadline, if different.
- Reporting deadline.
- Renewal eligibility.
- Extension requirements.
- Authorized contact.
- Responsible department.
- Assigned fund custodian.

If no expiration date exists, the register must record that the fund has no specified expiration date rather than inventing one.

## 5. Expiration Monitoring

Financial Administration must maintain a monitoring calendar for funds with defined deadlines.

Recommended internal review intervals:

| Time before expiration | Action |
|---|---|
| 120 days | Initial status and program review |
| 90 days | Confirm renewal or extension requirements |
| 60 days | Prepare renewal documentation, if applicable |
| 30 days | Escalate unresolved renewal decisions |
| 10 days | Confirm authorized spending and reporting obligations |
| Expiration date | Verify applicable restrictions and status |
| After expiration | Complete closeout or approved continuation process |

These intervals are proposed internal planning targets. A funding agreement or legal requirement may establish different deadlines.

## 6. Pre-Expiration Review

The responsible department and Financial Administration must review:

- Current fund balance.
- Cleared contributions.
- Posted expenditures.
- Outstanding commitments.
- Program progress.
- Beneficiary obligations.
- Remaining activities.
- Grant performance requirements.
- Reporting deadlines.
- Renewal or extension eligibility.
- Potential return-of-funds obligations.

The review must distinguish available cash from uncommitted funds and outstanding obligations.

## 7. Renewal Eligibility Assessment

Before requesting renewal, the organization must determine:

- Whether renewal is permitted.
- Whether the original funding purpose remains valid.
- Whether the program remains authorized.
- Whether performance conditions have been met.
- Whether financial reports are current.
- Whether the fund has unresolved exceptions.
- Whether the donor or grantor requires a formal application.
- Whether additional organizational approval is necessary.

A renewal request must not misrepresent program performance or financial results.

## 8. Renewal Request Requirements

A renewal submission should include:

- Fund identifier.
- Original funding agreement.
- Current balance.
- Expenditure summary.
- Program progress report.
- Remaining program objectives.
- Proposed continuation period.
- Proposed budget.
- Explanation of unused funds.
- Outstanding commitments.
- Required supporting documentation.
- Authorized organizational representative.

Only an authorized representative may submit a binding renewal request.

## 9. Renewal Approval

Renewal requires all applicable external and internal approvals.

The organization must preserve:

- Renewal request.
- Submission date.
- Donor or grantor response.
- Written approval or denial.
- Amended agreement, if applicable.
- New funding period.
- Revised spending deadline.
- New reporting requirements.
- Internal authorization.

A pending renewal request does not automatically authorize spending beyond the existing funding period.

## 10. Extension Versus New Funding

Financial Administration must distinguish between:

**Extension:** A documented change to the existing funding period.

**Renewal:** Continuation of an existing funding relationship under an approved renewal process.

**New award:** A separate funding decision with its own terms and restrictions.

**Internal administrative continuation:** Continued recordkeeping or program planning without authority to spend beyond the applicable restriction.

These classifications must not be treated as interchangeable.

## 11. Expired Fund Controls

When a fund reaches its applicable expiration date:

1. Review the controlling agreement.
2. Verify the remaining balance.
3. Identify outstanding commitments.
4. Determine whether continued expenditure is permitted.
5. Place the fund on hold or change its status when required.
6. Notify responsible personnel.
7. Evaluate renewal, extension, return, or closure.
8. Preserve all supporting records.

An expired fund must not remain available for new spending merely because its balance is positive.

## 12. Unused Balance Disposition

Unused balances must be handled according to the applicable funding terms.

Possible outcomes include:

- Continued restricted holding where permitted.
- Authorized extension.
- Return to donor or grantor.
- Approved alternative use.
- Other lawful disposition supported by documented authority.

No department may independently redirect an unused balance.

## 13. Renewal Denial

When renewal is denied:

- Record the denial.
- Identify the applicable end date.
- Stop unauthorized future commitments.
- Evaluate outstanding obligations.
- Determine the permitted balance disposition.
- Prepare final financial reporting.
- Initiate closure where required.
- Notify affected departments.
- Preserve the final decision and supporting records.

## 14. Exceptions and Urgent Circumstances

Unusual circumstances must be referred to Financial Administration and the appropriate governing authority.

Examples include:

- Delayed grantor response.
- Program interruption.
- Unexpected beneficiary needs.
- Disputed expiration terms.
- Missing agreement documentation.
- Financial reconciliation discrepancies.
- Pending legal or contractual interpretation.

Urgency does not independently extend a funding period or override restrictions.

## 15. BEAST 3.0 Workflow Support

BEAST 3.0 may support:

- Expiration date registration.
- Renewal eligibility tracking.
- Automated deadline reminders.
- Balance and commitment summaries.
- Renewal request workflows.
- Document reference management.
- Approval status tracking.
- Expired-fund alerts.
- Closure and disposition routing.
- Management dashboards.

Automation must distinguish a pending renewal request from an approved extension.

The system must not automatically renew a fund, extend a legal deadline, or authorize spending after expiration.

## 16. Proposed Data Structure

Synthetic example:

```json
{
  "fundId": "NWO-RF-2027-000003",
  "fundingPeriodStart": "2027-01-01",
  "fundingPeriodEnd": "2027-12-31",
  "spendingDeadline": "2027-12-15",
  "renewalEligible": true,
  "renewalStatus": "PENDING_REVIEW",
  "extensionApproved": false,
  "fundStatus": "ACTIVE",
  "nextReviewDate": "2027-09-01"
}
```

This is a proposed data structure using synthetic values, not an implemented database record.

## 17. Recordkeeping

The fund record must preserve:

- Original funding agreement.
- Expiration terms.
- Monitoring history.
- Renewal assessment.
- Renewal submissions.
- External responses.
- Amended agreements.
- Updated authorization.
- Final balance reconciliation.
- Closure or continuation decision.

Records must follow the organization's retention policy and applicable legal requirements.

## 18. Performance Indicators

Financial Administration may monitor:

- Number of funds approaching expiration.
- Percentage of funds with verified expiration terms.
- Renewal requests submitted on time.
- Renewal approval rate.
- Funds with overdue reporting.
- Expired funds with unresolved balances.
- Average renewal processing time.
- Funds closed by required deadlines.
- Unresolved expiration exceptions.

Performance reporting must distinguish internal target dates from contractual or legal deadlines.

## 19. Related Documents

- `FINANCIAL-RESTRICTED-FUND-REGISTER-AND-AUTHORIZATION-STANDARD.md`
- `FINANCIAL-RESTRICTED-FUND-BALANCE-REPORTING-AND-RECONCILIATION-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-CLOSURE-AND-UNUSED-BALANCE-DISPOSITION-POLICY.md`
- `FINANCIAL-RESTRICTED-FUND-TRANSFER-AND-REALLOCATION-POLICY.md`
- `FINANCIAL-RESTRICTED-FUND-EXCEPTION-AND-UNAUTHORIZED-EXPENDITURE-RESPONSE-PROCEDURE.md`
- `GRANT-APPLICATION-AND-GRANT-MANAGEMENT-POLICY.md`
- `RECORDS-MANAGEMENT-AND-RETENTION-POLICY.md`

## 20. Review and Adoption

This procedure must be reviewed annually and whenever funding agreements, reporting requirements, or organizational financial controls materially change.

**Prepared by:** Financial Administration  
**Reviewing authority:** Executive Administration and designated independent reviewer  
**Approving authority:** Authorized governing body or officer under the organization's governing documents  
**Effective date:** Pending formal approval  
**Next review:** One year after adoption

This procedure is proposed internal documentation. It does not independently extend funding agreements, establish legal authority, or authorize expenditure of expired restricted funds.
