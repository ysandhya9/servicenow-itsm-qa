# Test Cases — Incident Management

**Module:** Incident Management  
**Total Test Cases:** 12  
**Test Types:** Functional, Regression, Negative, Boundary

---

## TC-INC-001 | Create Incident — All Mandatory Fields

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Logged in as ITIL User; at least one active Assignment Group exists |

**Steps:**
1. Navigate to **Incident > Create New**
2. Populate: Caller, Category, Subcategory, Short Description, Assignment Group
3. Set Impact = 2-Medium, Urgency = 2-Medium
4. Click **Submit**

**Expected Result:**
- Incident created with auto-generated INC number
- Priority auto-calculated as **P3** (Impact 2 + Urgency 2 matrix)
- State = **New**, Assignment Group populated
- Caller receives email notification

---

## TC-INC-002 | Create Incident — Missing Mandatory Field (Negative)

| Field | Value |
|---|---|
| **Type** | Negative |
| **Priority** | High |
| **Preconditions** | Logged in as ITIL User |

**Steps:**
1. Navigate to **Incident > Create New**
2. Leave **Short Description** blank
3. Populate all other mandatory fields
4. Click **Submit**

**Expected Result:**
- Form submission blocked
- Red validation error displayed on Short Description field
- Incident record NOT created

---

## TC-INC-003 | Priority Auto-Calculation Based on Impact and Urgency

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | ITIL User logged in |

**Steps:**
1. Create new incident
2. Set Impact = **1-High**, Urgency = **1-High** → Verify Priority = **P1**
3. Set Impact = **2-Medium**, Urgency = **1-High** → Verify Priority = **P2**
4. Set Impact = **3-Low**, Urgency = **3-Low** → Verify Priority = **P4**

**Expected Result:**
- Priority field auto-populates correctly per the Impact/Urgency matrix for each combination
- Manual override of Priority field is not permitted for ITIL User role

---

## TC-INC-004 | Assign Incident to Support Group and Agent

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Incident in New state; target support group and agent exist |

**Steps:**
1. Open an existing incident in **New** state
2. Set **Assignment Group** = "IT Support"
3. Set **Assigned To** = a specific agent within that group
4. Save the record

**Expected Result:**
- Assigned agent receives email/notification of assignment
- State remains **New** or transitions to **In Progress** per workflow configuration
- Assignment history logged in Activity section

---

## TC-INC-005 | Incident State Transition — Full Lifecycle

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Incident in New state, assigned to agent |

**Steps:**
1. Open assigned incident → Set state to **In Progress** → Save
2. Set state to **On Hold** → Enter hold reason → Save
3. Set state back to **In Progress** → Save
4. Set state to **Resolved** → Enter Resolution Code and Resolution Notes → Save
5. Verify caller notification sent
6. Wait for auto-close timer OR manually set state to **Closed**

**Expected Result:**
- Each state transition succeeds without error
- Invalid transitions (e.g., New → Closed directly) are blocked
- Resolved notification sent to caller with resolution details
- Closed incident becomes read-only

---

## TC-INC-006 | P1 Incident Escalation

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Critical |
| **Preconditions** | P1 incident created and unassigned for defined SLA threshold |

**Steps:**
1. Create incident with Impact = 1-High, Urgency = 1-High (P1)
2. Leave incident unassigned past the SLA breach threshold
3. Monitor escalation behavior

**Expected Result:**
- SLA breach notification sent to IT Manager / escalation contact
- Incident flagged with SLA breach indicator
- Escalation logged in activity stream

---

## TC-INC-007 | SLA Timer Activation on Incident Creation

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | SLA definitions configured for P1–P4; ITIL User logged in |

**Steps:**
1. Create a P2 incident
2. Navigate to the **SLA** related list on the incident
3. Verify SLA timer has started

**Expected Result:**
- Correct SLA definition attached based on Priority
- SLA timer running from incident creation timestamp
- Percentage elapsed updates on refresh

---

## TC-INC-008 | Resolve Incident with Resolution Code

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Incident in In Progress state |

**Steps:**
1. Open In Progress incident
2. Set State = **Resolved**
3. Leave Resolution Code blank → attempt to save
4. Populate Resolution Code and Resolution Notes → Save

**Expected Result:**
- Save blocked when Resolution Code is blank (mandatory on resolve)
- After populating, incident saves to Resolved state
- Resolved timestamp recorded
- Caller notified of resolution

---

## TC-INC-009 | Reopen Resolved Incident

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Incident in Resolved state |

**Steps:**
1. Open a Resolved incident
2. Set State = **In Progress** (reopen)
3. Add note explaining reason for reopening
4. Save

**Expected Result:**
- Incident successfully transitions back to In Progress
- Reopen logged in activity stream with work note
- SLA timer resumes or new SLA created per configuration

---

## TC-INC-010 | Caller Cannot Modify Assignment Group

| Field | Value |
|---|---|
| **Type** | Security / RBAC |
| **Priority** | High |
| **Preconditions** | Logged in as Caller (self-service role, not ITIL user) |

**Steps:**
1. Log in as a standard user (no ITIL role)
2. Navigate to self-service portal → view own submitted incident
3. Attempt to change Assignment Group field

**Expected Result:**
- Assignment Group field is read-only for caller role
- No option to reassign or escalate
- User sees limited view of the incident record

---

## TC-INC-011 | Short Description Character Limit (Boundary)

| Field | Value |
|---|---|
| **Type** | Boundary |
| **Priority** | Medium |
| **Preconditions** | ITIL User logged in on incident form |

**Steps:**
1. Navigate to **Incident > Create New**
2. Enter exactly 160 characters in Short Description → Save
3. Enter 161 characters → attempt to Save
4. Enter 1 character → Save

**Expected Result:**
- 160 characters: accepted
- 161+ characters: truncated or validation error displayed
- 1 character: accepted (minimum boundary)

---

## TC-INC-012 | Incident Closure — Auto-Close After Resolution

| Field | Value |
|---|---|
| **Type** | Regression |
| **Priority** | Medium |
| **Preconditions** | Auto-close timer configured (e.g., 3 days after resolution) |

**Steps:**
1. Resolve an incident with valid resolution code
2. Do not take any action for the configured auto-close duration
3. Verify incident state after timer expires

**Expected Result:**
- Incident state automatically transitions to **Closed**
- Closure timestamp recorded
- Closed incident is read-only; no further edits permitted
