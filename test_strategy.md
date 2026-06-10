# Test Strategy — ServiceNow ITSM Workflow Testing

## 1. Objective

Validate the functional correctness, workflow integrity, role-based access controls, and API behavior of a ServiceNow ITSM implementation covering Incident Management, Change Management, Service Catalog, Approval Flows, and Release Validation.

## 2. Scope

### In Scope
- Incident Management: creation, assignment, escalation, SLA, resolution, closure
- Change Management: Normal / Standard / Emergency changes, CAB approval, post-implementation review
- Service Catalog: request submission, variable validation, fulfillment workflow, SLA
- Approval Flows: single/multi-level approval, rejection, delegation, notification
- Role-Based Access Control: permission validation across ITIL user, approver, fulfiller, admin roles
- Release Validation: post-upgrade smoke testing and regression
- REST API: ServiceNow Table API CRUD validation via Postman

### Out of Scope
- Performance / load testing
- Custom scripted business rules (requires live instance access)
- ATF automation execution

## 3. Test Types

| Type | Purpose |
|---|---|
| Functional | Validate each feature against requirements |
| Regression | Ensure existing workflows unaffected by changes |
| Negative | Confirm system handles invalid inputs gracefully |
| Boundary | Test field limits, character counts, date constraints |
| Integration | Validate cross-module data flow and trigger behavior |
| Security/RBAC | Confirm role permission boundaries are enforced |
| API | Validate REST endpoints, response codes, schema, field values |

## 4. Entry Criteria

- Test environment available with ITSM modules activated
- Test data (users, groups, catalog items) provisioned
- Test cases reviewed and approved
- Access credentials for all test roles confirmed

## 5. Exit Criteria

- All High and Critical priority test cases executed
- No open Critical or High severity defects
- Regression suite passed with ≥ 95% pass rate
- Defect closure rate ≥ 90%
- Test summary report delivered to stakeholders

## 6. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Workflow routing misconfiguration | Medium | High | Cover all approval path variations in test cases |
| RBAC permissions incorrectly assigned | Medium | High | Dedicated RBAC test suite with role boundary checks |
| SLA timers not triggering on state change | Low | High | Validate SLA activation in each relevant test case |
| API schema changes after upgrade | Medium | Medium | Include schema validation assertions in Postman |
| Notification emails not dispatched | Medium | Low | Verify notification triggers as part of each workflow test |

## 7. Defect Severity Classification

| Severity | Definition |
|---|---|
| Critical | System crash, data loss, core workflow completely broken |
| High | Major feature non-functional, no workaround available |
| Medium | Feature partially broken, workaround exists |
| Low | Minor UI issue, cosmetic defect, edge case |

## 8. Test Deliverables

- Test strategy (this document)
- Test cases per module (Markdown)
- Defect log with reproducibility steps
- API test scenarios (Postman)
- Test summary report (post-execution)
