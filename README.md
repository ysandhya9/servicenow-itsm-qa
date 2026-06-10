# ServiceNow ITSM Workflow Testing — QA Portfolio Project

> **Personal QA portfolio project** demonstrating end-to-end software testing skills applied to ServiceNow ITSM workflows. All test artifacts are based on ServiceNow ITSM standard platform behavior, ITIL v4 process flows, and industry QA best practices.

---

## Project Overview

This project covers structured test design, execution documentation, defect management, and API validation for a ServiceNow ITSM implementation. It demonstrates the ability to independently define test strategy, write comprehensive test cases, identify defect patterns, and validate REST API behavior — without relying on generated or templated output.

### Modules Covered

| Module | Test Cases | Regression Scenarios | API Scenarios |
|---|---|---|---|
| Incident Management | 12 | 6 | 4 |
| Change Management | 11 | 5 | 3 |
| Service Catalog & Requests | 10 | 4 | 3 |
| Approval Flows | 9 | 4 | 2 |
| Role-Based Access Control | 8 | 3 | 2 |
| Release Validation | 7 | 5 | 2 |
| **Total** | **57** | **27** | **16** |

---

## Repository Structure

```
servicenow-itsm-qa/
├── README.md                          ← You are here
│
├── test-plan/
│   └── test_strategy.md              ← Test strategy, scope, entry/exit criteria
│
├── test-cases/
│   ├── 01_incident_management.md     ← Create, assign, escalate, resolve, close
│   ├── 02_change_management.md       ← Normal/Standard/Emergency, CAB, rollback
│   ├── 03_service_catalog.md         ← Catalog requests, fulfillment, SLAs
│   ├── 04_approval_flows.md          ← Single/multi-level, rejection, delegation
│   ├── 05_role_based_access.md       ← ITIL user, approver, fulfiller, admin roles
│   └── 06_release_validation.md      ← Post-upgrade smoke, regression, stability
│
├── defect-log/
│   └── sample_defects.md             ← 10 sample defects with severity/impact/steps
│
└── api-testing/
    └── postman_scenarios.md          ← REST API test scenarios (Table API, Incident, Change)
```

---

## Tools & Technologies

| Area | Tools |
|---|---|
| Platform | ServiceNow ITSM (Incident, Change, Service Catalog, RBAC) |
| API Testing | Postman — REST calls against ServiceNow Table API |
| Test Management | Manual test cases structured for JIRA / Azure DevOps / TestRail import |
| Defect Tracking | Defect log with severity, impact, reproducibility, and status fields |
| Documentation | Markdown (GitHub-native) |
| QA Methodology | ISTQB Foundation — functional, regression, negative, boundary, security testing |

---

## Test Coverage Summary

### What Is Tested

- **Functional** — field validations, mandatory field enforcement, status transitions, workflow routing
- **Regression** — core ITSM workflows after configuration changes or platform upgrades
- **Negative/Boundary** — invalid inputs, missing required fields, unauthorized actions
- **Integration** — approval routing between modules, SLA trigger on state change, notification dispatch
- **Security/RBAC** — role permission boundaries, unauthorized access attempts, privilege escalation
- **API** — ServiceNow Table API CRUD operations, field-level validation via REST, response schema checks
- **Post-release stability** — smoke tests and regression suite for upgrade validation

### What Is Out of Scope

- Performance / load testing (requires live instance with data volume)
- ATF automated execution (requires active ServiceNow PDI)
- Custom application modules beyond standard ITSM

---

## Sample Test Case Format

Each test case follows this structure:

```
TC-ID   : INC-001
Title   : Create incident with all mandatory fields populated
Module  : Incident Management
Type    : Functional
Priority: High
```

**Preconditions:**
- Logged in as ITIL User role
- At least one active Assignment Group exists

**Steps:**
1. Navigate to Incident > Create New
2. Populate: Caller, Category, Subcategory, Short Description, Assignment Group
3. Set Impact = 2-Medium, Urgency = 2-Medium
4. Click Submit

**Expected Result:**
- Incident record created with auto-generated INC number
- Priority auto-calculated as P3 (based on Impact 2 + Urgency 2 matrix)
- Assignment Group populated, state = New
- Caller receives email notification

---

## Key QA Artifacts

| Artifact | Description | Location |
|---|---|---|
| Test Strategy | Scope, approach, entry/exit criteria, risk assessment | `/test-plan/test_strategy.md` |
| Incident Management TCs | 12 functional + regression test cases | `/test-cases/01_incident_management.md` |
| Change Management TCs | 11 test cases covering Normal, Standard, Emergency changes | `/test-cases/02_change_management.md` |
| Service Catalog TCs | 10 test cases for request submission, approval, fulfillment | `/test-cases/03_service_catalog.md` |
| Approval Flow TCs | 9 test cases for routing, rejection, delegation, timeout | `/test-cases/04_approval_flows.md` |
| RBAC TCs | 8 test cases validating role permission boundaries | `/test-cases/05_role_based_access.md` |
| Release Validation TCs | 7 smoke + regression scenarios for post-upgrade stability | `/test-cases/06_release_validation.md` |
| Defect Log | 10 sample defects with severity, impact, and reproducibility | `/defect-log/sample_defects.md` |
| API Test Scenarios | 16 Postman REST scenarios against ServiceNow Table API | `/api-testing/postman_scenarios.md` |

---

## Skills Demonstrated

- Test strategy definition and scope management
- Structured test case design (positive, negative, boundary, regression)
- Defect documentation with severity, impact, and reproducibility classification
- REST API testing against ServiceNow Table API using Postman
- ITSM process knowledge: Incident, Change, Service Catalog, RBAC
- ITIL v4 workflow understanding applied to QA validation
- Cross-functional QA thinking: functional → integration → regression → API

---

## Author

**Sandhyasree Yarra**
Senior QA Engineer | ISTQB Certified | GEN AI for QA Certified
yarrasandhyasree@gmail.com | [LinkedIn](#)
