
# Financial Restricted Fund Custodian Succession and Continuity Procedure

**Organization:** New World Order Health and Wellbeing Ministries DAO, LLC  
**Department:** Financial Administration  
**Document Type:** Operational Continuity Procedure  
**Status:** Proposed — Pending Formal Approval  
**Version:** 1.0

## 1. Purpose

This procedure establishes how responsibility for restricted funds is transferred when a custodian leaves, changes roles, becomes unavailable, or is temporarily unable to perform assigned duties.

The goal is to preserve financial accountability, donor and grantor restrictions, operational continuity, and secure access to records without creating unauthorized authority.

## 2. Scope

This procedure applies to:

- Primary restricted-fund custodians.
- Alternate custodians.
- Financial administrators.
- Reconciliation personnel.
- Grant administrators.
- Department directors.
- Executive Administration.
- Authorized system administrators.

## 3. Succession Principles

1. Every active restricted fund should have an identified responsible custodian.
2. Critical funds should have an approved continuity arrangement.
3. A successor must be formally appointed.
4. Financial authority does not transfer automatically.
5. Existing restrictions remain in effect during a transition.
6. Access must be modified through approved access-control procedures.
7. All handovers must be documented.
8. Independent review should be used where practical.

## 4. Succession Triggers

A succession process may begin because of:

- Planned departure.
- Resignation or termination.
- Department reassignment.
- Extended leave.
- Illness or incapacity.
- Loss of required system access.
- Security suspension.
- Conflict of interest.
- Death or other permanent unavailability.
- Governing authority decision.

Urgent situations must be handled under applicable emergency and incident-response procedures.

## 5. Custodian Register

Financial Administration should maintain a current register containing:

- Fund identifier.
- Fund name.
- Primary custodian.
- Alternate custodian.
- Appointment authority.
- Appointment date.
- Assigned responsibilities.
- Current training status.
- Access status.
- Last review date.
- Succession status.

Do not place passwords, private keys, or banking credentials in the register.

## 6. Planned Succession

For a planned transition:

1. Identify the successor.
2. Verify eligibility and conflicts.
3. Confirm required training.
4. Review the fund's restrictions.
5. Review current balances and outstanding commitments.
6. Prepare a handover package.
7. Obtain formal appointment approval.
8. Transfer approved records and responsibilities.
9. Update access permissions.
10. Obtain independent handover verification.

The outgoing custodian must not independently appoint their own successor unless expressly authorized by governing documents.

## 7. Emergency Succession

When the primary custodian becomes unexpectedly unavailable:

- Notify the designated supervisor.
- Identify an already approved alternate, if one exists.
- Confirm the alternate's authority and current access.
- Restrict unnecessary access to sensitive systems.
- Preserve records and transaction history.
- Escalate any urgent financial commitments.
- Obtain formal appointment approval as soon as practicable.

An emergency designation must not create broader financial authority than the approved delegation permits.

## 8. Handover Package

The handover package should contain:

- Fund identification.
- Governing restriction documents.
- Current reconciled balance.
- Pending contributions.
- Approved expenditures.
- Outstanding commitments.
- Unresolved reconciliation exceptions.
- Upcoming reporting deadlines.
- Open donor or grantor inquiries.
- Current contracts or grant conditions.
- Relevant access and approval records.
- Outstanding corrective actions.

Personal credentials and authentication secrets must never be transferred as part of a handover.

## 9. Balance Verification

Before accepting responsibility, the successor and designated reviewer should verify:

1. The latest available reconciled balance.
2. Contributions received.
3. Expenditures recorded.
4. Outstanding payment obligations.
5. Restricted commitments.
6. Pending adjustments.
7. Unresolved discrepancies.

If a reliable closing balance cannot be established, the handover must identify the balance as unverified and initiate reconciliation.

## 10. Authority Transfer

The appointment record must specify:

- Successor identity.
- Fund or funds covered.
- Effective date.
- Approved responsibilities.
- Permission scope.
- Financial approval limits, if any.
- Reporting relationship.
- Appointment authority.
- Review date.

Custodianship does not automatically include transaction approval, payment execution, banking signatory authority, or authority to change donor restrictions.

## 11. Access Transition

Access changes must follow the applicable onboarding, offboarding, and access-review procedures.

Required actions may include:

- Granting approved successor permissions.
- Removing the former custodian's permissions.
- Reviewing shared service accounts.
- Rotating credentials where exposure is suspected.
- Verifying audit logging.
- Testing successor access.
- Recording completion evidence.

Shared passwords or personal authentication tokens must not be transferred.

## 12. Unresolved Issues

The handover must identify unresolved matters, including:

- Reconciliation differences.
- Suspected unauthorized expenditures.
- Missing receipts.
- Pending refunds.
- Donor complaints.
- Grant reporting exceptions.
- Unapproved commitments.
- Security incidents.
- Possible conflicts of interest.

Unresolved issues must remain visible in the relevant register until formally resolved.

## 13. No Available Successor

If no qualified successor is available:

1. Notify Executive Administration.
2. Restrict nonessential fund activity.
3. Preserve required records.
4. Maintain only necessary protective or legally required operations.
5. Seek an authorized temporary appointment.
6. Document any operational interruption.
7. Resume ordinary activity only when appropriate authority is established.

The absence of a custodian does not authorize unrestricted use of restricted funds.

## 14. Succession Review

Following a transition, the designated reviewer should verify:

- Appointment approval.
- Training completion.
- Access changes.
- Fund balance verification.
- Handover completeness.
- Outstanding issue assignments.
- Reporting continuity.
- Required notifications.

Any discrepancy must be recorded and assigned for resolution.

## 15. BEAST 3.0 Workflow Support

BEAST 3.0 may support:

- Custodian and alternate registries.
- Succession reminders.
- Appointment approval routing.
- Handover checklists.
- Fund balance verification records.
- Access transition tracking.
- Training status checks.
- Open-issue reassignment.
- Audit history.
- Continuity dashboards.

The system must not automatically transfer financial authority or payment permissions solely because a succession event is detected.

## 16. Proposed Succession Status Values

| Status | Meaning |
|---|---|
| `ACTIVE` | Current custodian appointment is active |
| `SUCCESSION_PLANNED` | Planned transition has started |
| `SUCCESSOR_PENDING` | Successor has not been approved |
| `HANDOVER_IN_PROGRESS` | Records and responsibilities are being transferred |
| `REVIEW_PENDING` | Independent verification is outstanding |
| `COMPLETED` | Required succession steps are complete |
| `CONTINUITY_RESTRICTED` | Operations are limited pending appointment |
| `ESCALATED` | Executive or governing review is required |

## 17. Proposed Handover Record

Synthetic example:

```json
{
  "handoverId": "FUND-HANDOVER-2027-000001",
  "fundId": "RESTRICTED-FUND-000001",
  "outgoingCustodian": "PERSONNEL-REF-000101",
  "incomingCustodian": "PERSONNEL-REF-000102",
  "appointmentStatus": "PENDING_APPROVAL",
  "balanceVerification": "PENDING",
  "accessTransition": "NOT_STARTED",
  "unresolvedIssues": 0,
  "handoverStatus": "SUCCESSOR_PENDING"
}
```

This is a proposed record format using synthetic identifiers, not an implemented database record.

## 18. Records and Retention

Retain:

- Succession notices.
- Appointment approvals.
- Handover packages.
- Balance verification evidence.
- Access-change records.
- Training verification.
- Reviewer findings.
- Outstanding issue assignments.
- Final handover acceptance.

Retention must follow the approved records schedule and applicable requirements.

## 19. Performance Indicators

Financial Administration may monitor:

- Funds with designated primary custodians.
- Funds with approved alternates.
- Planned handovers completed on schedule.
- Emergency succession events.
- Average handover completion time.
- Unverified balances during transitions.
- Outstanding handover findings.
- Delays caused by missing appointments.

## 20. Related Documents

- `FINANCIAL-RESTRICTED-FUND-CUSTODIAN-APPOINTMENT-AND-ACCOUNTABILITY-PROCEDURE.md`
- `FINANCIAL-RESTRICTED-FUND-CUSTODIAN-TRAINING-AND-COMPETENCY-STANDARD.md`
- `FINANCIAL-RESTRICTED-FUND-ACCESS-REVIEW-AND-PERMISSION-RENEWAL-PROCEDURE.md`
- `FINANCIAL-ACCESS-ONBOARDING-AND-OFFBOARDING-PROCEDURES.md`
- `FINANCIAL-RESTRICTED-FUND-REGISTER-AND-AUTHORIZATION-STANDARD.md`
- `FINANCIAL-RESTRICTED-FUND-BALANCE-REPORTING-AND-RECONCILIATION-PROCEDURE.md`
- `BUSINESS-CONTINUITY-AND-DISASTER-RECOVERY-POLICY.md`

## 21. Review and Adoption

This procedure must be reviewed annually and whenever organizational roles, fund responsibilities, or financial authority structures materially change.

**Prepared by:** Financial Administration  
**Reviewing authority:** Executive Administration and designated independent reviewer  
**Approving authority:** Authorized governing body or officer under the organization's governing documents  
**Effective date:** Pending formal approval  
**Next review:** One year after adoption

This procedure is proposed internal documentation. It does not independently transfer legal, banking, contractual, or financial authority.
