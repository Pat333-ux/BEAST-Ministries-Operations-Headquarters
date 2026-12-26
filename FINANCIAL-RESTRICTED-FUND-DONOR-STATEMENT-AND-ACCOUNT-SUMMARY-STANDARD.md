
# Financial Restricted Fund Donor Statement and Account Summary Standard

**Organization:** New World Order Health and Wellbeing Ministries DAO, LLC  
**Department:** Financial Administration  
**Document Type:** Financial Reporting Standard  
**Status:** Proposed — Pending Formal Approval  
**Version:** 1.0

## 1. Purpose

This standard establishes requirements for preparing donor-facing financial statements and account summaries concerning contributions and restricted funds.

Its purpose is to promote understandable, accurate, consistent, and appropriately limited financial reporting.

## 2. Scope

This standard applies to:

- Individual donor contribution summaries.
- Restricted-gift statements.
- Recurring contribution summaries.
- Grantor financial summaries.
- Designated-fund reports.
- Campaign contribution summaries.
- Other authorized donor-facing financial statements.

This standard does not replace formal financial statements, grant reports, tax documents, or independent audits.

## 3. Reporting Principles

Every donor-facing statement must:

1. Use verified source records.
2. Identify the reporting period.
3. Distinguish contributions from expenditures.
4. Identify restrictions accurately.
5. Distinguish reconciled amounts from pending amounts.
6. Protect confidential information.
7. Avoid unsupported claims about tax deductibility.
8. Explain material limitations.
9. Receive required review before release.

## 4. Statement Types

### 4.1 Contribution Summary

Shows verified contributions associated with a donor during a defined period.

### 4.2 Restricted-Fund Summary

Shows authorized information about a particular restricted fund.

### 4.3 Grantor Account Summary

Provides financial information required by an approved grant agreement.

### 4.4 Recurring Contribution Summary

Shows recurring contribution activity, including successful, failed, and canceled payments where appropriate.

### 4.5 Campaign Summary

Reports authorized campaign activity without disclosing private information about other contributors.

## 5. Required Statement Information

Depending on the statement type, include:

- Organization's legal name.
- Statement identifier.
- Statement issue date.
- Reporting period.
- Donor or grantor reference.
- Fund identifier.
- Funding purpose or restriction.
- Opening balance, if applicable.
- Contributions received.
- Adjustments.
- Authorized expenditures, when reportable.
- Ending balance, when applicable.
- Reconciliation status.
- Contact information for questions.
- Appropriate explanatory notes.

Do not include unnecessary sensitive personal information.

## 6. Financial Presentation

Statements must clearly distinguish:

| Financial item | Meaning |
|---|---|
| Contribution received | Verified contribution recorded by the organization |
| Pending contribution | Payment initiated but not confirmed |
| Reversed contribution | Previously recorded contribution reversed |
| Authorized expenditure | Expense approved under applicable controls |
| Pending commitment | Approved or proposed obligation not yet settled |
| Reconciled balance | Balance verified against relevant financial records |
| Unreconciled amount | Amount requiring further verification |

Pending contributions must not be presented as cleared funds.

## 7. Restricted-Fund Presentation

A restricted-fund statement should identify:

- Fund purpose.
- Applicable restriction reference.
- Reporting period.
- Opening balance.
- Contributions received.
- Eligible expenditures.
- Adjustments.
- Outstanding commitments, if appropriate.
- Closing balance.
- Any unresolved exceptions.

The statement must not imply that a donor can independently control organizational operations unless a valid agreement or applicable law establishes that right.

## 8. Accuracy and Reconciliation

Before issuing a statement, the preparer must:

1. Confirm the statement recipient.
2. Verify the reporting period.
3. Match contributions to source records.
4. Review reversals and refunds.
5. Reconcile applicable financial accounts.
6. Confirm restricted-fund classifications.
7. Review adjustments.
8. Identify unresolved discrepancies.
9. Record the source references.
10. Submit the statement for approval.

Unverified balances must be labeled appropriately or withheld until resolved.

## 9. Tax and Charitable Status Language

Statements must not promise that a contribution is tax-deductible unless the organization's legal and tax status supports that representation and the statement satisfies applicable requirements.

Until the organization's tax classification and eligibility have been verified, use neutral acknowledgment language.

Do not describe a contribution as deductible merely because the organization performs charitable, humanitarian, religious, or community activities.

## 10. Statement Review and Approval

Required review may include:

- Financial preparer.
- Financial reviewer.
- Restricted-fund custodian.
- Privacy reviewer.
- Executive authority for material or exceptional statements.

The statement must not be released by an individual lacking the required authority.

## 11. Delivery and Security

Statements must be delivered through approved channels.

Personnel must:

- Verify recipient identity.
- Use secure delivery methods for sensitive records.
- Avoid public links to private statements.
- Restrict access to statement-generation systems.
- Record delivery where appropriate.
- Follow approved retention requirements.

Statements must not be committed to a public GitHub repository.

## 12. Corrections

If an issued statement contains an error:

1. Preserve the original statement.
2. Verify the correct information.
3. Record the discrepancy.
4. Prepare a corrected statement.
5. Clearly identify the replacement version.
6. Obtain required approval.
7. Deliver through an authorized channel.
8. Preserve delivery evidence.
9. Update the statement register.

Do not silently alter a previously issued statement.

## 13. Statement Frequency

Statement frequency must be based on:

- Donor agreements.
- Grant requirements.
- Applicable law.
- Organizational commitments.
- Reasonable administrative capacity.

Possible schedules include monthly, quarterly, annually, or upon an authorized request.

No statement frequency should be represented as a legal entitlement unless established by the applicable authority.

## 14. Donor Disputes

When a donor disputes a statement:

- Record the dispute.
- Verify the disputed transactions.
- Review supporting documentation.
- Refer accounting issues to Financial Administration.
- Follow the applicable complaint procedure where necessary.
- Provide an authorized response.
- Preserve the final determination.

## 15. BEAST 3.0 Workflow Support

BEAST 3.0 may support:

- Statement generation from verified records.
- Reporting-period selection.
- Fund-level summaries.
- Contribution matching.
- Reconciliation checks.
- Statement versioning.
- Approval routing.
- Secure delivery status.
- Correction tracking.
- Audit history.

The system must not generate tax-deductibility representations from assumptions about organizational status.

Automated statements require authorized review before external release.

## 16. Proposed Data Structure

Synthetic example:

```json
{
  "statementId": "DON-STMT-2027-000001",
  "recipientReference": "DONOR-REF-000001",
  "fundId": "NWO-RF-2027-000003",
  "periodStart": "2027-01-01",
  "periodEnd": "2027-03-31",
  "currency": "USD",
  "reconciliationStatus": "PENDING_REVIEW",
  "approvalStatus": "NOT_APPROVED",
  "deliveryStatus": "NOT_SENT",
  "version": 1
}
```

This is a proposed data structure using synthetic values, not an implemented database record.

## 17. Records and Retention

Retain:

- Statement source records.
- Generated statements.
- Review and approval history.
- Correction history.
- Delivery records.
- Related donor inquiries.
- Reconciliation evidence.

Follow the approved records-retention schedule, applicable agreements, and legal requirements.

## 18. Performance Indicators

Financial Administration may monitor:

- Statements issued.
- Statements issued on schedule.
- Statements requiring correction.
- Unreconciled statement balances.
- Average preparation time.
- Delivery failures.
- Donor statement inquiries.
- Repeated statement discrepancies.

## 19. Related Documents

- `FINANCIAL-DONOR-ACKNOWLEDGMENT-TEMPLATES-AND-COMMUNICATION-STANDARD.md`
- `FINANCIAL-DONOR-RECORD-RECONCILIATION-AND-VERIFICATION-STANDARD.md`
- `FINANCIAL-RESTRICTED-FUND-DONOR-AND-GRANTOR-REPORTING-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-DONOR-INQUIRY-AND-RESPONSE-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-BALANCE-REPORTING-AND-RECONCILIATION-PROCEDURE.md`
- `FINANCIAL-DONOR-INFORMATION-ACCESS-AND-CONFIDENTIALITY-PROCEDURE.md`
- `FINANCIAL-TRANSPARENCY-AND-DISCLOSURE-POLICY.md`

## 20. Review and Adoption

This standard must be reviewed annually and whenever financial reporting practices, organizational tax status, or applicable requirements materially change.

**Prepared by:** Financial Administration  
**Reviewing authority:** Executive Administration and designated independent reviewer  
**Approving authority:** Authorized governing body or officer under the organization's governing documents  
**Effective date:** Pending formal approval  
**Next review:** One year after adoption

This standard is proposed internal documentation. It does not establish tax-exempt status, guarantee deductibility, or replace required financial statements or independent audits.
