# Contributing to BEAST Ministries Operations Headquarters

## 1. Purpose

This document establishes the development, contribution,
review, security, and integration standards for the
BEAST Ministries Operations Headquarters repository.

All contributions must support the mission of
New World Order Health and Wellbeing Ministries
DAO, LLC and the authorized BEAST 3.0 ecosystem.

Our development priorities are:

- Human dignity.
- Family preservation.
- Resident wellbeing.
- Organizational accountability.
- Responsible automation.
- Information security.
- Financial integrity.
- Maintainable software.
- Authorized interoperability.
- Continuous improvement.

## 2. Scope

These standards apply to:

- Source code.
- Documentation.
- Database schemas.
- Database migrations.
- Automated tests.
- Configuration files.
- GitHub Actions workflows.
- Departmental modules.
- Integration contracts.
- Security controls.
- Deployment configurations.
- Operational policies.
- Background workers.

## 3. Core Development Principles

### 3.1 People First

Technology must serve authorized organizational
and community needs.

### 3.2 Security by Design

Security must be considered throughout development,
not added only after implementation.

### 3.3 Privacy by Design

Collect, process, transmit, and retain only information
necessary for authorized operations.

### 3.4 Human Accountability

Automation must operate within documented authority.
Sensitive decisions must retain appropriate human review.

### 3.5 Modular Development

Each module must have clearly defined responsibilities
and avoid unnecessary duplication.

### 3.6 Financial Responsibility

Financial features must support authorization,
traceability, reconciliation, and separation of duties.

### 3.7 Authorized Integration

External repositories and services must be connected
through explicitly approved interfaces.

### 3.8 Honest Capability Representation

Planned, implemented, tested, and deployed capabilities
must be distinguished accurately.

## 4. Development Environment

The intended development stack includes:

| Component | Planned Technology |
|---|---|
| Runtime | Node.js |
| Language | TypeScript |
| Modules | ES Modules |
| API | Fastify |
| Validation | Zod |
| Database | PostgreSQL |
| ORM | Prisma |
| Queues | BullMQ |
| Cache | Redis |
| Testing | Vitest |
| Containers | Docker |
| Automation | GitHub Actions |

Exact versions will be defined in package.json,
the lockfile, and runtime configuration.

Contributors must use the repository's approved
runtime and dependency versions once established.

## 5. Branching Standards

The `main` branch represents the primary development
branch and must remain in a reviewable state.

Recommended branch naming:

```text
feature/department-registry
feature/executive-directives
fix/database-transaction
docs/security-policy
test/intake-validation
refactor/authorization-service
chore/update-dependencies
```

### Branch rules

- Create focused branches for substantial changes.
- Avoid unrelated changes within the same branch.
- Do not commit secrets.
- Resolve conflicts carefully.
- Preserve unrelated existing functionality.
- Review changes before merging.
- Use protected branch controls where available.

Repository administrators may define documented
exceptions for emergency maintenance.

## 6. Commit Message Standards

Use the following format:

```text
type(scope): short description
```

Supported commit types:

| Type | Purpose |
|---|---|
| feat | New functionality |
| fix | Correct an existing defect |
| docs | Documentation changes |
| test | Automated tests |
| refactor | Internal improvement |
| security | Security-related improvement |
| chore | Maintenance |
| build | Build configuration |
| ci | Automation configuration |
| perf | Performance improvement |
| revert | Revert an earlier change |

Examples:

```text
feat(governance): add resolution registry
feat(family): establish referral contracts
fix(auth): enforce department access
docs(roadmap): define development phases
test(finance): verify approval restrictions
security(api): reject unauthorized requests
```

Commit messages should describe the actual change.

Do not claim that a component is complete,
secure, integrated, or production-ready unless
the relevant work has been verified.

## 7. Code Standards

### 7.1 TypeScript

All applicable application code must use TypeScript.

Prefer:

- Explicit service boundary types.
- Predictable return values.
- Narrow interfaces.
- Validated external inputs.
- Clear error handling.
- Small maintainable functions.
- Testable domain logic.
- Explicit asynchronous behavior.

Avoid:

- Unnecessary `any`.
- Hardcoded credentials.
- Silent failures.
- Unhandled promises.
- Hidden side effects.
- Circular dependencies.
- Unrestricted administrative shortcuts.
- Unvalidated external payloads.

### 7.2 Module Responsibilities

Separate responsibilities where practical:

```text
src/
├── app/
├── config/
├── departments/
├── domain/
├── integrations/
├── infrastructure/
├── middleware/
├── routes/
├── services/
├── workers/
└── index.ts
```

This structure is a proposed convention and may
be refined during architecture implementation.

### 7.3 Naming Standards

- Use descriptive names.
- Use lowercase kebab-case for applicable files.
- Use PascalCase for classes and types.
- Use camelCase for functions and variables.
- Use UPPER_SNAKE_CASE for constants where appropriate.
- Use `.test.ts` for applicable test files.

Examples:

```text
department-registry.ts
executive-directive-service.ts
organization-access.test.ts
integration-event-schema.ts
```

## 8. Configuration Standards

Configuration must be supplied through validated
environment variables or approved secret management.

Never commit:

- Database passwords.
- API tokens.
- Private keys.
- Authentication secrets.
- Personal access tokens.
- Resident records.
- Production credentials.
- Real confidential case information.

Environment templates may contain variable names
and non-sensitive example values only.

Example:

```env
NODE_ENV=development
PORT=3000
LOG_LEVEL=info
DATABASE_URL=
REDIS_URL=
```

The final configuration requirements will be
defined by the application's environment schema.

## 9. Database Development Standards

Database changes must be intentional,
reviewable, and compatible with applicable
data integrity requirements.

### Required practices

- Define appropriate primary keys.
- Define uniqueness constraints.
- Use transactions for atomic operations.
- Validate foreign-key relationships.
- Document destructive migrations.
- Protect sensitive information.
- Test concurrent operations where applicable.
- Establish idempotency for critical event processing.
- Avoid unnecessary cross-service database access.
- Maintain appropriate migration history.

### Prohibited practices

- Editing production data without authorization.
- Removing audit records without an approved basis.
- Storing unnecessary confidential information.
- Bypassing authorization through database access.
- Using production data for development testing.
- Introducing destructive migrations without review.

Use synthetic or appropriately anonymized test data.

## 10. API Development Standards

API endpoints must have defined responsibilities,
validation requirements, and access controls.

Each applicable endpoint should document:

- HTTP method.
- Route path.
- Request schema.
- Response schema.
- Authentication requirement.
- Authorization requirement.
- Expected failure responses.
- Audit requirements.
- Idempotency requirements.
- External dependencies.

Example route convention:

```text
/api/v1/health
/api/v1/departments
/api/v1/executive/directives
/api/v1/governance/resolutions
/api/v1/family/referrals
/api/v1/humanitarian/resources
/api/v1/personnel/assignments
/api/v1/finance/requests
/api/v1/compliance/incidents
/api/v1/integrations/services
```

These are proposed route conventions,
not confirmed implemented endpoints.

## 11. Authorization Standards

Authentication identifies the requesting identity.

Authorization determines what that identity
is permitted to access or perform.

All sensitive operations must enforce authorization
on the server.

Authorization decisions should consider:

- Authenticated identity.
- Organizational membership.
- Department membership.
- Assigned role.
- Explicit permissions.
- Resource ownership.
- Delegated authority.
- Approval requirements.
- Applicable policy.
- Service identity.

Never rely exclusively on client-side checks.

Do not assume that membership in one BEAST
repository automatically authorizes access
to another repository's information.

## 12. Automation Standards

Automation should improve efficiency while
remaining within documented authority.

### Suitable automation candidates

- Administrative reminders.
- Request classification.
- Document preparation.
- Deadline monitoring.
- Status notifications.
- Duplicate detection.
- Performance summaries.
- Integration health checks.
- Recommendation generation.
- Authorized workflow routing.

### Sensitive activities requiring designated review

- Significant financial commitments.
- Changes to governing authority.
- Sensitive personnel decisions.
- Exceptional information disclosures.
- Material governance decisions.
- High-impact resident decisions.
- Exceptional access requests.
- Production deployment authorization.

Automated recommendations must not be represented
as independently authorized decisions.

Automation permissions must be limited to the
specific tasks for which approval has been granted.

## 13. Cross-Repository Integration

The headquarters is intended to coordinate with
authorized BEAST 3.0 services.

Potential integration candidates include:

- BEAST-Unified-Resident-Services-Engine.
- fssa-auto-apply.
- BEAST-Family-Stability-and-Prevention-Engine.
- BEAST-Performance-and-Accountability-Engine.
- BEAST-Integration-Gateway-Validation-Engine.
- BEAST-GitHub-Integration-Engine.
- BEAST-3-Unified-Government-Operations-Core.
- BEAST-3-People-Centered-Digital-Government.
- beast3-executive-administration.
- beast3-autonomous-vice-president.
- beast3-membership.
- beast3-financial-independence.
- beast3-dapp.
- munisible-task-force.

### Integration requirements

Every integration should establish:

1. Identified service owner.
2. Documented business purpose.
3. Explicit authorization.
4. Versioned interface contract.
5. Authentication requirements.
6. Permitted data scope.
7. Error handling.
8. Timeout behavior.
9. Retry behavior.
10. Idempotency requirements.
11. Monitoring requirements.
12. Audit requirements.
13. Testing requirements.
14. Revocation procedures.

### Integration restrictions

- No unrestricted repository access.
- No hardcoded cross-service credentials.
- No unnecessary shared databases.
- No unauthorized data exports.
- No silent external configuration changes.
- No direct access to unrelated resident records.
- No automatic trust based solely on repository ownership.

Candidate integrations are not considered active
until authorization and technical validation
have been completed.

## 14. Resident and Family Information Protection

Resident and family information must receive
appropriate protection throughout its lifecycle.

### Required practices

- Collect minimum necessary information.
- Validate the purpose of collection.
- Restrict access by authorization.
- Protect sensitive information in transit.
- Use appropriate storage protections.
- Avoid unnecessary data replication.
- Limit operational log content.
- Establish applicable retention requirements.
- Support correction and review procedures.
- Document authorized information sharing.

### Never include in public examples

- Real Social Security numbers.
- Real benefit account identifiers.
- Private medical records.
- Confidential family case information.
- Authentication credentials.
- Private financial account information.
- Unnecessary identifying information.

Use synthetic records for documentation and tests.

## 15. Pastoral and Human Development Boundaries

Pastoral participation must remain voluntary.

Human development programs must respect:

- Individual dignity.
- Freedom of participation.
- Appropriate confidentiality.
- Informed participation.
- Freedom to decline.
- Freedom to withdraw.
- Appropriate professional boundaries.

Educational and pastoral services must not be
misrepresented as licensed medical,
psychological, or legal services.

Participation in religious or pastoral activities
must not be an unauthorized condition for
receiving unrelated assistance.

## 16. Financial Development Standards

Financial features must prioritize integrity,
traceability, and responsible authorization.

Applicable financial operations should support:

- Durable transaction identifiers.
- Explicit authorization.
- Separation of duties.
- Approval history.
- Budget traceability.
- Reconciliation.
- Exception reporting.
- Duplicate transaction prevention.
- Appropriate record retention.
- Auditability.

Digital asset and token-related integrations
must receive separate legal, financial,
security, and operational review before use.

No automated financial feature should exceed
its documented authority.

## 17. Logging and Audit Standards

Operational logging must support troubleshooting
without unnecessarily exposing confidential data.

### Appropriate log information

- Event identifiers.
- Request identifiers.
- Service identifiers.
- Timestamp.
- Processing status.
- Sanitized error category.
- Applicable authorization result.
- Correlation identifiers.

### Avoid logging

- Passwords.
- Tokens.
- Private keys.
- Full confidential case records.
- Raw authentication headers.
- Unnecessary personal identifiers.
- Sensitive request bodies.

Audit records and operational logs serve
different purposes and should be designed
accordingly.

## 18. Testing Standards

All applicable contributions must include
appropriate automated testing.

### Testing categories

- Unit tests.
- Integration tests.
- Authorization tests.
- Input validation tests.
- Database transaction tests.
- Failure-path tests.
- Idempotency tests.
- Contract compatibility tests.
- Security regression tests.

### Critical behaviors to verify

- Unauthorized access is rejected.
- Invalid input is rejected.
- Critical writes remain atomic.
- Duplicate events do not create duplicate records.
- Sensitive information is not unnecessarily exposed.
- External failures are handled safely.
- Delegated authority is enforced.
- Human approval requirements are respected.

Tests must use synthetic or approved
non-production data.

## 19. Validation Requirements

Once the corresponding project scripts exist,
contributors should execute:

```bash
npm ci
npm run typecheck
npm run lint
npm run test
npm run build
```

Database validation where applicable:

```bash
npx prisma validate
npx prisma generate
```

Additional migration and integration tests
must use an appropriately configured
development or test environment.

If a required command does not yet exist,
document the limitation rather than claiming
successful validation.

## 20. Pull Request Standards

Each pull request should remain focused
and describe the actual change.

### Recommended pull request template

```markdown
## Purpose

Describe the purpose of this change.

## Changes

- Change one.
- Change two.

## Department or Module

Identify affected modules.

## Security Impact

Describe authorization, privacy, or security impact.

## Database Impact

Describe migrations or schema changes.

## Integration Impact

Identify affected external services.

## Tests

Describe tests added or executed.

## Validation

List completed validation commands.

## Known Limitations

Identify unfinished or unverified functionality.

## Review Requirements

Identify required technical or organizational review.
```

### Review expectations

Reviewers should evaluate:

- Correctness.
- Maintainability.
- Security.
- Privacy.
- Authorization.
- Organizational boundaries.
- Financial implications.
- Integration compatibility.
- Test coverage.
- Documentation accuracy.
- Operational impact.

## 21. Dependency Management

Dependencies must be selected responsibly.

Before adding a dependency, consider:

- Maintenance status.
- Security history.
- License compatibility.
- Functional necessity.
- Runtime compatibility.
- Transitive dependency impact.
- Long-term maintainability.

Use the committed lockfile when established.

Do not introduce unnecessary dependencies
for functionality already adequately supported
by existing approved components.

Dependency updates must be validated
before deployment.

## 22. GitHub Actions Standards

Automation workflows must follow
least-privilege principles.

### Required practices

- Restrict workflow permissions.
- Protect secrets.
- Avoid exposing credentials.
- Validate external actions.
- Prefer reviewed and appropriately pinned actions.
- Avoid executing untrusted pull request code
  with privileged credentials.
- Separate build and deployment responsibilities.
- Require appropriate deployment authorization.

Production deployment workflows must not
be enabled until their security requirements
have been reviewed.

## 23. Documentation Standards

Documentation must remain understandable,
accurate, and maintainable.

Applicable modules should document:

- Purpose.
- Responsibilities.
- Inputs.
- Outputs.
- Authorization.
- Dependencies.
- Failure behavior.
- Configuration.
- Audit requirements.
- Testing requirements.
- Known limitations.

Avoid representing proposed architecture
as completed implementation.

## 24. Incident Reporting

Potential security vulnerabilities,
privacy incidents, or unauthorized access
must be reported through an appropriate
private organizational channel.

Do not publish exploitable vulnerability
details in public issues.

Where available, follow the repository's
`SECURITY.md` reporting instructions.

Until that policy is established,
use an authorized private reporting channel.

## 25. Prohibited Contributions

Contributions must not introduce:

- Hardcoded credentials.
- Unauthorized surveillance.
- Unauthorized data collection.
- Hidden privileged access.
- Unreviewed financial automation.
- Unauthorized government impersonation.
- Fabricated official affiliations.
- Bypassed authorization controls.
- Misleading compliance claims.
- Unauthorized repository access.
- Destructive behavior without approval.
- Exposure of confidential information.
- Discriminatory or coercive service requirements.

## 26. Definition of Done

A contribution is ready for acceptance when:

- [ ] Its purpose is documented.
- [ ] Its implementation is understandable.
- [ ] Relevant inputs are validated.
- [ ] Authorization requirements are enforced.
- [ ] Security implications are reviewed.
- [ ] Privacy implications are reviewed.
- [ ] Database changes are documented.
- [ ] Integration boundaries are respected.
- [ ] Applicable tests are included.
- [ ] Applicable validation succeeds.
- [ ] Known limitations are disclosed.
- [ ] Documentation is updated.
- [ ] Required approvals are obtained.
- [ ] No known critical issue remains unresolved.

Not every item applies to every contribution.
Non-applicable requirements should be identified
during review.

## 27. Development Lifecycle

The recommended development lifecycle is:

```text
Identify organizational requirement
                |
                v
Document responsibility and authority
                |
                v
Design module and interface
                |
                v
Review security and privacy implications
                |
                v
Implement focused functionality
                |
                v
Validate and test
                |
                v
Review organizational and technical impact
                |
                v
Approve and merge
                |
                v
Monitor and improve
```

Production deployment is a separate
authorization decision.

## 28. Organizational Responsibility

Contributors are responsible for maintaining
the integrity of their changes.

Repository maintainers are responsible for
establishing and enforcing appropriate
review and branch controls.

Designated organizational authorities are
responsible for approving matters within
their documented authority.

Technical access alone does not establish
unrestricted organizational authority.

## 29. Final Contribution Standard

Every contribution to BEAST Ministries
Operations Headquarters must strengthen
the platform without compromising human
dignity, organizational accountability,
information protection, financial integrity,
or authorized operational boundaries.

The objective is not simply to create more
software. The objective is to establish
dependable technology that serves people
and strengthens responsible organizational
operations.

**People first. Accountability always.
Technology in service of human wellbeing.**
