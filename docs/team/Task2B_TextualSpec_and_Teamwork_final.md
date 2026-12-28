# Task 2(B): Team Specification — Whole-System Architecture, Interface Contract C1–C12 and Naming Rules

**Group agreement (G-C4-3).** This document is the team's agreed specification for Task 2(B) and the binding interface contract for every member's own report. Sections 1–5 define the whole-system architecture, the component catalogue, the connectors C1–C12 and database ownership; Section 7 states the rules that every member's Task 2(a), Task 3 and Task 4 must follow. Where a member's report uses a different component, interface or operation name, the name in this document replaces it.

Group: G-C4-3 | CHC6173 Software Engineering | Students: 202318010302 (b, Workshop), 202318010316 (c, ServiceDesk), 202318010310 (a, Owner), 202318010408 (d, Inventory)

## 1. Architectural overview

AutoCare adopts the **microservices architectural style**. Each of the four subsystems (AutoCare-Owner, AutoCare-Workshop, AutoCare-ServiceDesk, AutoCare-Inventory) has a device-side user interface, a cloud-side API gateway and a set of single-purpose, independently deployable cloud microservices; every microservice owns its own data store. Requests travel over HTTPS/REST with JSON payloads. Each subsystem's gateway authenticates the caller with the shared `Common-IdentityAuthService` before routing the request, and each secured microservice re-validates the access code (bound to the caller's IP address) before executing a state-changing operation.

Three cloud components are common to the whole system and are **owned jointly by the team**, not by any single subsystem: `Common-IdentityAuthService` (provides `IAuthentication`), `NotificationService` (provides `INotificationAPI`) and `AutoCare-MessageBroker` (provides `IMessageBroker`). They appear once in the model and are not duplicated in any subsystem model.

Subsystems integrate through interface-based request/response connectors (C2–C11) and through event-based publish/subscribe (C12) on the message broker. The functional requirements are owned once: FR-M-2 and FR-M-4 belong to **AutoCare-Workshop** (`RepairStatusService` and `WorkLogService`); ServiceDesk's `WorkRecordService` is only a consumer that aggregates labour information from the Workshop work log to trigger payment and customer notification (FR-SA-3, FR-VO-4, FR-VO-5). No database is shared between subsystems.

### 1.1 Whole-system component model (Figure 1)

![Figure 1 — Whole-system component diagram of AutoCare (Group G-C4-3)](Task2B_Component_WholeSystem.png)

Figure 1 shows the integrated component model of AutoCare, arranged as four subsystem panels — AutoCare-Owner, AutoCare-ServiceDesk, AutoCare-Workshop and AutoCare-Inventory — and a shared band at the bottom. Each subsystem panel contains its device client (`Owner-UI`, `ServiceDesk-UI`, `Workshop-UI`, `Inventory-UI`), its cloud entry point (`Owner-APIGateway`, `SD-APIGateway`, `Workshop-APIGateway`, `Inventory-APIGateway`), the microservices of Section 2 and one database owned by that subsystem (`OwnerDB`, `ServiceDeskDB`, `WorkshopDB`, `InventoryDB`).

Cross-subsystem request/response connectors are drawn in ball-and-socket (lollipop) notation: a ball marks the interface provided by the component it sits on, and each solid line starts at the consuming component and ends at the provider's ball. The connectors drawn between panels are C2 `IBookingAPI` (`BookingRequestService` → `BookingService`), C3 `ISchedulingAPI` (`BookingRequestService` → `SchedulingService`), C5 `IPaymentAPI` (`WorkRecordService` → `PaymentService`), C6 `IWorkshopTaskAPI` (`SchedulingService` → `TaskService`), C8 `IWorkLogAPI` (`WorkRecordService` → `WorkLogService`), C10 `IPartsFulfilmentAPI` (`PartsRequestService` → `PartsRequestHandler`) and C11 `IStockAPI` (`SchedulingService` → `StockService`, routed above the Workshop column). Connectors used only inside one subsystem — C7 `IRepairStatusAPI`, C9 `IPartsRequest` and the `Workshop-UI` calls — are shown in that member's Task 2(a) component diagram and are specified in Section 3.

The shared band contains the three shared cloud components: `Common-IdentityAuthService` (provides `IAuthentication`, C1), `NotificationService` (provides `INotificationAPI`, C4) and `AutoCare-MessageBroker` (provides `IMessageBroker`, C12). A dashed arrow from each subsystem panel into the band records that its gateways and microservices depend on these shared interfaces; the three components appear once and are owned by the team, not by any single subsystem.

## 2. Component specification

| Subsystem / owner | Component | Function | Requirements |
|---|---|---|---|
| AutoCare-Owner | `Owner-UI`, `Owner-APIGateway` | Vehicle-owner client and authenticated entry point | FR-VO-1 ~ FR-VO-6 |
| AutoCare-Owner | `OwnerService` | Registration, login support and vehicle profile management | FR-VO-1, FR-VO-2, FR-VO-6 |
| AutoCare-Owner | `BookingRequestService` | Submits booking requests to ServiceDesk and queries slot and parts availability | FR-VO-3 |
| AutoCare-Owner | `TrackingService` | Subscribes to status events and displays real-time repair progress | FR-VO-4 |
| AutoCare-Owner | `PaymentService` | Secure online payment for services and parts; receives labour charges | FR-VO-5 |
| AutoCare-ServiceDesk | `ServiceDesk-UI`, `SD-APIGateway` | Service-advisor client and authenticated entry point | FR-SA-1 ~ FR-SA-5 |
| AutoCare-ServiceDesk | `BookingService` | Create, update and cancel appointments (provides `IBookingAPI`) | FR-SA-1 |
| AutoCare-ServiceDesk | `SchedulingService` | Slot and parts availability, mechanic assignment, daily schedule (provides `ISchedulingAPI`) | FR-SA-2, FR-SA-4 |
| AutoCare-ServiceDesk | `WorkRecordService` | Consumes repair-status and completion events, aggregates the labour summary, requests customer notification and posts the labour charge | supports FR-SA-3, FR-VO-4, FR-VO-5 |
| AutoCare-Workshop | `Workshop-UI`, `Workshop-APIGateway` | Mechanic dashboard and authenticated entry point | FR-M-1 ~ FR-M-5 |
| AutoCare-Workshop | `TaskService` | Exposes assigned tasks to mechanics and accepts task assignments from ServiceDesk (provides `IWorkshopTaskAPI`) | FR-M-1, FR-SA-2 |
| AutoCare-Workshop | `RepairStatusService` | Updates repair progress (pending / in progress / completed), keeps the status history (provides `IRepairStatusAPI`) | FR-M-2 |
| AutoCare-Workshop | `WorkLogService` | Records completed tasks and labour details, then sets the task status to Completed (provides `IWorkLogAPI`) | FR-M-4 |
| AutoCare-Workshop | `PartsRequestService` | Raises spare-parts requests and forwards them to Inventory (provides `IPartsRequest`) | FR-M-3 |
| AutoCare-Inventory | `Inventory-UI`, `Inventory-APIGateway` | Parts-supplier client and authenticated entry point | FR-PS-1 ~ FR-PS-5 |
| AutoCare-Inventory | `StockService` | Tracks and updates stock levels; answers parts-availability queries (provides `IStockAPI`) | FR-PS-1, FR-PS-3 |
| AutoCare-Inventory | `PartsRequestHandler` | Receives and fulfils parts requests from mechanics (provides `IPartsFulfilmentAPI`) | FR-PS-2 |
| AutoCare-Inventory | `SupplierOrderService` | Places and tracks orders to external suppliers | FR-PS-4 |
| Shared (team) | `Common-IdentityAuthService` | Single authentication service for all four user roles (provides `IAuthentication`) | FR-VO-6, FR-M-5, FR-SA-5, FR-PS-5 |
| Shared (team) | `NotificationService` | Single notification service for the whole system (provides `INotificationAPI`) | FR-SA-3, FR-VO-4 |
| Shared (team) | `AutoCare-MessageBroker` | Asynchronous event bus decoupling cross-subsystem status propagation (provides `IMessageBroker`) | FR-VO-4, FR-SA-3, FR-PS-3 |

## 3. Connector (interface) specification C1–C12

Every secured operation carries `accessCode: String` as its final request parameter; the access code is issued by `IAuthentication.login` and validated with `IAuthentication.validateAccessCode(accessCode, ipAddress)`. Owner and ServiceDesk operations are keyed by `bookingId`; Workshop operations are keyed by `taskId`. The mapping is created by `C6 assignRepairTask(bookingId, ...)`, whose `TaskAck` returns the generated `taskId`.

| ID | Interface | Provided by | Required by | Operations (request parameters -> response) | Function |
|---|---|---|---|---|---|
| C1 | `IAuthentication` | `Common-IdentityAuthService` | All four `*-APIGateway` components and every secured microservice | 1) `login(userName: String, password: String, role: String) -> accessCode: String or errorMessage`; 2) `validateAccessCode(accessCode: String, ipAddress: String) -> valid: boolean`; 3) `logout(accessCode: String) -> success: boolean` | Authenticate each user role, bind the access code to the caller's IP address and role, validate it before every secured operation and invalidate it on logout |
| C2 | `IBookingAPI` | `BookingService` (ServiceDesk) | `BookingRequestService` (Owner) | 1) `createBooking(req: BookingRequest, accessCode: String) -> BookingConfirmation (bookingId, slot) or errorMessage`; 2) `updateBooking(bookingId: String, upd: BookingUpdate, accessCode: String) -> BookingConfirmation`; 3) `cancelBooking(bookingId: String, reason: CancellationReason, accessCode: String) -> CancellationNotice`; 4) `getBooking(bookingId: String, accessCode: String) -> Booking` | Create, change, cancel and query service appointments (FR-VO-3, FR-SA-1) |
| C3 | `ISchedulingAPI` | `SchedulingService` (ServiceDesk) | `BookingRequestService` (Owner); `BookingService` (internal) | 1) `checkSlotAvailability(serviceType: String, date: String, time: String, parts: List<PartRef>, accessCode: String) -> SlotStatus`; 2) `getMechanicAvailability(serviceType: String, date: String, accessCode: String) -> List<Mechanic>`; 3) `assignTask(bookingId: String, mechanicId: String, slot: String, accessCode: String) -> TaskAck (taskId, success)`; 4) `updateDailySchedule(date: String, entry: ScheduleEntry, accessCode: String) -> Schedule` | Check workshop capacity and mechanic availability, assign a job to a mechanic through C6 and maintain the daily schedule (FR-SA-2, FR-SA-4) |
| C4 | `INotificationAPI` | `NotificationService` (shared) | `RepairStatusService` (Workshop); `WorkRecordService` and `SchedulingService` (ServiceDesk) | 1) `notify(recipientId: String, channel: String, message: String) -> delivered: boolean` | Deliver a notification to a recipient on a channel (e.g. `ADVISOR_DESK`, `OWNER_APP`); the same operation serves completion notices to ServiceDesk and customer updates (FR-SA-3, FR-VO-4) |
| C5 | `IPaymentAPI` | `PaymentService` (Owner) | `WorkRecordService` (ServiceDesk) | 1) `postLabourCharge(bookingId: String, summary: LabourSummary, accessCode: String) -> ChargeAck` | Pass the aggregated labour summary as a charge to the owner's payment service (FR-VO-5) |
| C6 | `IWorkshopTaskAPI` | `TaskService` (Workshop) | `SchedulingService` (ServiceDesk); `Workshop-UI` (Workshop) | 1) `assignRepairTask(bookingId: String, mechanicId: String, job: JobDetails, accessCode: String) -> TaskAck (taskId, success)`; 2) `viewAssignedTasks(mechanicId: String, accessCode: String) -> List<RepairTask>` | Accept a job assignment from ServiceDesk, create the repair task and expose assigned tasks to the mechanic (FR-M-1, FR-SA-2) |
| C7 | `IRepairStatusAPI` | `RepairStatusService` (Workshop) | `WorkLogService` (Workshop); `Workshop-UI` (Workshop) | 1) `updateRepairStatus(taskId: String, status: String, accessCode: String) -> statusUpdated: boolean, errorMessage`; 2) `getStatusHistory(taskId: String, accessCode: String) -> List<StatusEntry>` | Update repair progress (pending / in progress / completed) and return the status history; on success the service sends a notice to ServiceDesk (C4) and publishes `RepairStatusChanged` (C12) (FR-M-2) |
| C8 | `IWorkLogAPI` | `WorkLogService` (Workshop) | `Workshop-UI` (Workshop); `WorkRecordService` (ServiceDesk) | 1) `recordCompletedWork(taskId: String, mechanicId: String, description: String, labour: List<LabourDetail>, parts: List<PartUsage>, accessCode: String) -> WorkLog(logId) or ValidationResult(errors) or accessDenied or errorMessage`; 2) `getWorkLog(taskId: String, accessCode: String) -> WorkLog` | Record completed tasks and labour details in `WorkshopDB` (WorkLog, LabourDetail, PartUsage), then call C7 `updateRepairStatus(taskId, "Completed", accessCode)`; return the work log for a task (FR-M-4) |
| C9 | `IPartsRequest` | `PartsRequestService` (Workshop) | `Workshop-UI` (Workshop) | 1) `requestParts(taskId: String, mechanicId: String, partId: String, quantity: int, accessCode: String) -> requestId, requestStatus`; 2) `getRequestStatus(requestId: String, accessCode: String) -> status (pending / approved / fulfilled)` | Raise a spare-parts request for a repair task, forward it to Inventory through C10 and track its status (FR-M-3) |
| C10 | `IPartsFulfilmentAPI` | `PartsRequestHandler` (Inventory) | `PartsRequestService` (Workshop) | 1) `submitPartsRequest(requestId: String, taskId: String, mechanicId: String, partId: String, quantity: int, accessCode: String) -> RequestAck (requestId, requestStatus)`; 2) `getRequestStatus(requestId: String, accessCode: String) -> RequestStatus` | Receive and fulfil parts requests from mechanics; on fulfilment update stock through C11 and publish `StockUpdated` (C12) (FR-PS-2) |
| C11 | `IStockAPI` | `StockService` (Inventory) | `SchedulingService` (ServiceDesk); `PartsRequestHandler` (Inventory) | 1) `checkPartsAvailability(parts: List<PartRef>, date: String, accessCode: String) -> PartsStatus`; 2) `reserveParts(bookingId: String, parts: List<PartRef>, accessCode: String) -> ReserveAck`; 3) `updateStockLevels(transaction: StockTransaction, accessCode: String) -> StockStatus` | Answer parts-availability queries during scheduling and update stock levels after transactions (FR-PS-1, FR-PS-3, FR-SA-4) |
| C12 | `IMessageBroker` | `AutoCare-MessageBroker` (shared) | `RepairStatusService`, `BookingService`, `PaymentService`, `StockService` (publish); `WorkRecordService`, `TrackingService` (subscribe) | 1) `publish(topic: String, event: Event) -> acknowledged: boolean`; 2) `subscribe(topic: String, handler: EventHandler) -> subscriptionId: String` | Asynchronous event publication and subscription. Topics: `BookingConfirmed`, `BookingCancelled`, `RepairStatusChanged`, `StockUpdated`, `PaymentReceived` |

## 4. Consistency with the requirements definition

1. **Booking flow (FR-VO-3, FR-SA-1, FR-SA-2, FR-SA-4, FR-M-1):** the owner submits a booking request through C2 (`createBooking`); ServiceDesk checks slot and parts availability through C3 and C11 (`checkPartsAvailability`, `reserveParts`); `BookingService` publishes `BookingConfirmed` through C12; `SchedulingService` calls C3 `assignTask`, which calls C6 `assignRepairTask` on the Workshop `TaskService` and returns the generated `taskId`; the mechanic views the task through C6 `viewAssignedTasks`.
2. **Repair and completion flow (FR-M-2, FR-M-4, FR-SA-3, FR-VO-4, FR-VO-5):** the mechanic updates progress through C7 `updateRepairStatus`; `RepairStatusService` validates the access code (C1), sends a notice to ServiceDesk (C4) and publishes `RepairStatusChanged` (C12). When the mechanic records completed work through C8 `recordCompletedWork`, `WorkLogService` validates the access code (C1), saves the work log in `WorkshopDB` and calls C7 `updateRepairStatus(taskId, "Completed", accessCode)`. `WorkRecordService` (ServiceDesk) subscribes to `RepairStatusChanged`; when the status becomes Completed it reads the work log through C8 `getWorkLog`, aggregates the `LabourSummary`, posts the charge through C5 `postLabourCharge` and requests the customer update through C4 `notify`. `TrackingService` (Owner) subscribes to `RepairStatusChanged` and refreshes the owner's status view (FR-VO-4).
3. **Parts flow (FR-M-3, FR-PS-1 ~ FR-PS-4):** the mechanic raises a request through C9 `requestParts`; `PartsRequestService` forwards it through C10 `submitPartsRequest`; `PartsRequestHandler` fulfils it, updates stock through C11 `updateStockLevels` and publishes `StockUpdated` (C12); request status is queried through C9 and C10 `getRequestStatus`. `SchedulingService` uses C11 `checkPartsAvailability` and `reserveParts` during scheduling; `SupplierOrderService` handles external supplier orders (FR-PS-4).

## 5. Database ownership

| Database | Owner subsystem | Key tables and fields |
|---|---|---|
| OwnerDB | AutoCare-Owner | Owner(OwnerID, Name, Address, Email, Phone, Credentials); Vehicle(RegNo, OwnerID, Make, Model, Year); Booking(BookingID, OwnerID, RegNo, Date, Time, ServiceType); Payment(PaymentID, BookingID, Amount, Type, Details) |
| ServiceDeskDB | AutoCare-ServiceDesk | Schedule(Day, SlotTime, Capacity, BookedCount); Assignment(TaskID, BookingID, MechanicID, AssignedDate); WorkSummary(TaskID, BookingID, LabourHours, LabourCost, Status); Communication(MessageID, OwnerID, BookingID, Content, SentTime) |
| WorkshopDB | AutoCare-Workshop | RepairTask(TaskID, BookingID, MechanicID, DueDate, Status); RepairRecord(RecordID, TaskID, Diagnosis, Status); WorkLog(LogID, TaskID, MechanicID, CompletedDate, Description, LabourHours, Status); LabourDetail(DetailID, LogID, Activity, Hours, Rate); PartUsage(LogID, PartID, Quantity, UnitPrice); PartsRequest(RequestID, TaskID, MechanicID, PartID, Quantity, Status) |
| InventoryDB | AutoCare-Inventory | Part(PartID, Name, UnitPrice, StockLevel); SupplierOrder(OrderID, PartID, SupplierID, Quantity, Status, ExpectedDate) |

Each database is accessed only by the microservices of its own subsystem; cross-subsystem access is exclusively through the connectors C1–C12.

## 6. Team organisation, collaboration and contribution record

**Team organisation.** The team of four set up a shared GitHub repository for the coursework project (Task 0) and met regularly, at least weekly on a fixed day and time, with an agenda before each meeting and minutes after it recording attendance, progress since the previous meeting, actions to be taken and issues to be resolved; agendas and minutes were uploaded to the repository immediately. Each member owns exactly one subsystem: 202318010310 AutoCare-Owner, 202318010302 AutoCare-Workshop, 202318010316 AutoCare-ServiceDesk and 202318010408 AutoCare-Inventory. The three shared cloud components and the connector contract C1–C12 are the joint responsibility of the team; each subsystem's Task 2(a) design uses only the interfaces defined in Section 3, so the four subsystem models assemble into the whole-system model without duplicate or overlapping components.

**Individual contributions to the team part.**

| Student number | Subsystem owned | Contribution to Task 2(B) |
|---|---|---|
| 202318010302 | (b) AutoCare-Workshop | Defined the Workshop-side connectors C6, C7, C8 and C9 including the FR-M-4 work-log contract; assembled the integrated whole-system component model and the connector contract C1–C12; verified the consistency of the four subsystem models against the requirements definition |
| 202318010316 | (c) AutoCare-ServiceDesk | Defined the ServiceDesk-side connectors C2, C3, C5 (consumption) and the booking and scheduling flows in Section 4; defined the `WorkRecordService` aggregation and notification sequence (C4, C5, C8, C12) |
| 202318010310 | (a) AutoCare-Owner | Defined the owner-side contracts for C2, C3 and C5 (consumption) and the payment and tracking flows; reviewed the Owner components and interfaces in the integrated model |
| 202318010408 | (d) AutoCare-Inventory | Defined the stock and parts-fulfilment contracts C10 and C11 and the `StockUpdated` topic of C12; verified the parts flow in Section 4 and the Inventory components in the integrated model |

**Integration verification.** The connector contract C1–C12 was agreed by all four members at the team integration meeting; the agenda and minutes of that meeting are recorded in the group's GitHub repository (Task 0). Two conflicts in the earlier drafts were resolved at that meeting: duplicate authentication and notification components were eliminated by defining `Common-IdentityAuthService`, `NotificationService` and `AutoCare-MessageBroker` as shared team-owned components, and the ownership of FR-M-2 and FR-M-4 was settled by assigning them to the Workshop microservices and treating `WorkRecordService` as a consumer only.

**Note on assessment.** Students who made no contribution to the team part are not awarded team marks; the contributions above are recorded truthfully and are evidenced by the GitHub meeting minutes and commit history.

## 7. Naming and modelling rules for the subsystem models (binding on all members)

The whole-system model in Figure 1 is the integration of the four subsystem designs. So that the four Task 2(a) models, the Task 3 detailed designs and the Task 4 test plans assemble without renaming, every member applies the following rules in their own report. All names are written exactly as in Sections 2–5.

| Rule | Requirement for each member's report |
|---|---|
| R1 Components | Use only the components listed in Section 2. The device client and the cloud entry point of each subsystem are `Owner-UI` / `Owner-APIGateway`, `ServiceDesk-UI` / `SD-APIGateway`, `Workshop-UI` / `Workshop-APIGateway` and `Inventory-UI` / `Inventory-APIGateway`; no microservice outside the catalogue may be introduced in a subsystem model. |
| R2 Interfaces and operations | Use only the interfaces C1–C12 of Section 3, with their exact interface, operation and parameter names. An interface is never renamed, merged with another interface or given a different provider in a subsystem model. |
| R3 Keys and access code | Every secured operation ends with `accessCode: String`, issued by `IAuthentication.login` and checked with `validateAccessCode(accessCode, ipAddress)`. Owner and ServiceDesk operations are keyed by `bookingId`; Workshop operations are keyed by `taskId`; the mapping is created by C6 `assignRepairTask`, whose `TaskAck` returns the generated `taskId`. Workshop components never use `bookingId` as their key. |
| R4 Shared components | `Common-IdentityAuthService`, `NotificationService` and `AutoCare-MessageBroker` are owned by the team as a whole. In a Task 2(a) model they appear only as external required interfaces, and they are never selected for the Task 3 detailed design, because the component chosen for Task 3 must belong exclusively to the member's subsystem. |
| R5 Requirement ownership | FR-M-2 is realised by `RepairStatusService` and FR-M-4 by `WorkLogService`. `WorkRecordService` (ServiceDesk) is a consumer only and supports FR-SA-3, FR-VO-4 and FR-VO-5; no other subsystem implements FR-M-2 or FR-M-4. |
| R6 Data ownership | Each database in Section 5 is accessed only by the microservices of its own subsystem. Cross-subsystem access is exclusively through C1–C12; `bookingId` and `taskId` are the only identifiers passed between subsystems. |
| R7 Events | Only the topics listed in C12 are published (`BookingConfirmed`, `BookingCancelled`, `RepairStatusChanged`, `StockUpdated`, `PaymentReceived`), and each event carries the key of the entity it concerns (`bookingId` or `taskId`). |
| R8 Change control | Any change to a component name, an interface signature, a topic name or a table field must be agreed by all four members and recorded in the meeting minutes before it is used in any report. |
