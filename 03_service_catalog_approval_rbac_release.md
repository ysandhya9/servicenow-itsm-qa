# Test Cases — Service Catalog, Approval Flows, Role-Based Access & Release Validation

---

# Module: Service Catalog & Requests
**Total Test Cases:** 10

---

## TC-CAT-001 | Submit Service Catalog Request — All Fields Valid

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | End user logged in; catalog item with variables published |

**Steps:**
1. Navigate to **Service Portal > Service Catalog**
2. Search for and open a catalog item (e.g., "New Employee Onboarding")
3. Complete all mandatory variable fields
4. Click **Order Now**

**Expected Result:**
- Request created with auto-generated RITM number
- Confirmation message displayed to requester
- Approval task routed to configured approver
- Requester receives confirmation email

---

## TC-CAT-002 | Catalog Item — Mandatory Variable Validation (Negative)

| Field | Value |
|---|---|
| **Type** | Negative |
| **Priority** | High |
| **Preconditions** | Catalog item with mandatory variables |

**Steps:**
1. Open catalog item in Service Portal
2. Leave one or more mandatory variable fields blank
3. Click **Order Now**

**Expected Result:**
- Submission blocked
- Validation error highlighted on each empty mandatory field
- RITM NOT created

---

## TC-CAT-003 | Approval Routing on Catalog Request

| Field | Value |
|---|---|
| **Type** | Integration |
| **Priority** | High |
| **Preconditions** | Catalog item configured with approval workflow; approver account exists |

**Steps:**
1. Submit catalog request as end user
2. Log in as designated approver
3. Navigate to **My Approvals** or approval notification email
4. Click **Approve**

**Expected Result:**
- Approval task visible in approver's queue
- On approval, RITM state advances to fulfillment stage
- Requester notified of approval
- Fulfillment task assigned to correct group

---

## TC-CAT-004 | Request Cancellation Before Approval

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | RITM in Pending Approval state |

**Steps:**
1. Open submitted RITM in portal as requester
2. Click **Cancel Request**
3. Confirm cancellation

**Expected Result:**
- RITM state = **Cancelled**
- Open approval tasks cancelled automatically
- Fulfillment tasks not created
- Requester and approver notified of cancellation

---

## TC-CAT-005 | SLA on Catalog Fulfillment

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | SLA configured for catalog item type |

**Steps:**
1. Submit approved catalog request
2. Navigate to RITM record → SLA related list

**Expected Result:**
- Correct SLA attached based on catalog item category
- SLA timer starts after approval
- Breach warning notification triggers at configured threshold

---

## TC-CAT-006 | Multi-Item Cart Order

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Multiple catalog items available; end user logged in |

**Steps:**
1. Add 3 different catalog items to cart
2. Complete variables for each item
3. Submit cart order

**Expected Result:**
- Separate RITM created for each catalog item
- All RITMs linked under one REQ (Request) record
- Each RITM routes independently to its configured approver

---

## TC-CAT-007 | Fulfillment Task Completion Closes RITM

| Field | Value |
|---|---|
| **Type** | Integration |
| **Priority** | High |
| **Preconditions** | RITM in fulfillment stage; fulfillment task assigned |

**Steps:**
1. Log in as fulfiller
2. Navigate to assigned fulfillment task
3. Complete work, add notes, set state = **Closed Complete**

**Expected Result:**
- Fulfillment task closes
- RITM state advances to **Closed Complete** if all tasks done
- Requester notified of fulfillment completion

---

## TC-CAT-008 | Catalog Item Variable Dependency (Conditional Fields)

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Catalog item with conditional variable logic configured |

**Steps:**
1. Open catalog item
2. Select option that triggers a dependent field to appear (e.g., select "Yes" on "Do you need VPN access?")
3. Verify dependent field appears
4. Select "No" and verify dependent field is hidden

**Expected Result:**
- Dependent variable shows/hides based on parent selection
- Mandatory state of dependent field changes accordingly

---

## TC-CAT-009 | Catalog Request Visibility — Requester Cannot See Others' Requests

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | High |
| **Preconditions** | Two end user accounts; each with submitted requests |

**Steps:**
1. Log in as User A → navigate to "My Requests"
2. Verify only User A's RITMs are visible
3. Attempt to directly access URL of User B's RITM

**Expected Result:**
- User A cannot see User B's requests in "My Requests" list
- Direct URL access to another user's RITM returns permission error or blank record

---

## TC-CAT-010 | Rejected Catalog Request — Requester Notification

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | RITM in Pending Approval state |

**Steps:**
1. Log in as approver → open approval task
2. Click **Reject** and enter rejection reason
3. Verify requester notification

**Expected Result:**
- Approval task rejected with mandatory comments
- RITM state = **Cancelled** or **Rejected**
- Requester notified with rejection reason
- No fulfillment tasks created

---
---

# Module: Approval Flows
**Total Test Cases:** 9

---

## TC-APR-001 | Single-Level Approval — Approved

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Record requiring single approver; approver account exists |

**Steps:**
1. Submit request that triggers single-level approval
2. Log in as designated approver
3. Open approval task → click **Approve**

**Expected Result:**
- Approval task state = **Approved**
- Parent record advances to next workflow state
- Requester notified of approval

---

## TC-APR-002 | Multi-Level Approval — All Approvers Must Approve

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Workflow requiring 2+ sequential approvers |

**Steps:**
1. Submit request triggering multi-level approval
2. Level 1 approver approves → verify Level 2 approval task created
3. Level 2 approver approves → verify record advances

**Expected Result:**
- Level 2 approval task created only after Level 1 approval
- Record advances after all levels approved
- Each approval logged with approver name and timestamp

---

## TC-APR-003 | Approval Rejection at Level 1 Stops Flow

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Multi-level approval workflow |

**Steps:**
1. Submit request with multi-level approval
2. Level 1 approver rejects with comments

**Expected Result:**
- Level 2 approval task NOT created
- Parent record moves to rejected/cancelled state
- Requester notified with Level 1 rejection reason

---

## TC-APR-004 | Approval Delegation

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Delegation configured for approver; delegate account exists |

**Steps:**
1. Set delegation for Approver A to Approver B for a date range
2. Submit request requiring Approver A during the delegation window
3. Log in as Approver B and navigate to My Approvals

**Expected Result:**
- Approval task visible in Approver B's queue
- Approver B can approve/reject on behalf of Approver A
- Activity log records delegation action

---

## TC-APR-005 | Approver Receives Email Notification

| Field | Value |
|---|---|
| **Type** | Integration |
| **Priority** | High |
| **Preconditions** | Notification rules configured; SMTP enabled in instance |

**Steps:**
1. Submit request requiring approval
2. Check approver's email inbox

**Expected Result:**
- Email received with request details and direct approval link
- Clicking link opens the approval task in ServiceNow

---

## TC-APR-006 | Approval Timeout / Escalation

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | Medium |
| **Preconditions** | Approval SLA / escalation timer configured |

**Steps:**
1. Submit request requiring approval
2. Allow approval task to remain unanswered past configured SLA
3. Monitor escalation behavior

**Expected Result:**
- Reminder notification sent to approver at threshold
- Escalation notification sent to manager if timeout exceeded
- Approval task flagged with SLA breach indicator

---

## TC-APR-007 | Non-Approver Cannot Approve (RBAC)

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | High |
| **Preconditions** | Approval task exists; test user with no approver role |

**Steps:**
1. Log in as standard ITIL user (no approver role)
2. Attempt to navigate to and approve an open approval task

**Expected Result:**
- Approve/Reject buttons not visible or disabled
- Direct URL access to approval task returns read-only view
- No approval action can be recorded

---

## TC-APR-008 | Requester Cannot Approve Own Request

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | Critical |
| **Preconditions** | Requester also has approver role in system |

**Steps:**
1. Submit request as User A (who also has approver role)
2. Navigate to approval task for own request
3. Attempt to self-approve

**Expected Result:**
- Self-approval blocked — system enforces separation of duties
- Error or restriction displayed
- Request cannot progress without a different approver

---

## TC-APR-009 | Approval Comments Are Mandatory on Rejection

| Field | Value |
|---|---|
| **Type** | Negative |
| **Priority** | High |
| **Preconditions** | Open approval task; logged in as approver |

**Steps:**
1. Open approval task
2. Click **Reject** without entering comments
3. Attempt to save

**Expected Result:**
- Rejection blocked with validation error on comments field
- Approval task NOT rejected without mandatory comments

---
---

# Module: Role-Based Access Control (RBAC)
**Total Test Cases:** 8

---

## TC-RBAC-001 | ITIL User Can Create Incident, Cannot Delete

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | Critical |
| **Preconditions** | User with ITIL role only |

**Steps:**
1. Log in as ITIL User
2. Create a new incident successfully
3. Open existing incident → attempt to find Delete option

**Expected Result:**
- Incident creation succeeds
- No Delete button or option visible
- Right-click context menu does not expose delete action

---

## TC-RBAC-002 | Fulfiller Cannot Access Change Management Module

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | High |
| **Preconditions** | User with Fulfiller role only (no Change role) |

**Steps:**
1. Log in as Fulfiller
2. Attempt to navigate to **Change > All** in application navigator
3. Attempt direct URL access to a Change record

**Expected Result:**
- Change Management menu not visible in navigator
- Direct URL access returns "Insufficient Permissions" or blank record

---

## TC-RBAC-003 | Admin Can Access All Modules

| Field | Value |
|---|---|
| **Type** | Functional |
| **Priority** | High |
| **Preconditions** | Admin account |

**Steps:**
1. Log in as System Administrator
2. Navigate to Incident, Change, Service Catalog, CMDB, User Management in succession

**Expected Result:**
- All modules accessible without permission errors
- Full CRUD operations available across all modules

---

## TC-RBAC-004 | Standard User Cannot View Other Users' Personal Data

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | High |
| **Preconditions** | Two standard user accounts |

**Steps:**
1. Log in as User A
2. Attempt to navigate to sys_user table or User Management
3. Attempt to access User B's profile record

**Expected Result:**
- sys_user table not accessible
- User B's profile returns permission error
- User A can only view own profile in self-service

---

## TC-RBAC-005 | Approver Role Can Only Approve, Not Create Change Requests

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | High |
| **Preconditions** | User with Approver role only (no Change Initiator role) |

**Steps:**
1. Log in as Approver-only user
2. Attempt to navigate to **Change > Create New**

**Expected Result:**
- Create New option not available
- Approver can view changes pending approval but cannot initiate new ones

---

## TC-RBAC-006 | ITIL Role Cannot Modify System Configuration

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | Critical |
| **Preconditions** | User with ITIL role only |

**Steps:**
1. Log in as ITIL User
2. Attempt to access **System Settings > Plugins**, **System Definition > Business Rules**, or **System Security > Access Control**

**Expected Result:**
- System administration menus not visible in application navigator
- Direct URL access to admin modules returns permission denied

---

## TC-RBAC-007 | Role Removal Immediately Revokes Access

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | High |
| **Preconditions** | Admin account; test user with Change role |

**Steps:**
1. Log in as Admin → remove Change Initiator role from test user
2. Log in as test user (or refresh session)
3. Attempt to access Change Management module

**Expected Result:**
- Access revoked immediately or on next login
- Change module no longer accessible
- No residual permissions from removed role

---

## TC-RBAC-008 | Fulfiller Can Only See Tasks Assigned to Their Group

| Field | Value |
|---|---|
| **Type** | Security |
| **Priority** | High |
| **Preconditions** | Fulfiller belongs to Group A only; tasks exist for Group A and Group B |

**Steps:**
1. Log in as Fulfiller (Group A)
2. Navigate to **My Work** or task list

**Expected Result:**
- Only Group A's tasks visible in default views
- Group B's tasks not returned in unfiltered list views
- Fulfiller cannot reassign tasks to other groups without appropriate role

---
---

# Module: Release Validation
**Total Test Cases:** 7

---

## TC-REL-001 | Post-Upgrade Smoke Test — Incident Module

| Field | Value |
|---|---|
| **Type** | Regression |
| **Priority** | Critical |
| **Preconditions** | Platform upgrade completed; smoke test window active |

**Steps:**
1. Create a new incident with all mandatory fields
2. Assign to a group and transition through full lifecycle to Closed
3. Verify all field validations and notifications fire correctly

**Expected Result:**
- Incident lifecycle completes without error
- No JavaScript errors in browser console
- All notifications sent as expected
- SLA timers activate correctly

---

## TC-REL-002 | Post-Upgrade Smoke Test — Change Module

| Field | Value |
|---|---|
| **Type** | Regression |
| **Priority** | Critical |
| **Preconditions** | Post-upgrade environment |

**Steps:**
1. Create Normal change → submit for approval → approve → implement → close
2. Verify each state transition and approval task creation

**Expected Result:**
- Normal change lifecycle completes end-to-end
- CAB approval routing functions correctly
- No data loss or field corruption after upgrade

---

## TC-REL-003 | Post-Upgrade Smoke Test — Service Catalog

| Field | Value |
|---|---|
| **Type** | Regression |
| **Priority** | Critical |
| **Preconditions** | Post-upgrade environment |

**Steps:**
1. Submit catalog request → approve → fulfill → close RITM

**Expected Result:**
- Catalog request lifecycle completes without errors
- Variable data retained correctly through fulfillment

---

## TC-REL-004 | Integration Endpoint Validation Post-Upgrade

| Field | Value |
|---|---|
| **Type** | Regression |
| **Priority** | High |
| **Preconditions** | Integrations configured (e.g., email, REST outbound, LDAP) |

**Steps:**
1. Trigger an action that fires each configured integration endpoint
2. Validate outbound REST call completes and response logged
3. Confirm LDAP sync (if applicable) returns correct user data

**Expected Result:**
- All integration endpoints respond as expected post-upgrade
- No authentication failures or endpoint timeouts
- Error logs clean in System Log

---

## TC-REL-005 | Regression — Custom Business Rules Still Fire

| Field | Value |
|---|---|
| **Type** | Regression |
| **Priority** | High |
| **Preconditions** | Custom business rules documented pre-upgrade |

**Steps:**
1. Execute actions known to trigger each custom business rule
2. Verify expected behavior per pre-upgrade baseline

**Expected Result:**
- All custom business rules execute without script errors
- Behavior matches pre-upgrade baseline
- No business rule conflicts with new platform version

---

## TC-REL-006 | User Access Post-Upgrade — Role Assignments Intact

| Field | Value |
|---|---|
| **Type** | Regression |
| **Priority** | High |
| **Preconditions** | User role assignments documented before upgrade |

**Steps:**
1. Log in as key user personas (ITIL User, Approver, Fulfiller, Admin)
2. Verify module access and permissions for each

**Expected Result:**
- All role-based access intact post-upgrade
- No unintended role additions or removals
- Self-service portal accessible to end users

---

## TC-REL-007 | Performance Baseline — Key Page Load Times

| Field | Value |
|---|---|
| **Type** | Performance |
| **Priority** | Medium |
| **Preconditions** | Baseline page load metrics documented pre-upgrade |

**Steps:**
1. Load Incident list, Change list, and Service Portal home
2. Record load times using browser developer tools
3. Compare against pre-upgrade baseline

**Expected Result:**
- Page load times within ±20% of pre-upgrade baseline
- No significant degradation in key ITSM module performance
- Browser console shows no new errors or resource failures
