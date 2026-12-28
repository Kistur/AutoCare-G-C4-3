# AutoCare — G-C4-3

CHC6173 Software Engineering coursework (Oxford Brookes University, Chengdu University of Technology).
Group **G-C4-3** — whole-system architecture, interface contract and subsystem designs for the
AutoCare multi-subsystem vehicle service and maintenance management platform.

## Team and subsystem ownership

| Student number | Subsystem | Scope |
|---|---|---|
| 202318010310 | (a) AutoCare-Owner | vehicle owners: register, book services, track repair status, make payments |
| 202318010302 | (b) AutoCare-Workshop | mechanics: diagnostics, repairs and service updates |
| 202318010316 | (c) AutoCare-ServiceDesk | service advisors: bookings, scheduling, work records and invoicing |
| 202318010408 | (d) AutoCare-Inventory | parts suppliers: spare parts, stock levels and orders |

Three cloud components are shared by the whole system and are owned **jointly by the team**, not by
any single subsystem:

| Shared component | Provided interface | Connector |
|---|---|---|
| `Common-IdentityAuthService` | `IAuthentication` | C1 |
| `NotificationService` | `INotificationAPI` | C4 |
| `AutoCare-MessageBroker` | `IMessageBroker` | C12 |

## Repository layout

```
├── docs/
│   ├── team/                       Task 2(B) team specification (binding group agreement)
│   │   ├── G-C4-3_Team_Specification.pdf   whole-system architecture, C1–C12 contract, rules R1–R8
│   │   ├── Task2B_TextualSpec_and_Teamwork_final.md   Markdown source of the same document
│   │   ├── Task2B_Component_WholeSystem.png           Figure 1 — whole-system component model
│   │   ├── TeamPart_G-C4-3.pdf                        Task 2(B) chapter submitted in the zip
│   │   ├── TeamPart_G-C4-3_TextualSpecification.md    Markdown source of TeamPart
│   │   └── Cover_G-C4-3.pdf                           group cover sheet
│   └── member-202318010302/        member report — AutoCare-Workshop (Tasks 1–4)
│       ├── Member_G-C4-3_202318010302.pdf
│       ├── Member_G-C4-3_202318010302_Task2a_SpecNotes.md   Task 2(a) component and interface notes
│       └── Member_G-C4-3_202318010302_Task4_TestPlan.md     Task 4 unit and system test plan
├── diagrams/                       all UML diagrams in three formats (.svg, .png, .drawio)
└── meetings/                       Task 0 meeting agendas and minutes (see meetings/README.md)
```

## Interface contract C1–C12

The contract below is the single naming source for every member's report: a component, interface or
operation name used in a subsystem model must be one of these, with the same signature.

| ID | Interface | Provided by | Required by |
|---|---|---|---|
| C1 | `IAuthentication` | `Common-IdentityAuthService` (shared) | the four `*-APIGateway` components and every secured microservice |
| C2 | `IBookingAPI` | `BookingService` (ServiceDesk) | `BookingRequestService` (Owner) |
| C3 | `ISchedulingAPI` | `SchedulingService` (ServiceDesk) | `BookingRequestService` (Owner); `BookingService` (internal) |
| C4 | `INotificationAPI` | `NotificationService` (shared) | `RepairStatusService` (Workshop); `WorkRecordService`, `SchedulingService` (ServiceDesk) |
| C5 | `IPaymentAPI` | `PaymentService` (Owner) | `WorkRecordService` (ServiceDesk) |
| C6 | `IWorkshopTaskAPI` | `TaskService` (Workshop) | `SchedulingService` (ServiceDesk); `Workshop-UI` |
| C7 | `IRepairStatusAPI` | `RepairStatusService` (Workshop) | `WorkLogService`, `Workshop-UI` |
| C8 | `IWorkLogAPI` | `WorkLogService` (Workshop) | `Workshop-UI`; `WorkRecordService` (ServiceDesk) |
| C9 | `IPartsRequest` | `PartsRequestService` (Workshop) | `Workshop-UI` |
| C10 | `IPartsFulfilmentAPI` | `PartsRequestHandler` (Inventory) | `PartsRequestService` (Workshop) |
| C11 | `IStockAPI` | `StockService` (Inventory) | `SchedulingService` (ServiceDesk); `PartsRequestHandler` (Inventory) |
| C12 | `IMessageBroker` | `AutoCare-MessageBroker` (shared) | publishers `RepairStatusService`, `BookingService`, `PaymentService`, `StockService`; subscribers `WorkRecordService`, `TrackingService` |

Full operation signatures, parameters and database ownership are given in
`docs/team/G-C4-3_Team_Specification.pdf` (Section 3) and the naming rules that every member must
apply are in Section 7 (R1–R8). Every secured operation takes `accessCode: String` as its last
parameter; AutoCare-Owner and AutoCare-ServiceDesk identify repairs by `bookingId`, AutoCare-Workshop
by `taskId` returned from `IWorkshopTaskAPI.assignRepairTask`.

## Diagrams

| File | Task | Content |
|---|---|---|
| `Task1a_UseCase_Workshop` | 1(a) | use-case diagram — AutoCare-Workshop |
| `Task1b_Activity_UC-M4` | 1(b) | activity diagram — UC-M4 Record Completed Work |
| `Task2a_Component_Workshop` | 2(a) | component diagram — AutoCare-Workshop subsystem |
| `Task2B_Component_WholeSystem` | 2(B) | component diagram — whole AutoCare system (integrated) |
| `Task3A_Class_WorkLogService` | 3(a) | class diagram — WorkLogService |
| `Task3B_Sequence_WorkLogService` | 3(b) | sequence diagram — WorkLogService, recordCompletedWork |

Each diagram is stored as `.svg` (vector), `.png` (raster) and `.drawio` (editable source, opens in
draw.io / diagrams.net).

## Meetings (Task 0)

The team meets weekly at a fixed day and time. An agenda is written before each meeting and a minute
is uploaded immediately after it, recording attendance, progress since the previous meeting, a list
of actions and open issues. Files are stored in `meetings/` as
`YYYY-MM-DD-agenda.md` and `YYYY-MM-DD-minutes.md`; see `meetings/README.md` for the template.

## Assessment deliverables

One zip per group, named `CHC6173_CW_G-C4-3.zip`, containing:

| File | Scope |
|---|---|
| `Cover_G-C4-3.pdf` | group cover sheet |
| `TeamPart_G-C4-3.pdf` | Task 2(B) whole-system architecture (team part) |
| `Member_G-C4-3_<student number>.pdf` ×4 | individual reports (Tasks 1–4) for 202318010302, 202318010310, 202318010316, 202318010408 |

All documents are A4, 11 pt Arial, single line spacing, 1-inch margins, with page numbers on every
page and no student names.
