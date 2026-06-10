# Defect Log — ServiceNow ITSM Workflow Testing

**Project:** ServiceNow ITSM QA Portfolio  
**Total Defects Logged:** 10  
**Format:** Defect ID | Title | Severity | Status | Module

---

## Defect Log Summary

| Defect ID | Title | Module | Severity | Status |
|---|---|---|---|---|
| DEF-001 | Priority not auto-calculated when Impact/Urgency changed via update set | Incident Management | High | Open |
| DEF-002 | Resolution Code field does not enforce mandatory rule on mobile browser | Incident Management | High | In Review |
| DEF-003 | CAB approval task not created for Normal change submitted on weekend | Change Management | Critical | Open |
| DEF-004 | Emergency change bypasses ECAB and auto-advances to Implement | Change Management | Critical | Fixed – Retest |
| DEF-005 | Catalog item mandatory variable allows submission with whitespace-only input | Service Catalog | Medium | Open |
| DEF-006 | Multi-level approval — Level 2 task created before Level 1 is approved | Approval Flows | High | Open |
| DEF-007 | Approver can approve own submitted catalog request (self-approval not blocked) | Approval Flows | Critical | Open |
| DEF-008 | ITIL User role can access sys_user table via direct URL | RBAC | High | Open |
| DEF-009 | Post-upgrade: Service Portal home page returns 403 for standard users | Release Validation | Critical | Fixed – Retest |
| DEF-010 | Postman Table API — PATCH request updates state field but does not trigger workflow | API | Medium | Open |

---

## Detailed Defect Records

---

### DEF-001 | Priority Not Auto-Calculated on Impact/Urgency Update

| Field | Value |
|---|---|
| **Module** | Incident Management |
| **Severity** | High |
| **Priority** | P1 |
| **Status** | Open |
| **Found In** | Test Case TC-INC-003 |
| **Reported By** | Sandhyasree Yarra |
| **Environment** | Test Instance |

**Summary:**  
When Impact and Urgency fields are updated on an existing incident (not during creation), the Priority field does not auto-recalculate. It retains the original Priority value set at creation.

**Steps to Reproduce:**
1. Create incident with Impact = 3-Low, Urgency = 3-Low → Priority = P4 (correct)
2. Edit incident → change Impact to 1-High, Urgency to 1-High
3. Save record
4. Observe Priority field

**Expected Result:** Priority auto-updates to P1  
**Actual Result:** Priority remains P4 — no recalculation triggered on update

**Impact:** Incident prioritization and SLA assignment are incorrect when severity changes after creation. High-severity incidents may be under-prioritized and miss SLA response targets.

**Reproducibility:** 100% — reproducible on every attempt

---

### DEF-002 | Resolution Code Not Mandatory on Mobile Browser

| Field | Value |
|---|---|
| **Module** | Incident Management |
| **Severity** | High |
| **Status** | In Review |
| **Found In** | TC-INC-008 |

**Summary:**  
The Resolution Code field is correctly enforced as mandatory on desktop browsers (Chrome, Firefox). However, on mobile browser (Safari/iOS), the field validation is bypassed and incidents can be resolved without a Resolution Code.

**Steps to Reproduce:**
1. Open an In Progress incident on mobile browser (Safari, iOS 17)
2. Set state to Resolved
3. Leave Resolution Code blank
4. Tap Save

**Expected Result:** Save blocked with mandatory field error  
**Actual Result:** Incident saves to Resolved state with empty Resolution Code

**Impact:** Data integrity issue — resolved incidents without resolution codes cannot be used for trend analysis or problem management.

**Reproducibility:** 100% on Safari/iOS; not reproducible on desktop Chrome/Firefox

---

### DEF-003 | CAB Approval Task Not Created for Weekend Submissions

| Field | Value |
|---|---|
| **Module** | Change Management |
| **Severity** | Critical |
| **Status** | Open |
| **Found In** | TC-CHG-004 |

**Summary:**  
Normal change requests submitted on Saturday or Sunday do not generate CAB approval tasks. The change remains in Assess state indefinitely with no approval tasks created.

**Steps to Reproduce:**
1. Submit a Normal change on a Saturday (system date)
2. Navigate to Approvals related list on the change

**Expected Result:** CAB approval task created and routed to approvers  
**Actual Result:** Approvals related list is empty; no tasks created

**Impact:** Critical — Normal changes cannot receive CAB approval on weekends. Any changes targeting Monday implementation are blocked from progressing.

**Reproducibility:** 100% on weekend system dates; works correctly on weekdays

---

### DEF-004 | Emergency Change Auto-Advances Without ECAB Approval

| Field | Value |
|---|---|
| **Module** | Change Management |
| **Severity** | Critical |
| **Status** | Fixed – Retest |
| **Found In** | TC-CHG-003 |

**Summary:**  
Emergency changes bypass the ECAB approval step entirely and auto-advance to Implement state immediately upon submission. No approval task is created.

**Steps to Reproduce:**
1. Create Emergency change with all mandatory fields
2. Submit for approval
3. Observe state and approval tasks

**Expected Result:** ECAB approval task created; change waits in Assess state  
**Actual Result:** Change immediately transitions to Implement; ECAB task never created

**Impact:** Change governance control completely bypassed for emergency changes. Unapproved changes can be implemented, violating change control policy and audit requirements.

**Reproducibility:** 100%

---

### DEF-005 | Catalog Mandatory Variable Accepts Whitespace-Only Input

| Field | Value |
|---|---|
| **Module** | Service Catalog |
| **Severity** | Medium |
| **Status** | Open |
| **Found In** | TC-CAT-002 |

**Summary:**  
A catalog item variable marked as mandatory accepts a value of only spaces (e.g., five space characters). The validation passes and the RITM is created with effectively empty data in the field.

**Steps to Reproduce:**
1. Open catalog item with mandatory text variable
2. Enter "     " (5 spaces) in the mandatory field
3. Submit request

**Expected Result:** Validation error — field value must not be blank or whitespace-only  
**Actual Result:** RITM created with whitespace value; mandatory check considers it populated

**Impact:** Fulfillment teams receive requests with missing required information, causing delays and re-work.

**Reproducibility:** 100%

---

### DEF-006 | Multi-Level Approval — Level 2 Created Before Level 1 Approved

| Field | Value |
|---|---|
| **Module** | Approval Flows |
| **Severity** | High |
| **Status** | Open |
| **Found In** | TC-APR-002 |

**Summary:**  
In a configured two-level sequential approval workflow, Level 2 approval task is created simultaneously with Level 1 instead of waiting for Level 1 approval to complete first.

**Steps to Reproduce:**
1. Submit request configured for sequential two-level approval
2. Immediately check Approvals related list

**Expected Result:** Only Level 1 approval task visible; Level 2 created only after Level 1 approved  
**Actual Result:** Both Level 1 and Level 2 approval tasks appear simultaneously upon submission

**Impact:** Approval sequence integrity broken. Level 2 approvers can approve before Level 1, defeating the purpose of sequential approval controls.

**Reproducibility:** 100%

---

### DEF-007 | Self-Approval Not Blocked for Catalog Requests

| Field | Value |
|---|---|
| **Module** | Approval Flows |
| **Severity** | Critical |
| **Status** | Open |
| **Found In** | TC-APR-008 |

**Summary:**  
A user who is also assigned as an approver for their own catalog request can approve their own submission. Separation of duties control is not enforced.

**Steps to Reproduce:**
1. Configure User A as the designated approver for a catalog item
2. Log in as User A and submit a request for that catalog item
3. Navigate to My Approvals
4. Approve the request as User A

**Expected Result:** Self-approval blocked — system should prevent the requester from approving their own request  
**Actual Result:** Approval succeeds; RITM advances to fulfillment

**Impact:** Critical compliance violation. Audit controls and financial governance policies requiring separation of duties are bypassed.

**Reproducibility:** 100%

---

### DEF-008 | ITIL User Can Access sys_user Table via Direct URL

| Field | Value |
|---|---|
| **Module** | RBAC |
| **Severity** | High |
| **Status** | Open |
| **Found In** | TC-RBAC-004 |

**Summary:**  
An ITIL User (non-admin) can access the full sys_user (Users) table and view all user records by navigating directly to the URL: `https://[instance].service-now.com/sys_user_list.do`

**Steps to Reproduce:**
1. Log in as ITIL User (no admin role)
2. Directly navigate to `/sys_user_list.do` in browser address bar
3. Observe access

**Expected Result:** Access denied — ITIL users should not have access to user management tables  
**Actual Result:** Full sys_user list loads with all user data visible including usernames and emails

**Impact:** PII exposure risk. All user account information accessible to any ITIL-role user, violating data privacy standards.

**Reproducibility:** 100%

---

### DEF-009 | Post-Upgrade: Service Portal Returns 403 for Standard Users

| Field | Value |
|---|---|
| **Module** | Release Validation |
| **Severity** | Critical |
| **Status** | Fixed – Retest |
| **Found In** | TC-REL-001 |

**Summary:**  
Following platform upgrade, standard end users receive a 403 Forbidden error when attempting to access the Service Portal (`/sp`). Admin accounts are not affected.

**Steps to Reproduce:**
1. Upgrade platform to new version
2. Log in as standard end user
3. Navigate to `/sp` (Service Portal)

**Expected Result:** Service Portal home page loads  
**Actual Result:** 403 Forbidden error; page does not load

**Impact:** All end users locked out of self-service portal post-upgrade. No catalog requests, incident submission, or request tracking possible.

**Reproducibility:** 100% for non-admin users post-upgrade

---

### DEF-010 | Postman PATCH — State Update Does Not Trigger Workflow

| Field | Value |
|---|---|
| **Module** | API |
| **Severity** | Medium |
| **Status** | Open |
| **Found In** | API-INC-003 |

**Summary:**  
When the incident state field is updated via the ServiceNow Table API (PATCH request), the record updates correctly but the associated workflow (e.g., notification on resolve, SLA pause on hold) does not trigger. The workflow only fires when state is changed via the UI.

**Steps to Reproduce:**
1. Send PATCH request: `PATCH /api/now/table/incident/{sys_id}` with body `{"state": "6"}` (Resolved)
2. Verify record state in UI — state = Resolved (correct)
3. Check email notification and SLA — neither fires

**Expected Result:** State change via API triggers same workflow as UI state change  
**Actual Result:** State updates in database but business rules/workflows suppressed during API call

**Impact:** Integrations that update incident state via API (e.g., monitoring tools auto-resolving incidents) will not trigger notifications, SLA updates, or downstream workflow actions.

**Reproducibility:** 100% via API; not reproducible via UI
