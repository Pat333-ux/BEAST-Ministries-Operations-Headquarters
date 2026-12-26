
# Financial Restricted Fund Transfer Request and Approval Form

**Organization:** New World Order Health and Wellbeing Ministries DAO, LLC  
**Department:** Financial Administration  
**Document Type:** Financial Authorization Form  
**Status:** Proposed — Pending Formal Approval  
**Version:** 1.0

## 1. Purpose

This form provides a standardized record for requesting, reviewing, approving, executing, and reconciling transfers or reallocations involving restricted financial resources.

Completion of this form does not independently authorize a transfer.

## 2. Request Identification

| Field | Entry |
|---|---|
| Transfer request ID | |
| Request date | |
| Requesting department | |
| Requesting person or role | |
| Program or project | |
| Priority | Routine / Urgent |
| Proposed execution date | |
| Related transaction reference | |
| Previous request reference | |

## 3. Source Fund Information

| Field | Entry |
|---|---|
| Source fund ID | |
| Source fund name | |
| Restriction classification | |
| Authorized purpose | |
| Current fund status | |
| Verified available balance | |
| Outstanding commitments | |
| Currency | |
| Funding agreement reference | |
| Fund custodian | |

Attach or reference the applicable funding restriction and supporting records.

## 4. Destination Fund Information

| Field | Entry |
|---|---|
| Destination fund ID | |
| Destination fund name | |
| Receiving department | |
| Authorized destination purpose | |
| Destination restriction | |
| Destination fund status | |
| Receiving custodian | |
| Currency | |

## 5. Proposed Transfer

**Requested transfer amount:**

```text id="m7p4va"
________________________________
```

**Transfer category:**

- [ ] Administrative transfer
- [ ] Program reallocation
- [ ] Restriction modification
- [ ] Accounting correction
- [ ] Return of funds
- [ ] Other — subject to review

**Reason for transfer:**

```text id="p3k8nf"
__________________________________________________

__________________________________________________

__________________________________________________
```

**Intended use after transfer:**

```text id="v9x2qm"
__________________________________________________

__________________________________________________
```

## 6. Restriction Verification

- [ ] Original restriction has been reviewed.
- [ ] Proposed transfer is consistent with permitted use.
- [ ] Source funding agreement has been verified.
- [ ] Destination eligibility has been evaluated.
- [ ] Outstanding commitments have been considered.
- [ ] Required external permission has been identified.
- [ ] Required permission has been obtained.
- [ ] Applicable reporting obligations have been reviewed.
- [ ] No unresolved fund hold prevents the transfer.

**Restriction review reference:**

```text id="b6d1rc"
________________________________
```

## 7. External Authorization

| Requirement | Status |
|---|---|
| External permission required | Yes / No / Pending determination |
| Donor or grantor identified | |
| Authorized contact verified | |
| Written permission received | |
| Permission date | |
| Agreement amendment reference | |
| Additional conditions | |

If required external authorization is missing, the request must not proceed to execution.

## 8. Financial Review

- [ ] Available source balance has been verified.
- [ ] Transfer amount is accurate.
- [ ] Source commitments remain covered.
- [ ] Destination account is valid.
- [ ] Currency and accounting treatment have been reviewed.
- [ ] Duplicate transfer check is complete.
- [ ] Budget impact has been evaluated.
- [ ] Restricted and unrestricted funds are correctly distinguished.
- [ ] Reconciliation responsibility has been assigned.

**Projected source balance after transfer:**

```text id="z2q5ht"
________________________________
```

**Projected destination balance after transfer:**

```text id="w4n7js"
________________________________
```

## 9. Conflict and Risk Review

- [ ] Related-party involvement has been evaluated.
- [ ] Conflicts of interest have been disclosed.
- [ ] Separation of duties has been verified.
- [ ] Approval thresholds have been checked.
- [ ] Potential beneficiary impact has been evaluated.
- [ ] Suspected unauthorized expenditure has been ruled out or escalated.
- [ ] Legal or contractual uncertainty has been referred for review.

Checking a risk indicator does not establish misconduct.

## 10. Required Supporting Records

- [ ] Original funding agreement.
- [ ] Restricted fund register reference.
- [ ] Current balance report.
- [ ] Transfer justification.
- [ ] Applicable program budget.
- [ ] Donor or grantor permission, where required.
- [ ] Agreement amendment, where applicable.
- [ ] Conflict-of-interest disclosure, where applicable.
- [ ] Previous related approvals.
- [ ] Proposed accounting entries.

## 11. Review Decision

Select the appropriate outcome.

- [ ] `APPROVED`
- [ ] `RETURNED_FOR_CORRECTION`
- [ ] `ON_HOLD`
- [ ] `ESCALATED`
- [ ] `REJECTED`
- [ ] `CANCELLED`

**Decision explanation:**

```text id="c8j3lm"
__________________________________________________

__________________________________________________

__________________________________________________
```

## 12. Approval Record

| Approval role | Name or reference | Decision | Date |
|---|---|---|---|
| Requester | | | |
| Source fund custodian | | | |
| Destination custodian | | | |
| Financial reviewer | | | |
| Authorized approver | | | |
| Independent reviewer, if required | | | |

Approvals must follow the organization's authorized identity and recordkeeping procedures.

## 13. Execution Authorization

Complete only after required approvals and permissions are verified.

- [ ] Transfer request approved.
- [ ] External permissions verified.
- [ ] Approval authority confirmed.
- [ ] Source balance rechecked.
- [ ] No new restriction or hold exists.
- [ ] Duplicate execution check completed.
- [ ] Execution responsibility assigned.

| Execution field | Entry |
|---|---|
| Executing role | |
| Execution date | |
| Executed amount | |
| Accounting reference | |
| Source transaction reference | |
| Destination transaction reference | |
| Execution status | |

Execution must be performed through an authorized financial or accounting process.

## 14. Post-Transfer Reconciliation

- [ ] Source fund reduction verified.
- [ ] Destination fund increase verified.
- [ ] Accounting entries match approved amount.
- [ ] Transfer recorded only once.
- [ ] Remaining source commitments remain funded.
- [ ] Restricted fund register updated.
- [ ] Applicable external reporting updated.
- [ ] Exceptions documented.
- [ ] Independent reconciliation completed where required.

| Reconciliation field | Entry |
|---|---|
| Reconciliation date | |
| Reviewer | |
| Source ending balance | |
| Destination ending balance | |
| Variance | |
| Resolution reference | |
| Reconciliation status | |

## 15. BEAST 3.0 Proposed Request Record

Synthetic example:

```json id="h7q2na"
{
  "requestId": "TRF-2027-000002",
  "sourceFundId": "NWO-RF-2027-000001",
  "destinationFundId": "NWO-RF-2027-000002",
  "amountMinor": 15000,
  "currency": "USD",
  "transferType": "ADMINISTRATIVE_TRANSFER",
  "restrictionVerified": true,
  "availableBalanceVerified": true,
  "externalPermissionRequired": false,
  "conflictReviewComplete": true,
  "internalApprovalComplete": false,
  "status": "PENDING_APPROVAL",
  "executionAuthorized": false
}
```

This example represents a proposed record using synthetic data. It does not represent an actual transfer or approval.

## 16. Workflow Status Definitions

| Status | Definition |
|---|---|
| `DRAFT` | Request being prepared |
| `SUBMITTED` | Request formally submitted |
| `UNDER_REVIEW` | Eligibility and authority being evaluated |
| `RETURNED_FOR_CORRECTION` | Additional information required |
| `ON_HOLD` | Processing temporarily suspended |
| `ESCALATED` | Higher-level review required |
| `APPROVED` | Required approvals recorded |
| `REJECTED` | Request not authorized |
| `CANCELLED` | Request withdrawn or discontinued |
| `EXECUTED` | Transfer recorded through authorized process |
| `RECONCILED` | Post-transfer verification completed |
| `CLOSED` | Final administrative closure completed |

Approval does not automatically execute a transfer.

## 17. Privacy and Recordkeeping

This form must not contain:

- Full banking credentials.
- Passwords or authentication secrets.
- Unnecessary beneficiary information.
- Government-issued identification numbers.
- Unrelated confidential donor information.

Completed forms and supporting records must be stored in authorized systems with role-based access.

## 18. Related Documents

- `FINANCIAL-RESTRICTED-FUND-TRANSFER-AND-REALLOCATION-POLICY.md`
- `FINANCIAL-RESTRICTED-FUND-REGISTER-AND-AUTHORIZATION-STANDARD.md`
- `FINANCIAL-RESTRICTED-FUND-EXPENDITURE-ELIGIBILITY-CHECKLIST.md`
- `FINANCIAL-RESTRICTED-FUND-BALANCE-REPORTING-AND-RECONCILIATION-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-EXCEPTION-AND-UNAUTHORIZED-EXPENDITURE-RESPONSE-PROCEDURE.md`
- `FINANCIAL-TRANSACTION-RECORD-AND-AUDIT-TRAIL-STANDARD.md`

## 19. Form Adoption

This form must be reviewed and formally authorized before operational use.

**Prepared by:** Financial Administration  
**Reviewing authority:** Executive Administration  
**Approving authority:** Authorized governing body or officer  
**Effective date:** Pending approval  
**Next review:** One year after adoption

This form is a proposed administrative control and does not independently authorize the movement of funds.
