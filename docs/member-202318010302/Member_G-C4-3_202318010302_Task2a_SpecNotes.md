# Task 2(A): Textual Specification — AutoCare-Workshop Subsystem

Group: G-C4-3 | Student: 202318010302 | CHC6173 Software Engineering

Component, interface and operation names follow the group interface contract C1–C12 in `TeamPart_G-C4-3` (Task 2(B)).

## Components (consistent with Task2a_Component_Workshop.drawio)

| Component | Description | Type | Required interfaces | Provided interfaces |
|---|---|---|---|---|
| Workshop-UI | Client application on the mechanic's device; displays assigned tasks and the repair-status, work-log and parts-request forms; sends every request to Workshop-APIGateway over HTTPS/REST | Component (device) | IWorkshopTaskAPI, IRepairStatusAPI, IWorkLogAPI, IPartsRequest | — |
| Workshop-APIGateway | Authenticated entry point of the subsystem: validates the access code with IAuthentication (login, validateAccessCode) and routes each request to the target microservice | Microservice (gateway) | IAuthentication, IWorkshopTaskAPI, IRepairStatusAPI, IWorkLogAPI, IPartsRequest | — |
| TaskService | Cloud microservice that retrieves the service and repair tasks assigned to a mechanic and accepts task assignments from ServiceDesk (FR-M-1) | Microservice | IAuthentication | IWorkshopTaskAPI |
| RepairStatusService | Cloud microservice that updates repair progress pending / in progress / completed, keeps the status history, notifies ServiceDesk and publishes RepairStatusChanged (FR-M-2) | Microservice | IAuthentication, INotificationAPI, IMessageBroker | IRepairStatusAPI |
| WorkLogService | Cloud microservice that records completed tasks and labour details and then sets the task status to Completed (FR-M-4); selected for Task 3 | Microservice | IAuthentication, IRepairStatusAPI | IWorkLogAPI |
| PartsRequestService | Cloud microservice that creates and tracks requests for spare parts and forwards them to Inventory (FR-M-3) | Microservice | IAuthentication, IPartsFulfilmentAPI | IPartsRequest |
| WorkshopDB | Cloud database storing repair tasks, repair records, work logs, labour details, parts used and parts requests (tables: RepairTask, RepairRecord, WorkLog, LabourDetail, PartUsage, PartsRequest) | Database | — | — |
| Common-IdentityAuthService | Shared cloud microservice owned jointly by the team (not owned by this subsystem); authenticates mechanics and issues and validates access codes (FR-M-5) | Microservice (shared) | — | IAuthentication |
| NotificationService | Shared cloud microservice owned jointly by the team; delivers notifications to ServiceDesk advisors and to other recipients | Microservice (shared) | — | INotificationAPI |
| AutoCare-MessageBroker | Shared cloud message broker; asynchronous publish/subscribe event bus | Microservice (shared) | — | IMessageBroker |
| SchedulingService (AutoCare-ServiceDesk) | External subsystem component that assigns service jobs to mechanics by calling TaskService (FR-SA-2) | External consumer | IWorkshopTaskAPI | — |
| PartsRequestHandler (AutoCare-Inventory) | External subsystem component that fulfils parts requests from mechanics (FR-PS-2) | Subsystem (external) | — | IPartsFulfilmentAPI |

## Interface specifications (provided by Workshop microservices)

| Interface | Provider | Operation | Request parameters | Response parameters | Function |
|---|---|---|---|---|---|
| IWorkshopTaskAPI | TaskService | assignRepairTask | bookingId, mechanicId, job: JobDetails, accessCode | taskId, success: boolean | Accept an assignment from SchedulingService, create the repair task and return its taskId (FR-M-1, FR-SA-2) |
| IWorkshopTaskAPI | TaskService | viewAssignedTasks | mechanicId, accessCode | List<RepairTask> or errorMessage | Return all service and repair tasks assigned to the mechanic (FR-M-1) |
| IRepairStatusAPI | RepairStatusService | updateRepairStatus | taskId, status, accessCode | statusUpdated: boolean, errorMessage | Update repair progress to pending / in progress / completed; notify ServiceDesk through INotificationAPI and publish RepairStatusChanged through IMessageBroker (FR-M-2) |
| IRepairStatusAPI | RepairStatusService | getStatusHistory | taskId, accessCode | List<StatusEntry> | Return the status history of a repair task |
| IWorkLogAPI | WorkLogService | recordCompletedWork | taskId, mechanicId, description, labour: List<LabourDetail>, parts: List<PartUsage>, accessCode | WorkLog(logId) if valid; ValidationResult(errors) if invalid; accessDenied if the access code is rejected; errorMessage if persistence or repair-status update fails | Log completed tasks and labour details (FR-M-4), then call IRepairStatusAPI.updateRepairStatus(taskId, "Completed", accessCode) |
| IWorkLogAPI | WorkLogService | getWorkLog | taskId, accessCode | WorkLog or errorMessage | Retrieve the completed work and labour details for a task |
| IPartsRequest | PartsRequestService | requestParts | taskId, mechanicId, partId, quantity, accessCode | requestId, requestStatus | Submit a request for spare parts needed for a repair and forward it to Inventory through IPartsFulfilmentAPI.submitPartsRequest (FR-M-3) |
| IPartsRequest | PartsRequestService | getRequestStatus | requestId, accessCode | status (pending / approved / fulfilled) | Track the fulfilment status of a parts request |

## Interfaces required from shared / external components

| Interface | Provider | Operation | Request parameters | Response parameters | Function |
|---|---|---|---|---|---|
| IAuthentication | Common-IdentityAuthService | login | userName, password, role="mechanic" | accessCode / errorMessage | Authenticate mechanic (FR-M-5) |
| IAuthentication | Common-IdentityAuthService | validateAccessCode | accessCode, ipAddress | valid: boolean | Verify the access code before every secured operation |
| IAuthentication | Common-IdentityAuthService | logout | accessCode | success: boolean | Invalidate the access code |
| INotificationAPI | NotificationService | notify | recipientId, channel, message | delivered: boolean | Notify ServiceDesk (service-advisor channel) when repair status changes or work is completed (FR-SA-3) |
| IMessageBroker | AutoCare-MessageBroker | publish | topic, event: Event | acknowledged: boolean | Publish RepairStatusChanged on the topic when the repair status is updated, for WorkRecordService (ServiceDesk) and TrackingService (Owner) |
| IWorkshopTaskAPI | TaskService | assignRepairTask | bookingId, mechanicId, job: JobDetails, accessCode | taskId, success: boolean | Consumed by SchedulingService (ServiceDesk) when a job is assigned to a mechanic (FR-SA-2) |
| IPartsFulfilmentAPI | PartsRequestHandler (Inventory) | submitPartsRequest | requestId, taskId, mechanicId, partId, quantity, accessCode | requestId, requestStatus | Forward a parts request to Inventory for fulfilment |
| IPartsFulfilmentAPI | PartsRequestHandler (Inventory) | getRequestStatus | requestId, accessCode | status (pending / approved / fulfilled) | Query Inventory for the fulfilment status of a request |

Consistency with Task 3(A): `WorkLogController` holds an `IAuthentication` client and an `IRepairStatusAPI` client. It calls `validateAccessCode(accessCode, clientIp)` before creating the work log, and calls `updateRepairStatus(taskId, "Completed", accessCode)` after the work log has been saved successfully. The Task 3(A) class diagram declares the complete operation set of both required interfaces as listed above — `IAuthentication.login`, `IAuthentication.validateAccessCode`, `IAuthentication.logout`, `IRepairStatusAPI.updateRepairStatus` and `IRepairStatusAPI.getStatusHistory` — and the Task 4(A) unit test plan covers all five, the last three as interface contract tests (UT-A07–A09, UT-I04–I06). `WorkLogRepository` persists the work log to `WorkshopDB.WorkLog`, its labour lines to `WorkshopDB.LabourDetail` and the parts used to `WorkshopDB.PartUsage`.

## Traceability to requirements

| Requirement | Realised by |
|---|---|
| FR-M-1 View Assigned Tasks | UC-M1; TaskService / IWorkshopTaskAPI |
| FR-M-2 Update Repair Status | UC-M2; RepairStatusService / IRepairStatusAPI |
| FR-M-3 Request Parts | UC-M3; PartsRequestService / IPartsRequest |
| FR-M-4 Record Completed Work (updated) | UC-M4; WorkLogService / IWorkLogAPI; WorkshopDB.WorkLog, LabourDetail & PartUsage |
| FR-M-5 Authentication | UC-M5; Common-IdentityAuthService / IAuthentication |
