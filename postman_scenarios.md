# API Test Scenarios — ServiceNow Table API (Postman)

**Tool:** Postman  
**Base URL:** `https://{{instance}}.service-now.com/api/now/table`  
**Authentication:** Basic Auth (username/password) or OAuth 2.0  
**Content-Type:** `application/json`  
**Accept:** `application/json`

> **Variables used in collection:**  
> `{{instance}}` — ServiceNow instance subdomain  
> `{{username}}` — API user with appropriate role  
> `{{password}}` — API user password  
> `{{incident_sys_id}}` — sys_id of a target incident record

---

## Module: Incident Management API

---

### API-INC-001 | GET — Retrieve Incident by Number

**Method:** `GET`  
**Endpoint:** `/api/now/table/incident?sysparm_query=number=INC0010001&sysparm_fields=number,state,priority,assigned_to,short_description`

**Headers:**
```
Accept: application/json
Authorization: Basic {{base64_credentials}}
```

**Expected Response:**
- Status Code: `200 OK`
- Response body contains exactly 1 record
- Fields returned: `number`, `state`, `priority`, `assigned_to`, `short_description`
- `number` value = `INC0010001`

**Assertions to Validate:**
- `response.status === 200`
- `response.body.result.length === 1`
- `response.body.result[0].number === "INC0010001"`
- `response.body.result[0].priority` is not null

---

### API-INC-002 | POST — Create New Incident

**Method:** `POST`  
**Endpoint:** `/api/now/table/incident`

**Request Body:**
```json
{
  "caller_id": "6816f79cc0a8016401c5a33be04be441",
  "category": "software",
  "subcategory": "email",
  "short_description": "API Test - Email client not loading",
  "description": "User reports email client fails to load since this morning.",
  "impact": "2",
  "urgency": "2",
  "assignment_group": "8a4dde73c6112278017a6a4baf547aa7"
}
```

**Expected Response:**
- Status Code: `201 Created`
- Response body contains `sys_id` of newly created record
- `number` field auto-generated (format: `INC0XXXXXXX`)
- `state` = `1` (New)
- `priority` = `3` (auto-calculated: Impact 2 + Urgency 2)

**Assertions to Validate:**
- `response.status === 201`
- `response.body.result.sys_id` is not null
- `response.body.result.number` starts with `"INC"`
- `response.body.result.priority === "3"`
- `response.body.result.state === "1"`

**Post-Condition:** Save `sys_id` to collection variable `{{incident_sys_id}}` for use in subsequent tests.

---

### API-INC-003 | PATCH — Update Incident State to Resolved

**Method:** `PATCH`  
**Endpoint:** `/api/now/table/incident/{{incident_sys_id}}`

**Request Body:**
```json
{
  "state": "6",
  "close_code": "Solved (Permanently)",
  "close_notes": "Issue resolved via API test - email client reinstalled."
}
```

**Expected Response:**
- Status Code: `200 OK`
- `state` = `6` (Resolved)
- `close_code` = `"Solved (Permanently)"`
- `resolved_at` timestamp populated

**Assertions to Validate:**
- `response.status === 200`
- `response.body.result.state === "6"`
- `response.body.result.close_notes` contains `"email client reinstalled"`
- `response.body.result.resolved_at` is not null

> **Known Defect:** Workflow actions (notifications, SLA updates) do not fire on API-driven state changes. See DEF-010.

---

### API-INC-004 | GET — Unauthorized Access (Negative)

**Method:** `GET`  
**Endpoint:** `/api/now/table/incident`  
**Authentication:** Invalid credentials (wrong password)

**Expected Response:**
- Status Code: `401 Unauthorized`
- Response body contains error message
- No incident data returned

**Assertions to Validate:**
- `response.status === 401`
- `response.body.error` is not null
- `response.body.result` is null or absent

---

## Module: Change Management API

---

### API-CHG-001 | POST — Create Normal Change Request

**Method:** `POST`  
**Endpoint:** `/api/now/table/change_request`

**Request Body:**
```json
{
  "type": "normal",
  "short_description": "API Test - Firewall rule update",
  "description": "Update inbound firewall rules on prod server.",
  "category": "Network",
  "risk": "2",
  "impact": "2",
  "assignment_group": "d625dccec0a8016700a222a0f7900d06",
  "start_date": "2025-09-15 02:00:00",
  "end_date": "2025-09-15 04:00:00"
}
```

**Expected Response:**
- Status Code: `201 Created`
- `type` = `"normal"`
- `state` = `"-5"` (New) or `"-4"` (Assess) depending on workflow
- Auto-generated CHG number

**Assertions to Validate:**
- `response.status === 201`
- `response.body.result.number` starts with `"CHG"`
- `response.body.result.type === "normal"`
- `response.body.result.risk === "2"`

---

### API-CHG-002 | GET — Query Changes by Assignment Group

**Method:** `GET`  
**Endpoint:** `/api/now/table/change_request?sysparm_query=assignment_group.name=CAB Approval&sysparm_fields=number,state,type,risk&sysparm_limit=10`

**Expected Response:**
- Status Code: `200 OK`
- Returns up to 10 change records
- All records belong to "CAB Approval" group

**Assertions to Validate:**
- `response.status === 200`
- `response.body.result.length <= 10`
- Each result contains `number`, `state`, `type`, `risk`

---

### API-CHG-003 | PATCH — Attempt State Transition Without Required Fields (Negative)

**Method:** `PATCH`  
**Endpoint:** `/api/now/table/change_request/{{change_sys_id}}`

**Request Body:**
```json
{
  "state": "0"
}
```
*(Attempting to move directly to Implement state, bypassing approval)*

**Expected Response:**
- Status Code: `200 OK` — record saves but workflow enforcement should prevent unauthorized state jump
- OR `409 Conflict` / `422 Unprocessable` if server-side validation blocks it

**Assertions to Validate:**
- Response documents actual resulting state
- If state change succeeds, log as defect — workflow controls should prevent bypassing approval via API

---

## Module: Service Catalog API

---

### API-CAT-001 | GET — Retrieve Available Catalog Items

**Method:** `GET`  
**Endpoint:** `/api/now/table/sc_cat_item?sysparm_query=active=true&sysparm_fields=name,category,price,sys_id&sysparm_limit=20`

**Expected Response:**
- Status Code: `200 OK`
- Returns list of active catalog items
- Each item has `name`, `category`, `sys_id`

**Assertions to Validate:**
- `response.status === 200`
- All returned items have `active = true` (verify a sample)
- `name` field is not null for any record

---

### API-CAT-002 | POST — Submit Catalog Order (RITM Creation)

**Method:** `POST`  
**Endpoint:** `/api/sn_sc/servicecatalog/items/{{cat_item_sys_id}}/order_now`

**Request Body:**
```json
{
  "sysparm_quantity": "1",
  "variables": {
    "requested_for": "6816f79cc0a8016401c5a33be04be441",
    "business_justification": "New employee requires standard software setup."
  }
}
```

**Expected Response:**
- Status Code: `200 OK`
- `request_number` populated with REQ number
- `request_id` contains sys_id of created request

**Assertions to Validate:**
- `response.status === 200`
- `response.body.result.request_number` starts with `"REQ"`
- `response.body.result.request_id.value` is not null

---

### API-CAT-003 | GET — Retrieve RITM Status

**Method:** `GET`  
**Endpoint:** `/api/now/table/sc_req_item/{{ritm_sys_id}}?sysparm_fields=number,state,approval,assigned_to`

**Expected Response:**
- Status Code: `200 OK`
- `number` starts with `"RITM"`
- `approval` = `"requested"` or `"approved"` depending on workflow stage

**Assertions to Validate:**
- `response.status === 200`
- `response.body.result.number` starts with `"RITM"`
- `response.body.result.state` is a valid RITM state value

---

## Postman Collection Setup Notes

### Environment Variables

| Variable | Description | Example |
|---|---|---|
| `instance` | Instance subdomain | `dev12345` |
| `username` | API user login | `api_test_user` |
| `password` | API user password | `stored in Postman Vault` |
| `base_url` | Constructed base URL | `https://dev12345.service-now.com` |
| `incident_sys_id` | Set dynamically after POST | saved via `pm.environment.set()` |
| `change_sys_id` | Set dynamically after POST | saved via `pm.environment.set()` |
| `ritm_sys_id` | Set dynamically after catalog order | saved via `pm.environment.set()` |

### Pre-request Script (Authentication Header)

```javascript
// Auto-encode Basic Auth credentials
const credentials = btoa(`${pm.environment.get("username")}:${pm.environment.get("password")}`);
pm.request.headers.add({ key: "Authorization", value: `Basic ${credentials}` });
```

### Test Script — Save sys_id After POST

```javascript
// Run in Tests tab of POST requests to capture sys_id
if (pm.response.code === 201 || pm.response.code === 200) {
    const responseJson = pm.response.json();
    const sysId = responseJson.result.sys_id;
    pm.environment.set("incident_sys_id", sysId);
    console.log("Saved sys_id:", sysId);
}
```

### Common Assertions Template

```javascript
// Status code check
pm.test("Status code is 200", () => pm.response.to.have.status(200));

// Response time check
pm.test("Response time < 3000ms", () => pm.expect(pm.response.responseTime).to.be.below(3000));

// Schema check — number field
pm.test("Number field present and not null", () => {
    const json = pm.response.json();
    pm.expect(json.result.number).to.not.be.null;
    pm.expect(json.result.number).to.not.be.undefined;
});
```
