# Task 4: Software Test Plan

**Group:** G-C4-3 | **Student:** 202318010302 | **Subsystem:** AutoCare-Workshop (b) | **Module:** CHC6173 Software Engineering

This document contains:

- **Task 4(A) Unit Test Plan** — unit tests for the component `WorkLogService` (the component modelled in Task 3(A)).
- **Task 4(B) System Test Plan** — system tests for the use case `UC-M4 Record Completed Work` (the use case modelled in Task 1(b)).

Basis documents: `Task3A_Class_WorkLogService` (class diagram), `Task3B_Sequence_WorkLogService` (sequence diagram), `Task2a_Component_Workshop` + `Member_G-C4-3_202318010302_Task2a_SpecNotes.md` (architecture and interface specification), `Task1b_Activity_UC-M4` (activity diagram), case study v1.1 requirements (FR-M-1..FR-M-5, FR-M-4 updated in the announcement) and the detailed marking scheme.

---

# Part A — Task 4(A): Unit Test Plan (15 marks)

## A.1 Scope, basis and test approach

### A.1.1 Unit under test

The unit under test is the microservice component **WorkLogService** of the AutoCare-Workshop subsystem.

| Basis | Reference | What it fixes for this plan |
|---|---|---|
| Architectural design | Task 2(A): component `WorkLogService`; provided `IWorkLogAPI`; required `IAuthentication`, `IRepairStatusAPI`; persistence to `WorkshopDB` | component boundary, provided/required interfaces, stored data |
| Interface specification | Task 2(A) notes: `IWorkLogAPI.recordCompletedWork`, `IWorkLogAPI.getWorkLog`; `IAuthentication.login`, `IAuthentication.validateAccessCode`, `IAuthentication.logout`; `IRepairStatusAPI.updateRepairStatus`, `IRepairStatusAPI.getStatusHistory`; `WorkshopDB.WorkLog`, `LabourDetail`, `PartUsage` | operation signatures, parameters, response values |
| Detailed structural design | Task 3(A): `Task3A_Class_WorkLogService` | classes, attributes, methods, relationships, multiplicities |
| Detailed behavioural design | Task 3(B): `Task3B_Sequence_WorkLogService` | order of calls, frames (`alt`, `loop`), guard conditions, returned values |

### A.1.2 Classes covered (all classes of the Task 3(A) class diagram)

| # | Class / type | Stereotype | Attributes | Methods (incl. constructor) |
|---|---|---|---|---|
| 1 | `WorkLogController` | boundary / controller | 3 | 4 (`WorkLogController`, `recordCompletedWork`, `getWorkLog`, `validateWorkLog`) |
| 2 | `WorkLog` | entity | 10 | 5 (`WorkLog`, `validate`, `getValidationErrors`, `calculateLabourCost`, `submit`) |
| 3 | `LabourDetail` | entity | 4 | 2 (`LabourDetail`, `getCost`) |
| 4 | `WorkLogRepository` | persistence | 1 | 3 (`WorkLogRepository`, `save`, `findByTaskId`) |
| 5 | `PartUsage` | value object | 3 | 2 (`PartUsage`, `getTotalPrice`) |
| 6 | `LogStatus` | enumeration | 3 literals (`Draft`, `Submitted`, `Verified`) | — |
| 7 | `IAuthentication` | interface (provided by `Common-IdentityAuthService`) | — | 3 (`login`, `validateAccessCode`, `logout`) |
| 8 | `IRepairStatusAPI` | interface (provided by `RepairStatusService`) | — | 2 (`updateRepairStatus`, `getStatusHistory`) |
| **Total** | **8 model elements** | | **21 attributes + 3 literals** | **21 methods** |

The Task 3(A) class diagram declares the complete operation set of both required interfaces exactly as listed in the Task 2(A) interface table, including `IAuthentication.logout(accessCode)` and `IRepairStatusAPI.getStatusHistory(taskId, accessCode)`; secured operations carry `accessCode` as a request parameter (`updateRepairStatus(taskId, status, accessCode)`). All five required-interface operations are in scope of this unit test plan: `validateAccessCode` and `updateRepairStatus` are exercised through `WorkLogController`, while `login`, `logout` and `getStatusHistory` are verified as **required-interface contract tests** (UT-A01, UT-A02, UT-A07–A09, UT-I04–I06) using the spec-derived test doubles described in A.2.3, because the provider implementations (`Common-IdentityAuthService`, `RepairStatusService`) lie outside the unit boundary.

### A.1.3 Test approach, techniques and environment

| Item | Choice |
|---|---|
| Test level / technique | White-box unit tests, specification- and structure-based (statement, branch and boundary-value coverage of every method) |
| Framework | JUnit 5 (`@Test`, `@BeforeEach`); Mockito for test doubles; assertions with JUnit `assertEquals` / `assertThrows` |
| Test doubles | `IAuthentication` and `IRepairStatusAPI` are external provided interfaces and are replaced by test doubles configured from their interface contracts: Mockito mocks (`authMock`, `statusMock`) for controller interaction tests, and stateful spec-derived fakes (`authStub`, `statusStub`, A.2.3) for the contract tests of `login`, `logout` and `getStatusHistory` where state must persist across calls. In `WorkLogController` tests the `WorkLogRepository` collaborator is also mocked; the domain objects `WorkLog`, `LabourDetail`, `PartUsage`, `LogStatus` are exercised as real objects. |
| Repository tests | `WorkLogRepository` is tested against a real in-memory H2 database created with the `WorkshopDB` schema (`WorkLog`, `LabourDetail`, `PartUsage`), so persistence and reconstruction are actually executed. |
| White-box access | Tests are placed in the same package as the classes under test, so private attributes (`logId`, `status`, `dbConnection`, `workLogRepo`, …) are asserted directly. |
| Pattern | Arrange–Act–Assert; one behaviour per test case; every test starts from a fresh fixture (new mocks / fresh database). |
| Money rounding | `LabourDetail.getCost()`, `PartUsage.getTotalPrice()` and `WorkLog.calculateLabourCost()` round with `BigDecimal` `HALF_UP` to 2 decimal places; expected values in the tables already include the rounding. |
| Outcome notation | Success outcomes follow the Task 3(A) signatures (`WorkLog`, `boolean`, `double`, `void`). Failure outcomes follow the `IWorkLogAPI` specification in Task 2(A): `accessDenied` errorMessage, `ValidationResult(errors)`, `errorMessage` (`workLogPersistenceFailed`, `repairStatusUpdateFailed`, `workLogNotFound`). |

### A.1.4 Behaviour rules enforced by the unit tests

**Validation rules of `WorkLog.validate()`** — `validate()` resets `validationErrors`, evaluates all rules without short-circuiting, collects messages in the order below and returns `true` iff the list is empty.

| Rule | Condition (valid when) | Error message |
|---|---|---|
| VR-1 | `taskId` not null and not blank | `taskId is required` |
| VR-2 | `mechanicId` not null and not blank | `mechanicId is required` |
| VR-3 | `description` not null and not blank | `description is required` |
| VR-4 | `labourDetails` not null and not empty | `at least one labour detail is required` |
| VR-5 | every `labourDetails[i]` not null | `labour[i] must not be null` |
| VR-6 | `labourDetails[i].activity` not null and not blank | `labour[i].activity is required` |
| VR-7 | `labourDetails[i].hours > 0` | `labour[i].hours must be > 0` |
| VR-8 | `labourDetails[i].rate >= 0` | `labour[i].rate must be >= 0` |
| VR-9 | every `partsUsed[i]` not null; `partId` not blank; `quantity > 0`; `unitPrice >= 0` | `parts[i] must not be null` / `parts[i].partId is required` / `parts[i].quantity must be > 0` / `parts[i].unitPrice must be >= 0` |
| VR-10 | `partsUsed` may be empty (no parts used) | not an error |

**Controller behaviour of `WorkLogController`**

| Rule | Behaviour |
|---|---|
| BR-1 | `recordCompletedWork` first calls `authClient.validateAccessCode(accessCode, ipAddress)`, where `ipAddress` is taken from the current request context (fixture IP `192.168.10.24`). If it returns `false`, the call returns `accessDenied` errorMessage immediately: no `WorkLog` is created, nothing is saved, no repair status is updated. |
| BR-2 | Otherwise the controller creates `new WorkLog(taskId, mechanicId, description, labour, parts)`, calls `calculateLabourCost()` and `validate()`. If validation fails it returns `ValidationResult(log.getValidationErrors())`; nothing is saved and the repair status is not updated. |
| BR-3 | If valid: `submit()` is called (status `Draft` → `Submitted`), then `workLogRepo.save(log)`. If `save` returns `false`, the call returns errorMessage `workLogPersistenceFailed` and `updateRepairStatus` is **not** called. |
| BR-4 | If the save succeeded, `statusClient.updateRepairStatus(taskId, "Completed", accessCode)` is called. If it returns `true` the controller returns the `WorkLog`; if it returns `false` it returns errorMessage `repairStatusUpdateFailed` and the saved `WorkLog` remains stored with status `Submitted`. |
| BR-5 | `getWorkLog(taskId, accessCode)`: validates the access code first (same as BR-1); then `workLogRepo.findByTaskId(taskId)`; `null` → errorMessage `workLogNotFound`; otherwise the `WorkLog`. |
| BR-6 | `validateWorkLog(log)` delegates to `log.validate()`; a `null` argument returns `false`. |

## A.2 Shared test fixtures

### A.2.1 Fixture data (used by name in the test-case tables)

| Fixture | Value / construction | Computed value |
|---|---|---|
| `FT-TASK` / `FT-TASK2` | `"T-1001"` / `"T-1002"` | — |
| `FT-MECH` / `FT-MECH2` | `"M-07"` / `"M-03"` | — |
| `FT-IP` | `"192.168.10.24"` (client IP in the request context) | — |
| `FT-CODE` | `"AC-4471"` (valid access code of `M-07` at `FT-IP`) | — |
| `FT-CODE-INVALID` | `"AC-0000"` (never issued) | — |
| `FT-CODE-EXPIRED` | `"AC-9001"` (issued to `M-07`, expired) | — |
| `FT-DESC` | `"Replaced front brake pads and bled brake lines"` | — |
| `FT-L1` | `new LabourDetail("LD-01", "Replace brake pads", 1.5, 40.00)` | cost `60.00` |
| `FT-L2` | `new LabourDetail("LD-02", "Bleed brake lines", 0.75, 40.00)` | cost `30.00` |
| `FT-L0` | `new LabourDetail("LD-03", "Final inspection", 0.0, 40.00)` | cost `0.00` |
| `FT-LNEG` | `new LabourDetail("LD-04", "Weld exhaust", -1.0, 40.00)` | cost `-40.00` |
| `FT-LRND` | `new LabourDetail("LD-05", "Diagnose", 0.75, 33.33)` | cost `25.00` (24.9975 rounded) |
| `FT-LFREE` | `new LabourDetail("LD-06", "Warranty rework", 0.5, 0.00)` | cost `0.00` |
| `FT-P1` | `new PartUsage("BP-221", 1, 85.00)` | total `85.00` |
| `FT-P2` | `new PartUsage("BF-010", 2, 12.50)` | total `25.00` |
| `FT-P0` | `new PartUsage("OL-999", 0, 9.99)` | total `0.00` |
| `FT-PNEG` | `new PartUsage("BP-221", -1, 85.00)` | total `-85.00` |
| `FT-PRND` | `new PartUsage("WS-003", 3, 0.335)` | total `1.01` (1.005 rounded) |
| `FT-PFREE` | `new PartUsage("LP-001", 1, 0.00)` | total `0.00` |
| `FT-VALID-LABOUR` | `[FT-L1, FT-L2]` | `labourHours = 2.25`, labour cost `90.00` |
| `FT-VALID-PARTS` | `[FT-P1, FT-P2]` | parts total `110.00` |
| `FT-JDBC` | `"jdbc:h2:mem:workshop_test;DB_CLOSE_DELAY=-1"` | test database URL |
| `FT-JDBC-BAD` | `"jdbc:invalid:workshopdb"` | unreachable database URL |
| `FT-TODAY` | date of test execution (normalised to day precision) | `completedDate` |

### A.2.2 Fixture set-up for `WorkLogController` tests (UT-C..)

```java
repoMock   = mock(WorkLogRepository.class);
statusMock = mock(IRepairStatusAPI.class);
authMock   = mock(IAuthentication.class);
// default stubs (re-applied in @BeforeEach):
when(authMock.validateAccessCode(anyString(), eq("192.168.10.24"))).thenReturn(true);
when(repoMock.save(any(WorkLog.class))).thenReturn(true);
when(statusMock.updateRepairStatus(anyString(), anyString(), anyString())).thenReturn(true);
controller = new WorkLogController(repoMock, statusMock, authMock);
// request context: clientIp = "192.168.10.24"
```

Each case below overrides only the stubs stated in its "Method and Parameters" column. `verify(..., times(1))` / `never()` are used on the mocks; `ArgumentCaptor<WorkLog>` captures the object passed to `repoMock.save`.

### A.2.3 Spec-derived fakes for the required-interface contract tests (UT-A.., UT-I04–I06)

`authStub` implements the `IAuthentication` contract of Task 2(A) exactly; `statusStub` implements the `IRepairStatusAPI` contract. They are test doubles written from the interface specification (not production code) and are used where state must persist across calls:

| Double | Seeded state and behaviour |
|---|---|
| `authStub` | **Active codes:** `AC-4471` → user `m07`, role `mechanic`, IP `192.168.10.24`; `AC-7788` → user `m03`, role `mechanic`, IP `192.168.10.24`. **Expired code:** `AC-9001` → user `m07`, IP `192.168.10.24`, expired. `AC-0000` is unknown. `login(userName, password, role)` returns `AC-4471` for `("m07","Secret#1","mechanic")`, `AC-7788` for `("m03","Secret#2","mechanic")`, and `null` otherwise. `validateAccessCode(accessCode, ipAddress)` returns `true` iff the code exists, is active, is not expired and `ipAddress` equals the IP bound to the code. `logout(accessCode)` returns `true` and deactivates the code iff it exists and is active; otherwise it returns `false` (no exception for `null` or blank). |
| `statusStub` | **Seeded history:** `T-1001` → `[StatusEntry("In Progress", 09:00)]`; `T-1002` → `[StatusEntry("In Progress", 09:10)]`. `updateRepairStatus(taskId, status, accessCode)` returns `false` if the task is unknown or `authStub.validateAccessCode(accessCode, <request-context IP>)` is `false`; otherwise it appends `StatusEntry(status, <test time>)` and returns `true`. `getStatusHistory(taskId, accessCode)` returns an unmodifiable copy of the task's entries in chronological order (oldest first) iff the task exists and the access code validates for the request-context IP; otherwise it returns an empty list (never `null`). |

The request-context IP defaults to `FT-IP` (`192.168.10.24`) and can be overridden by a test (e.g. `10.0.0.99` in UT-A06 and UT-I06).

### A.2.4 Test database schema for `WorkLogRepository` tests (UT-R..)

```sql
CREATE TABLE WorkLog (
  LogID VARCHAR(20) PRIMARY KEY, TaskID VARCHAR(20) NOT NULL, MechanicID VARCHAR(20) NOT NULL,
  CompletedDate DATE, Description VARCHAR(500), LabourHours DECIMAL(6,2), Status VARCHAR(20));
CREATE TABLE LabourDetail (
  LogID VARCHAR(20) NOT NULL, DetailID VARCHAR(20) NOT NULL, Activity VARCHAR(200),
  Hours DECIMAL(6,2), Rate DECIMAL(8,2), PRIMARY KEY (LogID, DetailID));
CREATE TABLE PartUsage (
  LogID VARCHAR(20) NOT NULL, PartID VARCHAR(20) NOT NULL, Quantity INT, UnitPrice DECIMAL(8,2),
  PRIMARY KEY (LogID, PartID));
```

Each repository test creates a fresh database at `FT-JDBC`, runs this DDL, and creates `repo = new WorkLogRepository(FT-JDBC)`.

## A.3 Test cases

### A.3.1 Class to test: `WorkLogController` (17 cases)

Covered attributes: `-workLogRepo`, `-statusClient`, `-authClient`. Covered methods: constructor, `recordCompletedWork`, `getWorkLog`, `validateWorkLog`.

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-C01 | Constructor — all three declared attributes are initialised | `new WorkLogController(repoMock, statusMock, authMock)` | White-box: `workLogRepo == repoMock`, `statusClient == statusMock`, `authClient == authMock` |
| UT-C02 | `recordCompletedWork` — valid request (happy path) | `recordCompletedWork("T-1001","M-07",FT-DESC,[FT-L1,FT-L2],[FT-P1,FT-P2],"AC-4471")` | Returns `WorkLog`: `logId` matches `^WL-[0-9]{6}$`; `taskId = "T-1001"`; `mechanicId = "M-07"`; `description = FT-DESC`; `completedDate = FT-TODAY`; `labourDetails = [FT-L1,FT-L2]`; `labourHours = 2.25`; `partsUsed = [FT-P1,FT-P2]`; `status = Submitted`; `validationErrors` empty. Verifies `authMock.validateAccessCode("AC-4471","192.168.10.24")` ×1, `repoMock.save(log)` ×1 (captured `log` is the returned instance), `statusMock.updateRepairStatus("T-1001","Completed","AC-4471")` ×1, in the order validate → save → update status |
| UT-C03 | `recordCompletedWork` — access code invalid | Valid data, `accessCode = "AC-0000"`; `authMock` returns `false` for `("AC-0000", FT-IP)` | Returns `accessDenied` errorMessage; no `WorkLog` returned; `repoMock.save` never called; `statusMock.updateRepairStatus` never called |
| UT-C04 | `recordCompletedWork` — access code expired | Valid data, `accessCode = "AC-9001"`; `authMock` returns `false` for `("AC-9001", FT-IP)` | Returns `accessDenied` errorMessage; `repoMock.save` never called; `statusMock.updateRepairStatus` never called |
| UT-C05 | `recordCompletedWork` — validation fails: zero labour hours | `description = FT-DESC`, `labour = [FT-L0]`, `parts = [FT-P1]`, code `"AC-4471"` | Returns `ValidationResult(errors)` with `errors = ["labour[0].hours must be > 0"]`; `authMock.validateAccessCode` ×1; `repoMock.save` never called; `statusMock.updateRepairStatus` never called |
| UT-C06 | `recordCompletedWork` — validation fails: blank description | `description = ""`, `labour = [FT-L1]`, `parts = []`, code `"AC-4471"` | Returns `ValidationResult(errors)` with `errors = ["description is required"]`; `repoMock.save` never called; `statusMock.updateRepairStatus` never called |
| UT-C07 | `recordCompletedWork` — validation fails: no labour detail | `description = FT-DESC`, `labour = []`, `parts = [FT-P1]`, code `"AC-4471"` | Returns `ValidationResult(errors)` with `errors = ["at least one labour detail is required"]`; `repoMock.save` never called; `statusMock.updateRepairStatus` never called |
| UT-C08 | `recordCompletedWork` — validation fails: zero part quantity | `description = FT-DESC`, `labour = [FT-L1]`, `parts = [FT-P0]`, code `"AC-4471"` | Returns `ValidationResult(errors)` with `errors = ["parts[0].quantity must be > 0"]`; `repoMock.save` never called; `statusMock.updateRepairStatus` never called |
| UT-C09 | `recordCompletedWork` — boundary: valid request with no parts used | `description = FT-DESC`, `labour = [FT-L1]`, `parts = []`, code `"AC-4471"` | Returns `WorkLog`: `labourHours = 1.5`; `partsUsed` empty; `status = Submitted`; `repoMock.save` ×1; `statusMock.updateRepairStatus("T-1001","Completed","AC-4471")` ×1 |
| UT-C10 | `recordCompletedWork` — persistence failure | Valid data; `repoMock.save` returns `false` | Returns errorMessage `workLogPersistenceFailed`; no `WorkLog` returned; `repoMock.save` ×1; `statusMock.updateRepairStatus` never called |
| UT-C11 | `recordCompletedWork` — repair-status update failure | Valid data; `repoMock.save` returns `true`, `statusMock.updateRepairStatus` returns `false` | Returns errorMessage `repairStatusUpdateFailed`; `repoMock.save` ×1; `statusMock.updateRepairStatus("T-1001","Completed","AC-4471")` ×1; no exception; captured `WorkLog` has `status = Submitted` |
| UT-C12 | `getWorkLog` — work log found | `getWorkLog("T-1001","AC-4471")`; `repoMock.findByTaskId("T-1001")` returns submitted `WorkLog` `wl` (`logId = "WL-000001"`) | Returns `wl` (same instance; all attributes unchanged); `authMock.validateAccessCode("AC-4471","192.168.10.24")` ×1; `repoMock.findByTaskId("T-1001")` ×1 |
| UT-C13 | `getWorkLog` — work log not found | `getWorkLog("T-1001","AC-4471")`; `repoMock.findByTaskId("T-1001")` returns `null` | Returns errorMessage `workLogNotFound`; no exception |
| UT-C14 | `getWorkLog` — invalid access code | `getWorkLog("T-1001","AC-0000")`; `authMock` returns `false` | Returns `accessDenied` errorMessage; `repoMock.findByTaskId` never called |
| UT-C15 | `validateWorkLog` — valid log | `validateWorkLog(new WorkLog("T-1001","M-07",FT-DESC,[FT-L1,FT-L2],[FT-P1,FT-P2]))` | `true` |
| UT-C16 | `validateWorkLog` — invalid log | `validateWorkLog(new WorkLog("T-1001","M-07",FT-DESC,[FT-L0],[]))` | `false` |
| UT-C17 | `validateWorkLog` — null argument (defensive) | `validateWorkLog(null)` | `false`; no exception |

### A.3.2 Class to test: `WorkLog` (30 cases)

Covered attributes: `-logId`, `-taskId`, `-mechanicId`, `-completedDate`, `-description`, `-labourDetails`, `-labourHours`, `-partsUsed`, `-status`, `-validationErrors`. Covered methods: constructor, `validate`, `getValidationErrors`, `calculateLabourCost`, `submit`.

Precondition for every case: real objects, no mocks; the expected `completedDate` is `FT-TODAY`; `status` starts as `LogStatus.Draft` unless stated.

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-W01 | Constructor — initialises all attributes | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1,FT-L2],[FT-P1,FT-P2])` | `logId` matches `^WL-[0-9]{6}$`; `taskId = "T-1001"`; `mechanicId = "M-07"`; `description = FT-DESC`; `completedDate = FT-TODAY`; `labourDetails = [FT-L1,FT-L2]`; `labourHours = 2.25`; `partsUsed = [FT-P1,FT-P2]`; `status = Draft`; `validationErrors` empty |
| UT-W02 | Constructor — generates a unique `logId` per instance | Two consecutive `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1,FT-L2],[])` calls | Both `logId` values match the pattern and are different (`assertNotEquals`) |
| UT-W03 | Constructor — `null` parts list | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1,FT-L2],null)` | `partsUsed` is an empty list (not `null`); `labourHours = 2.25`; `status = Draft`; `validate()` returns `true` (VR-10) |
| UT-W04 | Constructor — defensive copy of the input lists | Mutable `labour = [FT-L1,FT-L2]`, `parts = [FT-P1,FT-P2]`; construct `log`; then add `FT-L0` to `labour` and `FT-P0` to `parts` | `log.labourDetails` size 2; `log.labourHours = 2.25`; `log.partsUsed` size 2; `log.calculateLabourCost() = 90.00` (later mutation of the caller's lists has no effect) |
| UT-W05 | `validate` — valid work log | `validate()` on `new WorkLog("T-1001","M-07",FT-DESC,FT-VALID-LABOUR,FT-VALID-PARTS)` | `true`; `validationErrors` empty |
| UT-W06 | `validate` — zero labour hours (boundary, VR-7) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L0],[FT-P1])`, `validate()` | `false`; `validationErrors = ["labour[0].hours must be > 0"]` |
| UT-W07 | `validate` — negative labour hours (VR-7) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-LNEG],[])`, `validate()` | `false`; `validationErrors = ["labour[0].hours must be > 0"]` |
| UT-W08 | `validate` — blank description (VR-3) | `new WorkLog("T-1001","M-07","",[FT-L1],[])`, `validate()` | `false`; `validationErrors = ["description is required"]` |
| UT-W09 | `validate` — blank taskId and mechanicId (VR-1, VR-2) | `new WorkLog("", " ", FT-DESC, [FT-L1], [])`, `validate()` | `false`; `validationErrors = ["taskId is required", "mechanicId is required"]` |
| UT-W10 | `validate` — empty labour list (VR-4) | `new WorkLog("T-1001","M-07",FT-DESC,[],[])`, `validate()` | `false`; `validationErrors = ["at least one labour detail is required"]` |
| UT-W11 | `validate` — null labour element (VR-5) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1, null],[])`, `validate()` | `false`; `validationErrors = ["labour[1] must not be null"]` |
| UT-W12 | `validate` — blank labour activity (VR-6) | `new WorkLog("T-1001","M-07",FT-DESC,[new LabourDetail("LD-07","",1.0,40.00)],[])`, `validate()` | `false`; `validationErrors = ["labour[0].activity is required"]` |
| UT-W13 | `validate` — negative labour rate (VR-8) | `new WorkLog("T-1001","M-07",FT-DESC,[new LabourDetail("LD-08","Paint panel",1.0,-10.00)],[])`, `validate()` | `false`; `validationErrors = ["labour[0].rate must be >= 0"]` |
| UT-W14 | `validate` — zero part quantity (VR-9) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1],[FT-P0])`, `validate()` | `false`; `validationErrors = ["parts[0].quantity must be > 0"]` |
| UT-W15 | `validate` — negative part quantity (VR-9) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1],[FT-PNEG])`, `validate()` | `false`; `validationErrors = ["parts[0].quantity must be > 0"]` |
| UT-W16 | `validate` — blank partId (VR-9) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1],[new PartUsage("",1,10.00)])`, `validate()` | `false`; `validationErrors = ["parts[0].partId is required"]` |
| UT-W17 | `validate` — negative unit price (VR-9) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1],[new PartUsage("BP-221",1,-1.00)])`, `validate()` | `false`; `validationErrors = ["parts[0].unitPrice must be >= 0"]` |
| UT-W18 | `validate` — null part element (VR-9) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1],[null])`, `validate()` | `false`; `validationErrors = ["parts[0] must not be null"]` |
| UT-W19 | `validate` — empty parts list is valid (boundary, VR-10) | `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1],[])`, `validate()` | `true`; `validationErrors` empty |
| UT-W20 | `validate` — all errors accumulated in rule order | `new WorkLog("T-1001","M-07","",[FT-L0],[FT-P0])`, `validate()` | `false`; `validationErrors = ["description is required", "labour[0].hours must be > 0", "parts[0].quantity must be > 0"]` (exact order, no short-circuit) |
| UT-W21 | `getValidationErrors` — reflects latest validation, never duplicates | (a) valid log: `validate()` then `getValidationErrors()`; (b) log with `[FT-L0]`: `validate()` twice, read `getValidationErrors()` after each call | (a) empty list (unmodifiable); (b) after first call `["labour[0].hours must be > 0"]`; after second call still exactly one element with the same message |
| UT-W22 | `calculateLabourCost` — two labour details | `calculateLabourCost()` on log with `[FT-L1, FT-L2]` | `90.00` (60.00 + 30.00) |
| UT-W23 | `calculateLabourCost` — HALF_UP rounding | `calculateLabourCost()` on log with `[FT-LRND]` | `25.00` (0.75 × 33.33 = 24.9975 rounded half-up) |
| UT-W24 | `calculateLabourCost` — zero hours (boundary) | `calculateLabourCost()` on log with `[FT-L0]` | `0.00` |
| UT-W25 | `calculateLabourCost` — negative hours (invalid input) | `calculateLabourCost()` on log with `[FT-LNEG]` | `-40.00` (raw computed total; `validate()` returns `false`, see UT-W07) |
| UT-W26 | `calculateLabourCost` — zero rate (boundary) | `calculateLabourCost()` on log with `[FT-LFREE]` | `0.00` |
| UT-W27 | `calculateLabourCost` — repeatable and side-effect free | `calculateLabourCost()` called twice on log with `[FT-L1, FT-L2]` | Both calls return `90.00`; `labourHours` still `2.25`; `status` still `Draft`; `labourDetails` unchanged |
| UT-W28 | `submit` — legal transition `Draft` → `Submitted` | `submit()` on a valid new log (`status = Draft`) | `status = Submitted`; `logId`, `taskId`, `mechanicId`, `completedDate`, `description`, `labourDetails`, `labourHours`, `partsUsed`, `validationErrors` unchanged; method returns `void` |
| UT-W29 | `submit` — already submitted (illegal transition) | `submit()` called twice on the same log | Second call throws `IllegalStateException` with message `work log already submitted`; `status` remains `Submitted` |
| UT-W30 | `submit` — `Verified` state rejected | White-box: set `status = LogStatus.Verified` on a log, then call `submit()` | Throws `IllegalStateException` with message `work log already submitted`; `status` remains `Verified` |

### A.3.3 Class to test: `LabourDetail` (6 cases)

Covered attributes: `-detailId`, `-activity`, `-hours`, `-rate`. Covered methods: constructor, `getCost`.

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-L01 | Constructor — stores all attributes, `getCost` consistent | `new LabourDetail("LD-01","Replace brake pads",1.5,40.00)` then `getCost()` | `detailId = "LD-01"`; `activity = "Replace brake pads"`; `hours = 1.5`; `rate = 40.00`; `getCost() = 60.00` |
| UT-L02 | `getCost` — fractional hours | `new LabourDetail("LD-02","Bleed brake lines",0.75,40.00).getCost()` | `30.00` |
| UT-L03 | `getCost` — zero hours (boundary) | `new LabourDetail("LD-03","Final inspection",0.0,40.00).getCost()` | `0.00` |
| UT-L04 | `getCost` — negative hours (invalid input) | `new LabourDetail("LD-04","Weld exhaust",-1.0,40.00).getCost()` | `-40.00` (computed as hours × rate; rejected by `WorkLog.validate()`, UT-W07) |
| UT-L05 | `getCost` — HALF_UP rounding | `new LabourDetail("LD-05","Diagnose",0.75,33.33).getCost()` | `25.00` (24.9975 rounded) |
| UT-L06 | `getCost` — zero rate (boundary) | `new LabourDetail("LD-06","Warranty rework",0.5,0.00).getCost()` | `0.00` |

### A.3.4 Class to test: `WorkLogRepository` (12 cases)

Covered attribute: `-dbConnection`. Covered methods: constructor, `save`, `findByTaskId`.

Precondition for every case: fresh H2 database created with the `WorkshopDB` schema (A.2.4); `repo = new WorkLogRepository(FT-JDBC)`; a *submitted log fixture* is `new WorkLog("T-1001","M-07",FT-DESC,[FT-L1,FT-L2],[FT-P1,FT-P2])` with `submit()` called, i.e. `logId` `WL-nnnnnn`, `labourHours = 2.25`, `status = Submitted`.

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-R01 | Constructor — stores `dbConnection` attribute | `new WorkLogRepository(FT-JDBC)` | White-box: `repo.dbConnection` equals `FT-JDBC` |
| UT-R02 | `save` — new submitted log with labour and parts | `save(log)` on *submitted log fixture* | Returns `true`; `WorkLog` rows +1: `LogID = log.logId`, `TaskID "T-1001"`, `MechanicID "M-07"`, `CompletedDate = FT-TODAY`, `Description = FT-DESC`, `LabourHours = 2.25`, `Status = "Submitted"`; `LabourDetail` rows +2 with that `LogID` (`LD-01`, `Replace brake pads`, `1.5`, `40.00`; `LD-02`, `Bleed brake lines`, `0.75`, `40.00`); `PartUsage` rows +2 with that `LogID` (`BP-221`, `1`, `85.00`; `BF-010`, `2`, `12.50`) |
| UT-R03 | `save` — non-submitted (`Draft`) log | `save(log)` on a `Draft` log (constructor only, no `submit()`) | Returns `true`; `WorkLog` row stored with `Status = "Draft"`; labour/parts rows stored as in UT-R02 |
| UT-R04 | `save` — `null` log (defensive) | `save(null)` | Returns `false`; row counts unchanged; no exception |
| UT-R05 | `save` — duplicate `LogID` | `save(log)` on the same log instance twice | First call `true`; second call `false`; `WorkLog` row count remains 1 with the original column values; `LabourDetail` / `PartUsage` row counts unchanged (no duplicate, no overwrite) |
| UT-R06 | `save` — unreachable database | `new WorkLogRepository(FT-JDBC-BAD).save(log)` | Returns `false`; no exception; the good database remains unchanged (row counts 0) |
| UT-R07 | `save` — `Verified` status round-trip | White-box: set `log.status = LogStatus.Verified`, then `save(log)` | Returns `true`; `WorkLog.Status` column equals `"Verified"` |
| UT-R08 | `findByTaskId` — reconstructs the full `WorkLog` | Seed *submitted log fixture* with `save(log)`; then `findByTaskId("T-1001")` | Non-null `WorkLog`: `logId = log.logId`; `taskId "T-1001"`; `mechanicId "M-07"`; `completedDate = FT-TODAY`; `description = FT-DESC`; `labourDetails` size 2 (`LD-01` 1.5 h @ 40.00; `LD-02` 0.75 h @ 40.00); `labourHours = 2.25`; `partsUsed` size 2 (`BP-221` qty 1 @ 85.00; `BF-010` qty 2 @ 12.50); `status = Submitted` |
| UT-R09 | `findByTaskId` — unknown task | `findByTaskId("T-9999")` on seeded database | Returns `null`; no exception |
| UT-R10 | `findByTaskId` — returns only the requested task's data | Fresh database; seed log 1 for `T-1001` (labour `[FT-L1, FT-L2]`, parts `[FT-P1]`) and log 2 for `T-1002` (labour `[FT-L1]`, parts none); record their `logId` values `id1`, `id2`; call `findByTaskId("T-1001")` and `findByTaskId("T-1002")` | `T-1001` → `logId` = `id1`, 2 labour details `[LD-01, LD-02]`, 1 part row `[BP-221]`; `T-1002` → `logId` = `id2`, 1 labour detail `[LD-01]`, `partsUsed` empty; `id1 ≠ id2`; no rows mixed between tasks |
| UT-R11 | `findByTaskId` — unreachable database | `new WorkLogRepository(FT-JDBC-BAD).findByTaskId("T-1001")` | Returns `null`; no exception |
| UT-R12 | `findByTaskId` — boundary: single labour line, no parts | Seed a submitted log with description `"Reset engine management warning light"`, labour `[new LabourDetail("LD-01","Diagnostic scan and reset",0.25,44.00)]`, parts `[]`; then `findByTaskId("T-1001")` | Non-null `WorkLog`: `labourDetails` size 1 (0.25 h @ 44.00); `labourHours = 0.25`; `partsUsed` is an empty list (not `null`); `status = Submitted` |

### A.3.5 Class to test: `PartUsage` (6 cases)

Covered attributes: `-partId`, `-quantity`, `-unitPrice`. Covered methods: constructor, `getTotalPrice`.

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-P01 | Constructor — stores all attributes, `getTotalPrice` consistent | `new PartUsage("BP-221",1,85.00)` then `getTotalPrice()` | `partId = "BP-221"`; `quantity = 1`; `unitPrice = 85.00`; `getTotalPrice() = 85.00` |
| UT-P02 | `getTotalPrice` — quantity greater than 1 | `new PartUsage("BF-010",2,12.50).getTotalPrice()` | `25.00` |
| UT-P03 | `getTotalPrice` — zero quantity (boundary) | `new PartUsage("OL-999",0,9.99).getTotalPrice()` | `0.00` |
| UT-P04 | `getTotalPrice` — negative quantity (invalid input) | `new PartUsage("BP-221",-1,85.00).getTotalPrice()` | `-85.00` (computed as quantity × unitPrice; rejected by `WorkLog.validate()`, UT-W15) |
| UT-P05 | `getTotalPrice` — HALF_UP rounding | `new PartUsage("WS-003",3,0.335).getTotalPrice()` | `1.01` (3 × 0.335 = 1.005 rounded half-up) |
| UT-P06 | `getTotalPrice` — zero unit price (boundary) | `new PartUsage("LP-001",1,0.00).getTotalPrice()` | `0.00` |

### A.3.6 Enumeration to test: `LogStatus` (3 cases)

Covered literals: `Draft`, `Submitted`, `Verified`.

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-S01 | `values()` — all literals, declaration order | `LogStatus.values()` | Array `[Draft, Submitted, Verified]`; ordinals 0, 1, 2; names `"Draft"`, `"Submitted"`, `"Verified"` |
| UT-S02 | `valueOf` — valid literals | `valueOf("Draft")`, `valueOf("Submitted")`, `valueOf("Verified")` | `LogStatus.Draft`, `LogStatus.Submitted`, `LogStatus.Verified` respectively |
| UT-S03 | `valueOf` — unknown literal (boundary) | `valueOf("Completed")` | Throws `IllegalArgumentException` (no such constant: `"Completed"` is a repair-task status, not a work-log status) |

### A.3.7 Provided interface under contract test: `IRepairStatusAPI` (6 cases)

`IRepairStatusAPI` is an external provided interface (provider: `RepairStatusService`). In the controller tests the operations are represented by `statusMock` (Mockito); for `getStatusHistory`, which needs state across calls, the spec-derived fake `statusStub` of A.2.3 is used. Cases UT-I01–I03 verify the `updateRepairStatus(taskId, status, accessCode)` signature declared in Task 3(A) and Task 2(A), the arguments sent by `WorkLogController` and the handling of both possible responses. Cases UT-I04–I06 verify the contract of `getStatusHistory(taskId, accessCode)` (chronological history, empty history, rejected access) and its consistency with a completed `recordCompletedWork` flow.

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-I01 | `updateRepairStatus` — success response | `statusMock.updateRepairStatus("T-1001","Completed","AC-4471")` stubbed `true`; execute valid `recordCompletedWork` flow (UT-C02 data) | `statusMock.updateRepairStatus` invoked exactly once with `("T-1001","Completed","AC-4471")`; returns `true`; controller returns `WorkLog` with `status = Submitted` |
| UT-I02 | `updateRepairStatus` — failure response | `statusMock.updateRepairStatus("T-1001","Completed","AC-4471")` stubbed `false`; execute valid flow | Controller returns errorMessage `repairStatusUpdateFailed`; `statusMock.updateRepairStatus` ×1 with `("T-1001","Completed","AC-4471")`; `repoMock.save` ×1; no exception |
| UT-I03 | `updateRepairStatus` — not invoked when an earlier step fails | (a) access code invalid (UT-C03 data); (b) work log invalid (UT-C05 data) | In both (a) and (b): `statusMock.updateRepairStatus` never called (no partial status update) |
| UT-I04 | `getStatusHistory` — chronological history after a completed repair | `statusStub` seeded with `T-1001` history `[In Progress]`; controller built with `repoMock`, `statusStub`, `authStub`; execute valid `recordCompletedWork` flow (UT-C02 data); then `statusStub.getStatusHistory("T-1001","AC-4471")` | Returns exactly 2 `StatusEntry` items in chronological order (oldest first): `StatusEntry("In Progress", 09:00)` then `StatusEntry("Completed", <test time>)`; last entry `status = "Completed"`; returned list is unmodifiable; `statusStub.updateRepairStatus` was called ×1 with `("T-1001","Completed","AC-4471")` |
| UT-I05 | `getStatusHistory` — task without history | `statusStub.getStatusHistory("T-9999","AC-4471")` | Returns an empty list (not `null`); no exception; seeded histories of `T-1001` and `T-1002` unchanged |
| UT-I06 | `getStatusHistory` — rejected access code | (a) `getStatusHistory("T-1001","AC-0000")`; (b) `getStatusHistory("T-1001","AC-9001")` (expired); (c) `getStatusHistory("T-1001","AC-4471")` with request-context IP `10.0.0.99` | In (a), (b) and (c) returns an empty list (not `null`); no exception; the seeded history of `T-1001` is unchanged; the same call with context IP `192.168.10.24` still returns the 1 seeded entry |

### A.3.8 Provided interface under contract test: `IAuthentication` (9 cases)

`IAuthentication` is an external provided interface (provider: `Common-IdentityAuthService`). The cases verify the three operations declared in Task 3(A) — `login(userName, password, role): String`, `validateAccessCode(accessCode, ipAddress): boolean` and `logout(accessCode): boolean` — using the spec-derived fake `authStub` (A.2.3), whose behaviour implements the Task 2(A) contract (issue a code bound to user, role and IP; code expires; logout invalidates it). Cases UT-A01–A02 exercise the login → validate lifecycle; UT-A03–A06 verify the arguments sent by `WorkLogController` and the handling of both responses of `validateAccessCode`; UT-A07–A09 verify the `logout` lifecycle and that a logged-out code is rejected by the controller flow (no work log created, saved or status-updated).

| Test ID | Test case | Method and parameters | Expected output |
|---|---|---|---|
| UT-A01 | `login` — valid credentials issue an access code | `authStub.login("m07","Secret#1","mechanic")`; then `recordCompletedWork(...,"AC-4471")` with controller built with `repoMock`, `statusMock`, `authStub` | `login` returns `"AC-4471"`; `authStub.validateAccessCode("AC-4471", FT-IP)` returns `true`; controller returns `WorkLog` with `status = Submitted`; `repoMock.save` ×1 |
| UT-A02 | `login` — invalid credentials issue no access code | `authStub.login("m07","wrong","mechanic")`; then `recordCompletedWork(...,"AC-0000")` with controller built with `authStub` | `login` returns `null` (no access code issued); `validateAccessCode("AC-0000", FT-IP)` returns `false`; `recordCompletedWork` returns `accessDenied` errorMessage; `repoMock.save` never called |
| UT-A03 | `validateAccessCode` — valid code and IP | `authStub.validateAccessCode("AC-4471","192.168.10.24")`; valid `recordCompletedWork` flow with controller built with `authStub` | Returns `true`; controller proceeds: `repoMock.save` ×1; `statusMock.updateRepairStatus("T-1001","Completed","AC-4471")` ×1 |
| UT-A04 | `validateAccessCode` — never-issued code | `authStub.validateAccessCode("AC-0000","192.168.10.24")`; `recordCompletedWork(...,"AC-0000")` | Returns `false`; controller returns `accessDenied` errorMessage; `repoMock.save` never called |
| UT-A05 | `validateAccessCode` — expired code | `authStub.validateAccessCode("AC-9001","192.168.10.24")`; `recordCompletedWork(...,"AC-9001")` | Returns `false`; controller returns `accessDenied` errorMessage; `repoMock.save` never called |
| UT-A06 | `validateAccessCode` — IP address mismatch | Request-context IP = `"10.0.0.99"`; `authStub.validateAccessCode("AC-4471","10.0.0.99")`; `recordCompletedWork(...,"AC-4471")` | Returns `false`; controller returns `accessDenied` errorMessage; `repoMock.save` never called; `AC-4471` stays active for `192.168.10.24` (`validateAccessCode("AC-4471","192.168.10.24")` still `true`) |
| UT-A07 | `logout` — active code is invalidated | `authStub.logout("AC-4471")`; then `authStub.validateAccessCode("AC-4471", FT-IP)`; then `recordCompletedWork(...,"AC-4471")` with controller built with `authStub` | `logout` returns `true`; subsequent `validateAccessCode("AC-4471","192.168.10.24")` returns `false`; controller returns `accessDenied` errorMessage; `repoMock.save` never called; `statusMock.updateRepairStatus` never called |
| UT-A08 | `logout` — unknown or already revoked code (boundary) | (a) `authStub.logout("AC-0000")`; (b) `authStub.logout("AC-4471")` called twice; (c) `authStub.logout(null)` and `authStub.logout("")` | (a) `false`; (b) first call `true`, second call `false`; (c) `false`; no exception in any case; other seeded codes (`AC-7788`, `AC-9001`) are unaffected |
| UT-A09 | `logout` — affects only the given code | `authStub.logout("AC-4471")`; then `authStub.validateAccessCode("AC-4471", FT-IP)` and `authStub.validateAccessCode("AC-7788", FT-IP)` | `validateAccessCode` for `AC-4471` returns `false`; for `AC-7788` (active code of `m03`) still returns `true`; `logout("AC-7788")` then returns `true` |

## A.4 Coverage matrix (reverse check against the Task 3(A) class diagram)

### A.4.1 Methods

| Class / type | Method | Covered by |
|---|---|---|
| `WorkLogController` | `WorkLogController(...)` | UT-C01 |
| | `recordCompletedWork(...)` | UT-C02–C11, UT-A01–A09, UT-I01–I06 |
| | `getWorkLog(...)` | UT-C12–C14 |
| | `validateWorkLog(...)` | UT-C15–C17 |
| `WorkLog` | `WorkLog(...)` | UT-W01–W04 |
| | `validate()` | UT-W05–W20 |
| | `getValidationErrors()` | UT-W21 |
| | `calculateLabourCost()` | UT-W22–W27 |
| | `submit()` | UT-W28–W30 |
| `LabourDetail` | `LabourDetail(...)` | UT-L01 |
| | `getCost()` | UT-L01–L06, UT-W22–W26 |
| `WorkLogRepository` | `WorkLogRepository(...)` | UT-R01 |
| | `save(...)` | UT-R02–R07 |
| | `findByTaskId(...)` | UT-R08–R12 |
| `PartUsage` | `PartUsage(...)` | UT-P01 |
| | `getTotalPrice()` | UT-P01–P06 |
| `IRepairStatusAPI` | `updateRepairStatus(...)` | UT-I01–I03 |
| | `getStatusHistory(...)` | UT-I04–I06 |
| `IAuthentication` | `login(...)` | UT-A01, UT-A02 |
| | `validateAccessCode(...)` | UT-A03–A06, UT-C02–C04, UT-C12, UT-C14 |
| | `logout(...)` | UT-A07–A09 |

### A.4.2 Attributes and literals

| Class / type | Attribute / literal | Covered by |
|---|---|---|
| `WorkLogController` | `-workLogRepo` | UT-C01, UT-C02, UT-C10, UT-C12 |
| | `-statusClient` | UT-C01, UT-C02, UT-C11 |
| | `-authClient` | UT-C01, UT-C02, UT-C03, UT-C14 |
| `WorkLog` | `-logId` | UT-W01, UT-W02, UT-W28 |
| | `-taskId` | UT-W01, UT-W09 |
| | `-mechanicId` | UT-W01, UT-W09 |
| | `-completedDate` | UT-W01, UT-W28 |
| | `-description` | UT-W01, UT-W08 |
| | `-labourDetails` | UT-W01, UT-W04, UT-W27 |
| | `-labourHours` | UT-W01, UT-W04, UT-W27 |
| | `-partsUsed` | UT-W01, UT-W03, UT-W04, UT-W28 |
| | `-status` | UT-W01, UT-W27, UT-W28, UT-W29, UT-W30 |
| | `-validationErrors` | UT-W05, UT-W21 |
| `LabourDetail` | `-detailId` | UT-L01 |
| | `-activity` | UT-L01, UT-W12 |
| | `-hours` | UT-L01, UT-L03, UT-L04, UT-W07 |
| | `-rate` | UT-L01, UT-L05, UT-L06, UT-W13 |
| `WorkLogRepository` | `-dbConnection` | UT-R01, UT-R06, UT-R11 |
| `PartUsage` | `-partId` | UT-P01, UT-W16 |
| | `-quantity` | UT-P01, UT-P03, UT-P04, UT-W14, UT-W15 |
| | `-unitPrice` | UT-P01, UT-P05, UT-P06, UT-W17 |
| `LogStatus` | `Draft` | UT-S01, UT-S02, UT-W01, UT-W28 |
| | `Submitted` | UT-S01, UT-S02, UT-W28, UT-R02, UT-R08 |
| | `Verified` | UT-S01, UT-S02, UT-W30, UT-R07 |

UT-S01 covers the enumeration built-in `values()` and UT-S02/UT-S03 cover `valueOf(...)`; `LogStatus` declares no methods of its own in the Task 3(A) class diagram. UT-S03 additionally proves that a non-literal value (`"Completed"`) is rejected. **Coverage result:** 8 of 8 classes/types, 21 of 21 methods, 21 of 21 attributes and 3 of 3 enumeration literals of the Task 3(A) class diagram are targeted; 89 test cases in total (17 + 30 + 6 + 12 + 6 + 3 + 6 + 9).

## A.5 Consistency with the architectural design (Task 2(A))

| Architecture element | Detailed design element | Tests |
|---|---|---|
| `WorkLogService` provides `IWorkLogAPI.recordCompletedWork(taskId, mechanicId, description, labour, parts, accessCode)` | `WorkLogController.recordCompletedWork` | UT-C02–C11, UT-A01–A06 |
| `WorkLogService` provides `IWorkLogAPI.getWorkLog(taskId, accessCode)` | `WorkLogController.getWorkLog` | UT-C12–C14 |
| `WorkLogService` requires `IAuthentication.validateAccessCode(accessCode, ipAddress)` | `authClient` attribute; called before every secured operation | UT-A03–A06, UT-C02–C04, UT-C12, UT-C14 |
| `WorkLogService` requires `IRepairStatusAPI.updateRepairStatus(taskId, status, accessCode)` | `statusClient` attribute; called with `(taskId, "Completed", accessCode)` after a successful save | UT-I01–I03 |
| `WorkLogService` requires `IRepairStatusAPI.getStatusHistory(taskId, accessCode)` | `statusClient` required interface; declared in Task 3(A); contract test | UT-I04–I06 |
| `WorkLogService` requires `IAuthentication.login(...)` and `IAuthentication.logout(accessCode)` | `authClient` required interface; declared in Task 3(A); contract tests | UT-A01, UT-A02, UT-A07–A09 |
| `WorkLogService` persists to `WorkshopDB` (`WorkLog`, `LabourDetail`, `PartUsage`) | `WorkLogRepository.save` / `findByTaskId` | UT-R01–R12 |

---

# Part B — Task 4(B): System Test Plan (15 marks)

## B.1 Scope, basis and test environment

### B.1.1 Use case under test

The system test plan tests the **AutoCare-Workshop** subsystem on **UC-M4 Record Completed Work**, the same use case selected in Task 1(b). UC-M4 realises **FR-M-4** (updated in the 2026-09-27 announcement: mechanics log completed tasks and labour details), `<<include>>`s **UC-M5 Authenticate** (FR-M-5), and triggers repair-status update **FR-M-2** (`IRepairStatusAPI.updateRepairStatus(taskId, "Completed", accessCode)`).

| Basis | Reference |
|---|---|
| Requirement | Case study v1.1: FR-M-4 (Record Completed Work), FR-M-2, FR-M-5; announcement update for FR-M-4 |
| Use case | Task 1(a): `Task1a_UseCase_Workshop` — UC-M4 (includes UC-M5) |
| Activity model | Task 1(b): `Task1b_Activity_UC-M4` — swimlane activity diagram with object nodes/object flows |
| Architecture | Task 2(A): `Task2a_Component_Workshop` — `Workshop-UI`, `Workshop-APIGateway`, `WorkLogService`, `RepairStatusService`, `TaskService`, `PartsRequestService`; shared `Common-IdentityAuthService` / `NotificationService` / `AutoCare-MessageBroker` |
| Detailed design | Task 3(B): `Task3B_Sequence_WorkLogService` — messages, guard conditions, `alt` and `loop` frames |

### B.1.2 System under test and test environment

**System under test:** AutoCare-Workshop subsystem = `Workshop-UI` on the mechanic's device + `Workshop-APIGateway` + `WorkLogService` + `RepairStatusService` + `TaskService` + `PartsRequestService` + `WorkshopDB`, together with its calls to the shared services `Common-IdentityAuthService` (`IAuthentication`), `NotificationService` (`INotificationAPI`) and `AutoCare-MessageBroker` (`IMessageBroker`); `SchedulingService` (ServiceDesk) is the external consumer that assigns jobs through `TaskService.assignRepairTask` (`IWorkshopTaskAPI`).

**Environment:** test deployment of the AutoCare cloud services; `Workshop-UI` on a test device; test `WorkshopDB` seeded per B.2; `Common-IdentityAuthService` seeded with test accounts, terminal IP addresses and access codes; `NotificationService` test mailbox that records every `notify(...)` call; `ServiceDesk` notification inbox observed by the tester. The deployment supports fault injection for the failure paths: the `WorkshopDB` write service can be stopped and restarted (ST-06), and the repair-status update handler of `RepairStatusService` can be configured to return `statusUpdated = false` (ST-07).

### B.1.3 System-test fixtures (reset before every test case)

| Fixture | Content |
|---|---|
| `SFT-1` WorkshopDB seed | `RepairTask` row **T-1001**: BookingID `B-2041`, MechanicID `M-07`, DueDate `2026-12-28`, Status `In Progress`; `RepairTask` row **T-1002**: BookingID `B-2042`, MechanicID `M-03`, DueDate `2026-12-28`, Status `In Progress`; `WorkLog`, `LabourDetail`, `PartUsage`: **0 rows** for T-1001 and T-1002; status history: one entry per task (`In Progress`) |
| `SFT-2` Common-IdentityAuthService | Mechanic accounts `m07` (`M-07`) and `m03` (`M-03`); workshop terminal IP `192.168.10.24`; access code **`AC-4471`** issued to `M-07` from IP `192.168.10.24`, not expired; access code **`AC-9001`** issued to `M-07` from `192.168.10.24`, **expired**; **`AC-0000`** never issued |
| `SFT-3` NotificationService | online; records every `notify(recipientId, channel, message)` call; mailbox initially empty |
| `SFT-4` ServiceDesk inbox | initially contains **0** notifications for T-1001 / T-1002 |
| `SFT-5` Clock | test execution date, referred to as **today**; system-generated `WorkLog` IDs match `^WL-[0-9]{6}$`. In the expected outputs below, `WL-000001` denotes the first work-log ID generated after the reset; if the implementation keeps a persistent sequence, any ID matching the pattern is accepted provided it is identical in the UI confirmation, the `WorkLog.LogID` column and the notification message |
| `SFT-6` Isolation | each test case starts from a restored `SFT-1`..`SFT-4` (database rolled back / reset; test mailbox cleared; access codes optionally re-issued by a fresh `login`) |
| `SFT-7` Entry path | mechanic logs in on the workshop terminal `192.168.10.24` through UC-M5 (`IAuthentication.login`) and obtains an access code before opening UC-M4; login itself is tested under UC-M5, not repeated here |

## B.2 Scenarios derived from the Task 1(b) activity diagram

### B.2.1 Execution paths of the activity diagram

The activity diagram contains two decision nodes and the following control flows:

- **D1 `[Valid?]`** after *Validate access code*: `[No]` → *Display access denied* → activity final; `[Yes]` → *Display task details and required labour fields*.
- **D2 `[Valid?]`** after *Validate work log (hours > 0, all fields present)*: `[Yes]` → *Save work log to WorkshopDB*; `[No]` → *Show validation errors* → *Correct work log* → back to *Enter completed work, labour details and parts used*.
- **D3 `[Saved?]`** after *Save work log to WorkshopDB*: `[Yes]` → object node *Completion Record* → *Update repair status to Completed*; `[No]` → *Show persistence error (work log not saved)* → activity final.
- **D4 `[Updated?]`** after *Update repair status to Completed*: `[Yes]` → *Notify ServiceDesk of completion* → activity final; `[No]` → *Show repair-status error (log saved)* → activity final.

Independent execution paths through the two decision nodes:

| Path | Decisions taken | Execution path (activity nodes) |
|---|---|---|
| **P1** | D1 = No | Start → Open assigned repair task → Task ID → Validate access code → **Display access denied** → End |
| **P2** | D1 = Yes, D2 = Yes, D3 = Yes, D4 = Yes | Start → Open assigned repair task → Task ID → Validate access code → Display task details and required labour fields → Task Details → Enter completed work, labour details and parts used → Work Log → Validate work log → **Save work log to WorkshopDB** → Completion Record → Update repair status to Completed → Notify ServiceDesk of completion → End |
| **P3** | D1 = Yes, D2 = No → correct → D2 = Yes, D3 = Yes, D4 = Yes | Start → … → Validate access code → Display task details … → Enter completed work … → Work Log → **Show validation errors** → **Correct work log** → (loop back) Enter completed work … → Validate work log → Save work log to WorkshopDB → Completion Record → Update repair status to Completed → Notify ServiceDesk of completion → End |
| **P4** | D1 = Yes, D2 = Yes, D3 = No | Start → Open assigned repair task → Task ID → Validate access code → Display task details and required labour fields → Task Details → Enter completed work, labour details and parts used → Work Log → Validate work log → **Show persistence error (work log not saved)** → End |
| **P5** | D1 = Yes, D2 = Yes, D3 = Yes, D4 = No | Start → … → Validate work log → Save work log to WorkshopDB → Completion Record → **Show repair-status error (log saved)** → End |

Each path is one scenario: **S1 = P1**, **S2 = P2**, **S3 = P3**, **S4 = P4**, **S5 = P5**. Additional invalid submissions on P3 repeat the same loop (same scenario, not a new path). Seven test cases are derived: ST-01 and ST-02 exercise S1 with two different causes of access rejection; ST-03 and ST-04 exercise S2 with normal and boundary data (parts used / no parts used); ST-05 exercises S3; ST-06 exercises S4 (persistence failure); ST-07 exercises S5 (repair-status update failure).

### B.2.2 Scenario 1 — Access denied (path P1)

| Step | Mechanic | AutoCare-Workshop (system) |
|---|---|---|
| 1 | Open assigned repair task T-1001 (sends task ID and session access code) | |
| 2 | | Validate access code → invalid / expired / not bound to the calling IP address |
| 3 | | Display access denied; no task details or work-log form are shown |
| 4 | Dismiss message; use case ends (no work log recorded) | |

### B.2.3 Scenario 2 — Successful recording of completed work (path P2)

| Step | Mechanic | AutoCare-Workshop (system) |
|---|---|---|
| 1 | Open assigned repair task T-1001 | |
| 2 | | Validate access code → valid |
| 3 | | Display task details and required labour fields (produces Task Details) |
| 4 | Enter completed work, labour details and parts used (produces Work Log) | |
| 5 | | Validate work log (hours > 0, all fields present) → valid |
| 6 | | Save work log to WorkshopDB (produces Completion Record) |
| 7 | | Update repair status to Completed |
| 8 | | Notify ServiceDesk of completion |
| 9 | View confirmation showing the generated WorkLog ID and status Submitted | |

### B.2.4 Scenario 3 — Validation failure, correction and successful save (path P3)

| Step | Mechanic | AutoCare-Workshop (system) |
|---|---|---|
| 1 | Open assigned repair task T-1001 | |
| 2 | | Validate access code → valid |
| 3 | | Display task details and required labour fields (produces Task Details) |
| 4 | Enter completed work with zero labour hours (produces Work Log) | |
| 5 | | Validate work log → invalid; show validation errors |
| 6 | Correct the work log (labour hours = 1.5) and resubmit (produces corrected Work Log) | |
| 7 | | Validate work log → valid |
| 8 | | Save work log to WorkshopDB (produces Completion Record) |
| 9 | | Update repair status to Completed |
| 10 | | Notify ServiceDesk of completion |
| 11 | View confirmation showing the generated WorkLog ID and status Submitted | |

### B.2.5 Scenario 4 — Persistence failure while saving the work log (path P4)

| Step | Mechanic | AutoCare-Workshop (system) |
|---|---|---|
| 1 | Open assigned repair task T-1001 | |
| 2 | | Validate access code → valid |
| 3 | | Display task details and required labour fields (produces Task Details) |
| 4 | Enter completed work, labour details and parts used (produces Work Log) | |
| 5 | | Validate work log → valid |
| 6 | | Save work log to WorkshopDB → persistence fails; no Completion Record is produced |
| 7 | | Display persistence error; the work log remains unsaved; repair status is not updated and no notification is sent |
| 8 | Dismiss the error; use case ends (nothing recorded) | |

### B.2.6 Scenario 5 — Repair-status update failure after saving (path P5)

| Step | Mechanic | AutoCare-Workshop (system) |
|---|---|---|
| 1 | Open assigned repair task T-1001 | |
| 2 | | Validate access code → valid |
| 3 | | Display task details and required labour fields (produces Task Details) |
| 4 | Enter completed work, labour details and parts used (produces Work Log) | |
| 5 | | Validate work log → valid |
| 6 | | Save work log to WorkshopDB (produces Completion Record) |
| 7 | | Update repair status to Completed → update fails; display repair-status update error; the saved work log remains stored with status Submitted |
| 8 | Dismiss the error; use case ends (work log saved, task status unchanged) | |

## B.3 System test cases

Conventions used in the tables below:

- **Test Data** is split into *Input* (entered by the mechanic), *Stored data* (state of the system before the test, per `SFT-1`..`SFT-4`) and *Output* (the expected results to be observed).
- **Test Process** gives the actions a tester performs, the expected output after each action, and the explicit checks that decide pass/fail.
- Labour cost and parts total in the checks use the same rounding as Task 4(A) (half-up to 2 decimal places); the UI may display them as summary information.

### B.3.1 ST-01 — Record completed work with an invalid access code

**Scenario:** S1 (path P1). **Requirement trace:** FR-M-4, FR-M-5 (`<<include>>` UC-M5). **Design trace:** Task 3(B) `alt [accessCode invalid]` → `accessDenied`.

**Test Data**

| Category | Data |
|---|---|
| Input | Task selected: `T-1001`; session access code: `AC-0000` (never issued); no work-log data entered |
| Stored data | `SFT-1`: `RepairTask T-1001` assigned to `M-07`, status `In Progress`; 0 `WorkLog` / `LabourDetail` / `PartUsage` rows; `SFT-2`: `AC-0000` not issued, so `validateAccessCode("AC-0000","192.168.10.24")` = false; `SFT-3`/`SFT-4`: 0 notifications |
| Output | (a) UI message `Access denied: invalid or expired access code`; (b) no task details and no work-log form displayed; (c) `WorkLog` / `LabourDetail` / `PartUsage` rows for T-1001 remain 0; (d) `RepairTask T-1001` status remains `In Progress`; (e) 0 notifications in `NotificationService` and ServiceDesk inbox |

**Test Process**

| Step | Tester action | Expected output | Check |
|---|---|---|---|
| 1 | Set up test context per `SFT-1`..`SFT-4`; start `Workshop-UI`; session for `M-07` holds access code `AC-0000`; open UC-M4 | Workshop dashboard displayed for `M-07` | Dashboard loads; database contains the seed rows only |
| 2 | Select assigned task `T-1001` and invoke *Record completed work* | System validates the access code → false; access-denied message shown | (a) message `Access denied: invalid or expired access code` is visible; (b) no task-details panel and no work-log form are displayed; (c) no WorkLog ID is shown |
| 3 | Inspect `WorkshopDB` and notification records | No data written, no status change, no notification | `WorkLog` rows for T-1001 = 0; `LabourDetail` rows for T-1001 = 0; `PartUsage` rows = 0; `RepairTask T-1001.Status` = `In Progress`; status-history entries = 1 (seed); `NotificationService` mailbox = 0; ServiceDesk inbox = 0 |

### B.3.2 ST-02 — Record completed work from a different device IP (access code not bound to the calling IP)

**Scenario:** S1 (path P1). **Requirement trace:** FR-M-4, FR-M-5. **Design trace:** Task 3(B) `validateAccessCode(accessCode, clientIp)` returns false → `alt [accessCode invalid]` → `accessDenied`.

**Test Data**

| Category | Data |
|---|---|
| Input | Task selected: `T-1001`; access code: `AC-4471` (issued to `M-07` from IP `192.168.10.24`); request originates from device IP `10.0.0.99`; no work-log data entered |
| Stored data | `SFT-1` seed as in ST-01; `SFT-2`: `AC-4471` is bound to `192.168.10.24`, so `validateAccessCode("AC-4471","10.0.0.99")` = false; `SFT-3`/`SFT-4`: 0 notifications |
| Output | (a) UI message `Access denied: invalid or expired access code`; (b) no task details / work-log form displayed; (c) DB rows for T-1001 remain 0; (d) `RepairTask T-1001` status remains `In Progress`; (e) 0 notifications |

**Test Process**

| Step | Tester action | Expected output | Check |
|---|---|---|---|
| 1 | Set up test context per `SFT-1`..`SFT-4`; log `M-07` in on terminal `192.168.10.24` through UC-M5 | Login succeeds; access code `AC-4471` issued to `M-07` | Session on `192.168.10.24` holds `AC-4471` |
| 2 | From a second device with IP `10.0.0.99`, send the *Record completed work* request for `T-1001` carrying the captured session access code `AC-4471` (session replay from an unregistered device) | `Common-IdentityAuthService` rejects the request because the access code is not bound to the calling IP; UI shows access denied | (a) `validateAccessCode("AC-4471","10.0.0.99")` returns false (authentication audit log); (b) message `Access denied: invalid or expired access code` displayed; (c) no task details or work-log form displayed; (d) no WorkLog ID shown |
| 3 | Inspect `WorkshopDB` and notification records | No data written, no status change, no notification | `WorkLog` / `LabourDetail` / `PartUsage` rows for T-1001 = 0; `RepairTask T-1001.Status` = `In Progress`; status-history entries = 1 (seed); `NotificationService` mailbox = 0; ServiceDesk inbox = 0 |

### B.3.3 ST-03 — Record completed work with labour details and parts used (happy path)

**Scenario:** S2 (path P2). **Requirement trace:** FR-M-4, FR-M-2, FR-M-5. **Design trace:** Task 3(B) `alt [accessCode valid]` → `<<create>> WorkLog(...)` → `loop [for each LabourDetail] getCost()` (2 iterations) → `validate()` = true → `alt [valid = true]` → `submit()` → `save(log)` → `updateRepairStatus(taskId,"Completed","AC-4471")` → return `WorkLog(logId)`.

**Test Data**

| Category | Data |
|---|---|
| Input | Task: `T-1001`; access code: `AC-4471` from IP `192.168.10.24`; description: `Replaced front brake pads and bled brake lines`; labour detail 1: `LD-01`, activity `Replace brake pads`, hours `1.5`, rate `40.00` (cost 60.00); labour detail 2: `LD-02`, activity `Bleed brake lines`, hours `0.75`, rate `40.00` (cost 30.00); part 1: `BP-221`, quantity `1`, unit price `85.00` (total 85.00); part 2: `BF-010`, quantity `2`, unit price `12.50` (total 25.00) |
| Stored data | `SFT-1` seed (`RepairTask T-1001` assigned to `M-07`, `In Progress`; 0 work-log rows); `SFT-2`: `AC-4471` valid for `M-07` at `192.168.10.24`; `SFT-3`/`SFT-4`: 0 notifications |
| Output | **WorkshopDB.WorkLog** — 1 row: `LogID` = system-generated `WL-000001` (matches `^WL-[0-9]{6}$`), `TaskID T-1001`, `MechanicID M-07`, `CompletedDate` = today, `Description` = input text, `LabourHours 2.25`, `Status Submitted`. **WorkshopDB.LabourDetail** — 2 rows with that `LogID`: (`LD-01`, `Replace brake pads`, `1.5`, `40.00`) and (`LD-02`, `Bleed brake lines`, `0.75`, `40.00`); total labour cost `90.00`. **WorkshopDB.PartUsage** — 2 rows with that `LogID`: (`BP-221`, `1`, `85.00`) and (`BF-010`, `2`, `12.50`); total parts `110.00`. **RepairTask T-1001** — `Status Completed`; status history has 1 new entry with status `Completed`. **NotificationService** — 1 notification delivered to ServiceDesk referencing task `T-1001` and WorkLog `WL-000001`. **Workshop-UI** — confirmation showing WorkLog ID `WL-000001` and status `Submitted` |

**Test Process**

| Step | Tester action | Expected output | Check |
|---|---|---|---|
| 1 | Set up test context per `SFT-1`..`SFT-4`; log `M-07` in on `192.168.10.24` through UC-M5 | Login succeeds; access code `AC-4471` issued | Session active with `AC-4471` |
| 2 | Open assigned repair task `T-1001` (press *Record completed work*) | System validates the access code → valid; displays Task Details and the required labour fields | (a) no access-denied message; (b) Task Details show task `T-1001`, booking `B-2041`, mechanic `M-07`, status `In Progress`; (c) description, labour-detail and parts fields are visible and editable |
| 3 | Enter the description; add labour lines `LD-01` and `LD-02` with the input hours/rates; add parts `BP-221 ×1 @85.00` and `BF-010 ×2 @12.50`; submit the work log | System validates the work log → valid; creates and saves the work log with its labour details and parts; updates the repair status to `Completed`; notifies ServiceDesk; returns `WorkLog(logId)`; UI shows confirmation | (a) confirmation shows a WorkLog ID matching `^WL-[0-9]{6}$` (`WL-000001`) and status `Submitted`; (b) no validation or error message; (c) summary shows total labour hours `2.25`, labour cost `90.00` and parts total `110.00` |
| 4 | Query `WorkshopDB.WorkLog` for `T-1001` | One row with the values in *Output* | Row count = 1; `TaskID T-1001`; `MechanicID M-07`; `CompletedDate` = today; `Description` = input text; `LabourHours 2.25`; `Status Submitted`; `LogID` equals the ID shown in step 3 |
| 5 | Query `WorkshopDB.LabourDetail` and `WorkshopDB.PartUsage` for that `LogID` | Two labour rows and two part rows | `LabourDetail` rows = 2 (`LD-01 1.5 40.00`; `LD-02 0.75 40.00`); `PartUsage` rows = 2 (`BP-221 1 85.00`; `BF-010 2 12.50`); no extra rows for other tasks |
| 6 | Query `RepairTask T-1001` and its status history | Status `Completed`; one new history entry with status `Completed` after `In Progress` | `Status = Completed`; history contains `In Progress` then exactly one new `Completed` entry; `T-1002` untouched |
| 7 | Inspect the `NotificationService` log and the ServiceDesk inbox | One notification for `T-1001` referencing WorkLog `WL-000001` | Exactly 1 message; recipient is ServiceDesk (service-advisor channel); message contains `T-1001` and `WL-000001`; ServiceDesk inbox shows 1 item |
| 8 | Refresh/reopen the task view (or call `getWorkLog("T-1001")`) and re-count rows | Same single work log returned; no duplicate rows created by the refresh | `WorkLog` rows for T-1001 = 1; `LabourDetail` = 2; `PartUsage` = 2; returned `WorkLog` has `status Submitted` |

### B.3.4 ST-04 — Record completed work with no parts used (boundary of the happy path)

**Scenario:** S2 (path P2). **Requirement trace:** FR-M-4, FR-M-2, FR-M-5. **Design trace:** Task 3(B) `loop [for each LabourDetail]` executes once with `labour = [LD-01]`; parts list empty; `validate()` = true because parts are optional; remaining messages as in ST-03.

**Test Data**

| Category | Data |
|---|---|
| Input | Task: `T-1001`; access code: `AC-4471`; description: `Reset engine management warning light`; labour detail 1: `LD-01`, activity `Diagnostic scan and reset`, hours `0.25`, rate `44.00` (cost 11.00); parts used: none (empty list) |
| Stored data | `SFT-1` seed; `SFT-2`: `AC-4471` valid for `M-07` at `192.168.10.24`; `SFT-3`/`SFT-4`: 0 notifications |
| Output | **WorkshopDB.WorkLog** — 1 row: `LogID WL-000001`, `TaskID T-1001`, `MechanicID M-07`, `CompletedDate` = today, `Description` = input text, `LabourHours 0.25`, `Status Submitted`. **WorkshopDB.LabourDetail** — 1 row (`LD-01`, `Diagnostic scan and reset`, `0.25`, `44.00`); labour cost `11.00`. **WorkshopDB.PartUsage** — 0 rows for that `LogID`. **RepairTask T-1001** — `Status Completed`; 1 new history entry `Completed`. **NotificationService** — 1 notification referencing `T-1001` and `WL-000001`. **Workshop-UI** — confirmation showing WorkLog ID and `Submitted` |

**Test Process**

| Step | Tester action | Expected output | Check |
|---|---|---|---|
| 1 | Set up test context per `SFT-1`..`SFT-4`; log `M-07` in on `192.168.10.24`; open assigned task `T-1001` | Login and access validation succeed; Task Details and labour fields displayed | Task `T-1001`, `In Progress`; form displayed |
| 2 | Enter description; add one labour line (`LD-01`, `Diagnostic scan and reset`, `0.25`, `44.00`); leave parts empty; submit | Validation succeeds (no parts is valid); work log saved; repair status updated; ServiceDesk notified; confirmation shown | (a) confirmation shows WorkLog ID matching `^WL-[0-9]{6}$` (`WL-000001`) and `Submitted`; (b) no error message; (c) labour hours `0.25`, labour cost `11.00` |
| 3 | Query `WorkLog`, `LabourDetail`, `PartUsage` for `T-1001` | One `WorkLog` (`LabourHours 0.25`, `Status Submitted`); one `LabourDetail` (`LD-01 0.25 44.00`); zero `PartUsage` rows | `WorkLog` rows = 1; `LabourHours 0.25`; `Status Submitted`; `LabourDetail` = 1; `PartUsage` = 0; `LogID` matches confirmation |
| 4 | Query `RepairTask T-1001`; inspect notification log | `Status Completed`; 1 new history entry `Completed`; 1 notification for `T-1001` with the WorkLog ID | Status `Completed`; history new entry = 1; messages = 1, recipient ServiceDesk, contains `T-1001` and `WL-000001` |

### B.3.5 ST-05 — Validation failure, correction and successful save

**Scenario:** S3 (path P3). **Requirement trace:** FR-M-4, FR-M-2, FR-M-5. **Design trace:** Task 3(B) first `alt [valid = false]` → returns `ValidationResult(errors)` with `errors = ["labour[0].hours must be > 0"]`; after correction `alt [valid = true]` → `loop` (1 iteration, `getCost()` = 60.00) → `submit()` → `save(log)` → `updateRepairStatus("T-1001","Completed","AC-4471")` → return `WorkLog(logId)`.

**Test Data**

| Category | Data |
|---|---|
| Input — first submission | Task: `T-1001`; access code: `AC-4471`; description: `Replaced front brake pads`; labour detail 1: `LD-01`, activity `Replace brake pads`, hours `0.0`, rate `40.00`; parts used: none |
| Input — correction | Same fields; labour detail 1 hours changed to `1.5` (activity `Replace brake pads`, rate `40.00`; description unchanged) |
| Stored data | `SFT-1` seed (`RepairTask T-1001` assigned to `M-07`, `In Progress`; 0 work-log rows); `SFT-2`: `AC-4471` valid; `SFT-3`/`SFT-4`: 0 notifications |
| Output — first submission | (a) UI shows validation errors including `labour[0].hours must be > 0`; (b) no WorkLog ID / confirmation shown; (c) form stays open with the entered values retained; (d) `WorkLog` / `LabourDetail` / `PartUsage` rows for T-1001 remain 0; (e) `RepairTask T-1001` remains `In Progress`; (f) 0 notifications |
| Output — after correction | `WorkLog` 1 row: `LogID WL-000001`, `TaskID T-1001`, `MechanicID M-07`, `CompletedDate` = today, `Description Replaced front brake pads`, `LabourHours 1.5`, `Status Submitted`; `LabourDetail` 1 row (`LD-01`, `Replace brake pads`, `1.5`, `40.00`) cost `60.00`; `PartUsage` 0 rows; `RepairTask T-1001` `Status Completed` with 1 new history entry; 1 notification to ServiceDesk referencing `T-1001` and `WL-000001`; UI confirmation with WorkLog ID and `Submitted` |

**Test Process**

| Step | Tester action | Expected output | Check |
|---|---|---|---|
| 1 | Set up test context per `SFT-1`..`SFT-4`; log `M-07` in on `192.168.10.24`; open assigned task `T-1001` | Login and access validation succeed; Task Details and labour fields displayed | Task `T-1001`, `In Progress`; form displayed |
| 2 | Enter description `Replaced front brake pads`; add labour line `LD-01` with hours `0.0` and rate `40.00`; submit | System validates the work log → invalid; displays validation errors; does not save or update the task | (a) error list displayed containing `labour[0].hours must be > 0`; (b) no WorkLog ID or confirmation shown; (c) form remains open with description, activity, hours `0.0` and rate `40.00` retained and editable |
| 3 | Inspect `WorkshopDB` and notification records after the rejected submission | Nothing saved, no status change, no notification | `WorkLog` rows for T-1001 = 0; `LabourDetail` = 0; `PartUsage` = 0; `RepairTask T-1001.Status = In Progress`; history entries = 1 (seed); `NotificationService` mailbox = 0; ServiceDesk inbox = 0 |
| 4 | Correct the labour hours to `1.5` (keep activity, rate and description unchanged) and resubmit | System validates the work log → valid; saves the work log, labour detail and (the empty) parts list; updates repair status to `Completed`; notifies ServiceDesk; returns `WorkLog(logId)`; UI shows confirmation | (a) confirmation shows WorkLog ID matching `^WL-[0-9]{6}$` (`WL-000001`) and `Submitted`; (b) error messages cleared; (c) total labour hours `1.5`, labour cost `60.00` |
| 5 | Query `WorkshopDB.WorkLog`, `LabourDetail`, `PartUsage` for `T-1001` | Exactly one saved work log from the corrected submission | `WorkLog` rows = 1 with `LabourHours 1.5`, `Status Submitted`, `LogID` = confirmation ID; `LabourDetail` rows = 1 (`LD-01`, `Replace brake pads`, `1.5`, `40.00`); `PartUsage` rows = 0; no row left over from the failed attempt |
| 6 | Query `RepairTask T-1001`; inspect notification log | `Status Completed`; one new history entry `Completed`; one notification to ServiceDesk | Status `Completed`; history has exactly one new `Completed` entry; messages = 1 referencing `T-1001` and the WorkLog ID |

### B.3.6 ST-06 — Persistence failure while saving the work log

**Scenario:** S4 (path P4). **Requirement trace:** FR-M-4, FR-M-5. **Design trace:** Task 3(B) `save(log)` returns `saved = false`; `WorkLogController` returns errorMessage `workLogPersistenceFailed` (Task 4(A) BR-3, UT-C10, UT-R06) and does not call `updateRepairStatus`; Task 1(b) D3 `[Saved?]` = `[No]`.

**Test Data**

| Category | Data |
|---|---|
| Input | Task: `T-1001`; access code: `AC-4471` from IP `192.168.10.24`; description: `Replaced front brake pads`; labour detail 1: `LD-01`, activity `Replace brake pads`, hours `1.5`, rate `40.00` (cost 60.00); parts used: none |
| Stored data | `SFT-1` seed (`RepairTask T-1001` assigned to `M-07`, `In Progress`; 0 work-log rows); `SFT-2`: `AC-4471` valid for `M-07` at `192.168.10.24`; `SFT-3`/`SFT-4`: 0 notifications; **fault injection:** the `WorkshopDB` write service is stopped / write access revoked before step 2; read access remains available for the checks |
| Output | (a) UI error message containing `workLogPersistenceFailed`; (b) no WorkLog ID and no confirmation shown; (c) `WorkLog` / `LabourDetail` / `PartUsage` rows for `T-1001` remain 0; (d) `RepairTask T-1001` status remains `In Progress` and status history has 1 entry (seed); (e) 0 notifications in `NotificationService` and ServiceDesk inbox; (f) the entered form values are retained so the mechanic can retry in a new execution |

**Test Process**

| Step | Tester action | Expected output | Check |
|---|---|---|---|
| 1 | Set up test context per `SFT-1`..`SFT-4`; log `M-07` in on `192.168.10.24` through UC-M5; open assigned task `T-1001` | Login and access validation succeed; Task Details and labour fields displayed | Task `T-1001`, `In Progress`; form displayed |
| 2 | Apply the fault (stop `WorkshopDB` write service / revoke write access); enter description `Replaced front brake pads` and labour line `LD-01` (`1.5`, `40.00`); leave parts empty; submit | System validates the work log → valid; save fails; persistence error displayed; no status update and no notification | (a) message contains `workLogPersistenceFailed`; (b) no WorkLog ID or confirmation shown; (c) form remains open with the entered values; (d) no access-denied or validation error |
| 3 | Query `WorkshopDB` (read-only) and the notification records | Nothing persisted, no status change, no notification | `WorkLog` rows for T-1001 = 0; `LabourDetail` = 0; `PartUsage` = 0; `RepairTask T-1001.Status` = `In Progress`; history entries = 1; `NotificationService` mailbox = 0; ServiceDesk inbox = 0 |
| 4 | Clear the fault and close the error dialog | Use case instance ends; nothing recorded by this attempt | `WorkLog` rows for T-1001 = 0; `RepairTask T-1001.Status` = `In Progress`; no notification; a new UC-M4 execution with the fault cleared is covered by ST-03 |

### B.3.7 ST-07 — Repair-status update failure after the work log has been saved

**Scenario:** S5 (path P5). **Requirement trace:** FR-M-4, FR-M-2, FR-M-5. **Design trace:** Task 3(B) `save(log)` returns `saved = true`; `updateRepairStatus(taskId, "Completed", accessCode)` returns `statusUpdated = false`; `WorkLogController` returns errorMessage `repairStatusUpdateFailed` while the saved work log remains stored with status `Submitted` (Task 4(A) BR-4, UT-C11, UT-I02); Task 1(b) D4 `[Updated?]` = `[No]`.

**Test Data**

| Category | Data |
|---|---|
| Input | Task: `T-1001`; access code: `AC-4471` from IP `192.168.10.24`; description: `Replaced front brake pads`; labour detail 1: `LD-01`, activity `Replace brake pads`, hours `1.5`, rate `40.00`; parts used: none |
| Stored data | `SFT-1` seed; `SFT-2`: `AC-4471` valid for `M-07` at `192.168.10.24`; `SFT-3`/`SFT-4`: 0 notifications; **fault injection:** the repair-status update handler of `RepairStatusService` is configured to fail (returns `statusUpdated = false` / its status write is blocked) so that `IRepairStatusAPI.updateRepairStatus` returns `false` |
| Output | (a) UI error message containing `repairStatusUpdateFailed`; (b) no confirmation with a WorkLog ID shown; (c) `WorkLog` row saved: `LogID` = generated `WL-000001` (matches `^WL-[0-9]{6}$`), `TaskID T-1001`, `MechanicID M-07`, `CompletedDate` = today, `Description` = input text, `LabourHours 1.5`, `Status Submitted`; `LabourDetail` 1 row (`LD-01`, `Replace brake pads`, `1.5`, `40.00`); `PartUsage` 0 rows; (d) `RepairTask T-1001` status remains `In Progress`, history entries = 1 (seed); (e) 0 notifications in `NotificationService` and ServiceDesk inbox; (f) the saved work log is retrievable with `getWorkLog("T-1001","AC-4471")` and shows status `Submitted` |

**Test Process**

| Step | Tester action | Expected output | Check |
|---|---|---|---|
| 1 | Set up test context per `SFT-1`..`SFT-4`; log `M-07` in on `192.168.10.24` through UC-M5; open assigned task `T-1001` | Login and access validation succeed; Task Details and labour fields displayed | Task `T-1001`, `In Progress`; form displayed |
| 2 | Apply the fault (configure the repair-status update to fail); enter description `Replaced front brake pads` and labour line `LD-01` (`1.5`, `40.00`); leave parts empty; submit | System validates the work log → valid; saves the work log; repair-status update fails; error displayed; no notification | (a) message contains `repairStatusUpdateFailed`; (b) no WorkLog ID confirmation shown; (c) no access-denied or validation error |
| 3 | Query `WorkshopDB.WorkLog`, `LabourDetail`, `PartUsage` for `T-1001` | The work log has been saved even though the status update failed | `WorkLog` rows = 1: `TaskID T-1001`, `MechanicID M-07`, `LabourHours 1.5`, `Status Submitted`, `LogID` matches `^WL-[0-9]{6}$`; `LabourDetail` rows = 1 (`LD-01 1.5 40.00`); `PartUsage` rows = 0 |
| 4 | Query `RepairTask T-1001` and its status history; inspect the notification records | Task status unchanged; no history entry added; no notification sent | `RepairTask T-1001.Status` = `In Progress`; history entries = 1 (seed); `NotificationService` mailbox = 0; ServiceDesk inbox = 0 |
| 5 | Call `getWorkLog("T-1001","AC-4471")` / reopen the task view | The saved work log is retrievable and remains `Submitted`; no duplicate work log is created | Returned `WorkLog.logId` equals the stored `LogID`; `status = Submitted`; `WorkLog` rows still 1; `LabourDetail` still 1; no notification |
| 6 | Clear the fault and close the error dialog | Use case instance ends; the work log stays saved as `Submitted`; a new UC-M4 execution is needed to complete the status update | `WorkLog` row remains with `Status Submitted`; `RepairTask` still `In Progress`; no automatic retry recorded |

## B.4 Coverage mapping (reverse check against Task 1(b) and Task 3(B))

### B.4.1 Activity-diagram paths and nodes

| Path / activity element | Covered by |
|---|---|
| P1: D1 `[No]` — *Display access denied* | ST-01, ST-02 |
| P2: D1 `[Yes]`, D2 `[Yes]`, D3 `[Yes]`, D4 `[Yes]` — save, update status, notify | ST-03, ST-04 |
| P3: D1 `[Yes]`, D2 `[No]` → *Show validation errors* → *Correct work log* → loop → D2 `[Yes]`, D3 `[Yes]`, D4 `[Yes]` | ST-05 |
| P4: D1 `[Yes]`, D2 `[Yes]`, D3 `[No]` → *Show persistence error (work log not saved)* | ST-06 |
| P5: D1 `[Yes]`, D2 `[Yes]`, D3 `[Yes]`, D4 `[No]` → *Show repair-status error (log saved)* | ST-07 |
| *Open assigned repair task* → object node `Task ID` | ST-01 step 2, ST-02 step 2, ST-03 step 2, ST-04 step 1, ST-05 step 1 |
| *Validate access code* + D1 | ST-01, ST-02 (invalid/expired/IP mismatch); ST-03, ST-04, ST-05 (valid) |
| *Display task details and required labour fields* → object node `Task Details` | ST-03 step 2, ST-04 step 1, ST-05 step 1 |
| *Enter completed work, labour details and parts used* → object node `Work Log` | ST-03 step 3, ST-04 step 2, ST-05 steps 2 and 4 |
| *Validate work log (hours > 0, all fields present)* + D2 | ST-03, ST-04 (valid); ST-05 (invalid at step 2, valid at step 4) |
| *Show validation errors* | ST-05 step 2 |
| *Correct work log* (loop back to *Enter completed work…*) | ST-05 step 4 |
| *Save work log to WorkshopDB* → D3 `[Saved?]` + object node `Completion Record` | ST-03 steps 3–5, ST-04 step 3, ST-05 step 5 (D3 `[Yes]`); ST-06 step 2 (D3 `[No]`, no Completion Record produced) |
| *Show persistence error (work log not saved)* | ST-06 step 2 |
| *Update repair status to Completed* → D4 `[Updated?]` | ST-03 step 6, ST-04 step 4, ST-05 step 6 (D4 `[Yes]`); ST-07 step 2 (D4 `[No]`) |
| *Show repair-status error (log saved)* | ST-07 step 2 |
| *Notify ServiceDesk of completion* | ST-03 step 7, ST-04 step 4, ST-05 step 6 |
| Activity final after notification (confirmation of returned `WorkLog(logId)` to the user) | ST-03 step 3, ST-04 step 2, ST-05 step 4 |
| Activity final after a failure branch (error displayed, use case ends) | ST-06 step 4, ST-07 step 6 |

All five independent paths P1–P5 are covered; every decision, activity node and object node/object flow of the Task 1(b) activity diagram is exercised by at least one test case.

### B.4.2 Sequence-diagram elements (Task 3(B))

| Lifeline / message / frame | ST-01 | ST-02 | ST-03 | ST-04 | ST-05 | ST-06 | ST-07 |
|---|---|---|---|---|---|---|---|
| `:Workshop-UI → :WorkLogController recordCompletedWork(...)` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `:WorkLogController → :IAuthentication validateAccessCode(accessCode, clientIp)` | false | false (IP mismatch) | true | true | true | true | true |
| `alt [accessCode invalid]` → `accessDenied: errorMessage` | ✓ | ✓ | — | — | — | — | — |
| `alt [accessCode valid]` | — | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| `<<create>> WorkLog(taskId, mechanicId, description, labour, parts)` | — | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| `loop [for each LabourDetail] getCost()` | — | — | 2 iterations (60.00, 30.00) | 1 iteration (11.00) | 1 iteration (60.00) | 1 iteration (60.00) | 1 iteration (60.00) |
| `validate()` → `valid: boolean, errors` | — | — | true | true | false, then true | true | true |
| `alt [valid = false]` → `ValidationResult(errors)` | — | — | — | — | ✓ (`labour[0].hours must be > 0`) | — | — |
| `alt [valid = true]`: `submit()` → `status = Submitted` | — | — | ✓ | ✓ | ✓ (second submission) | ✓ | ✓ |
| `save(log: WorkLog)` → `saved: boolean` | — | — | true, 1 row saved | true, 1 row saved | true, 1 row saved | **false** → `workLogPersistenceFailed` | true, 1 row saved |
| `updateRepairStatus(taskId, "Completed", accessCode)` → `statusUpdated: boolean` | — | — | true, status `Completed` | true, status `Completed` | true, status `Completed` | not called | **false** → `repairStatusUpdateFailed`; task stays `In Progress` |
| return `WorkLog(logId)` to UI | — | — | ✓ (`WL-000001`) | ✓ (`WL-000001`) | ✓ (`WL-000001`) | — (`errorMessage`) | — (`errorMessage`) |

Every message and every frame of the Task 3(B) sequence diagram is exercised by at least one system test case, including both `alt` frames, the `loop` frame with more than one iteration (ST-03), and both boolean failure responses of the infrastructure calls (`saved = false` in ST-06, `statusUpdated = false` in ST-07).

### B.4.3 Requirements traceability

| Requirement | How it is tested |
|---|---|
| FR-M-4 Record Completed Work (incl. labour details; updated in the announcement) | ST-01..ST-07 — work log rejected when unauthorised/invalid, saved with labour details and parts when valid, and failure responses handled (`workLogPersistenceFailed` in ST-06, `repairStatusUpdateFailed` in ST-07) |
| FR-M-5 Authentication (`<<include>>` UC-M5) | ST-01 (never-issued code), ST-02 (code presented from another IP); login precondition in ST-03..ST-07 |
| FR-M-2 Update Repair Status (pending / in progress / completed) | ST-03 step 6, ST-04 step 4, ST-05 step 6 — status becomes `Completed`, history entry added, ServiceDesk notified; ST-07 step 4 — when the update fails the status remains `In Progress` and no notification is sent |
| FR-M-1 View Assigned Tasks (supporting) | ST-03..ST-07 — Task Details for the assigned task `T-1001` are displayed before the work-log form |

## B.5 Notes and assumptions

1. **Test data values** use IDs and numbers only; no personal data is required. `T-1001` is the only task used for positive tests; `T-1002` exists to verify that no data of another task/mechanic is read or changed.
2. **Access code lifecycle**: UC-M5 (login) is a prerequisite of UC-M4; ST-01/ST-02 test the rejection of an invalid or wrongly presented access code inside the UC-M4 flow, while ST-03..ST-05 start after a successful login.
3. **Fault injection for the failure paths**: the Task 1(b) activity diagram models two infrastructure-failure decisions — D3 `[Saved?]` and D4 `[Updated?]`. ST-06 exercises path P4 by making `WorkshopDB` unavailable for writes; ST-07 exercises path P5 by making the repair-status update fail. The expected responses (`workLogPersistenceFailed`, `repairStatusUpdateFailed`) and the post-failure states are identical to Task 4(A) rules BR-3/BR-4 and unit tests UT-C10, UT-C11, UT-R06 and UT-I02. In both cases the fault is cleared after the test and the database is restored from `SFT-1`.
4. **Multiple validation errors**: ST-05 uses one representative invalid field (labour hours = 0) to enter the `[No]` branch; other invalid inputs (blank description, missing labour line, zero part quantity) follow the same path and can be substituted in step 2 of ST-05 with the corresponding error message from Task 4(A) rule VR-1..VR-9.
5. **Reset and repeatability**: `SFT-6` guarantees that each test case starts from the same stored state, so the cases can be executed in any order and repeated after a failure.

