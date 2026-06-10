# Test Cases — Change Management

**Module:** Change Management  
**Total Test Cases:** 11  
**Test Types:** Functional, Regression, Negative, Integration

---

## TC-CHG-001 | Create Normal Change Request

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | ITIL Change Initiator role; assignment groups and CAB members configured |

**Steps:**
1. Navigate to **Change > Create New**
2. Select Type = **Normal**
3. Populate: Short Description, Description, Assignment Group, Category, Risk, Impact
4. Fill in Planning tab: Implementation Plan, Backout Plan, Test Plan
5. Submit for approval

**Expected Result:**
- Change record created with auto-generated CHG number
- State = **New**
- Risk and Impact fields saved correctly
- Change moves to **Assess** state upon submission
- CAB approval task created and routed to approvers

---

## TC-CHG-002 | Create Standard Change Request

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Standard change template exists; Change Initiator role |

**Steps:**
1. Navigate to **Change > Create New**
2. Select Type = **Standard**
3. Select an existing Standard Change Template
4. Verify pre-populated fields from template
5. Submit

**Expected Result:**
- Change record auto-populated from template
- Standard change bypasses CAB approval (pre-approved)
- State transitions directly to **Scheduled** or **Implement**
- Implementation tasks created from template

---

## TC-CHG-003 | Create Emergency Change Request

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Critical |
| **Preconditions** | Emergency CAB group configured; Change Manager role available |

**Steps:**
1. Navigate to **Change > Create New**
2. Select Type = **Emergency**
3. Populate mandatory fields with Urgency justification
4. Submit for Emergency CAB approval

**Expected Result:**
- Emergency change record created
- Routed to Emergency CAB (ECAB) for expedited approval
- Approval task created for ECAB members
- Short approval SLA applied vs. standard CAB timeline

---

## TC-CHG-004 | CAB Approval Workflow — Approved Path

| Field | Value |
|---|---|
| **Type** | Integration |
| **Priority** | High |
| **Preconditions** | Normal change in Assess state; CAB approver accounts exist |

**Steps:**
1. Open a Normal change in **Assess** state
2. Log in as CAB Approver
3. Navigate to Approvals related list → click **Approve**
4. Verify state transition

**Expected Result:**
- Approval record updated to **Approved** state
- Change state advances to **Scheduled** (if all approvers approved)
- Approval timestamp and approver name logged
- Change initiator notified of approval

---

## TC-CHG-005 | CAB Approval Workflow — Rejected Path

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Normal change in Assess state; CAB approver logged in |

**Steps:**
1. Open Normal change in Assess state
2. Log in as CAB Approver → click **Reject** with mandatory rejection comments
3. Verify state and notification behavior

**Expected Result:**
- Approval record updated to **Rejected**
- Change state reverts to **New** or **Draft**
- Rejection comments logged in activity stream
- Change initiator notified of rejection with comments

---

## TC-CHG-006 | Change Risk Assessment Validation

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Risk assessment questionnaire configured on change form |

**Steps:**
1. Create Normal change
2. Navigate to Risk Assessment section
3. Answer all risk questions
4. Save and verify auto-calculated risk score

**Expected Result:**
- Risk score calculated based on questionnaire responses
- Risk field on change record updated automatically (Low / Medium / High)
- High risk changes trigger additional approval step if configured

---

## TC-CHG-007 | Change State Transitions — Full Lifecycle

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Normal change approved by CAB |

**Steps:**
1. Advance approved change from **Scheduled** → **Implement**
2. Complete implementation tasks
3. Transition to **Review**
4. Close change as **Successful**

**Expected Result:**
- Each state transition completes without error
- Implementation tasks update on state change
- Closed change marked with closure code
- Post-implementation review notes saved

---

## TC-CHG-008 | Implementation Tasks Created and Assigned

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Change in Implement state |

**Steps:**
1. Open change in Implement state
2. Navigate to **Change Tasks** related list
3. Verify tasks created and assigned to implementation team
4. Complete each task and mark as Closed Complete

**Expected Result:**
- All implementation tasks visible in related list
- Tasks assigned to correct assignment groups
- Completing all tasks triggers change state update

---

## TC-CHG-009 | Conflict Detection — Overlapping Change Schedule

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Existing change scheduled for same CI and time window |

**Steps:**
1. Create new change targeting same CI as an existing scheduled change
2. Set overlapping start/end datetime
3. Submit and check for conflict warning

**Expected Result:**
- System displays conflict warning or error
- Conflicting change CHG number referenced in warning
- Change initiator must acknowledge or adjust schedule

---

## TC-CHG-010 | Backout Plan Mandatory on Normal Change (Negative)

| Field | Value |
|---|---|
| **Type** | Negative |
| **Priority** | High |
| **Preconditions** | Change Initiator role; Normal change in Draft state |

**Steps:**
1. Create Normal change
2. Leave Backout Plan field blank
3. Attempt to submit for approval

**Expected Result:**
- Submission blocked with validation error on Backout Plan
- Error message clearly identifies missing field
- Change remains in Draft state

---

## TC-CHG-011 | Post-Implementation Review — Change Closed Unsuccessful

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Change in Review state after failed implementation |

**Steps:**
1. Open change in Review state
2. Document implementation failure in Post-Implementation Review notes
3. Set Close Code = **Unsuccessful**
4. Submit closure

**Expected Result:**
- Change closes with **Unsuccessful** code
- PIR notes saved and visible in activity
- Incident(s) linked to the failed change if applicable
- Reporting data reflects unsuccessful closure
