# Contributing to the G-C4-3 repository

This repository is the shared workspace of the group. Every member commits the documents of the own
subsystem here. Please follow the conventions below so that the repository stays consistent.

## 1. Who can write

Only group members who have accepted the collaborator invitation can push. Ask 202318010302 to
invite your GitHub account (Settings → Collaborators on the repository, or send your username in the
group chat).

## 2. Where your files go

| Path | Content |
|---|---|
| `docs/member-<student number>/` | your member report PDF (Tasks 1–4), your Task 2(a) specification notes and your Task 4 test plan (Markdown) |
| `diagrams/` | your UML diagrams in three formats: `Task1a_UseCase_<Subsystem>.{svg,png,drawio}`, `Task1b_Activity_...`, `Task2a_Component_<Subsystem>`, `Task3A_Class_<Service>`, `Task3B_Sequence_<Service>` |
| `docs/team/` | team documents (cover sheet, Task 2(B) team part, team specification) — maintained by the team, do not delete or rename |
| `meetings/` | meeting agendas and minutes — written by the chair of each meeting |

`<Subsystem>` is one of `Owner`, `ServiceDesk`, `Workshop`, `Inventory`.

Do **not** delete, rename or edit another member's files. Do **not** force-push. Do **not** rewrite
history.

## 3. Workflow with Git (recommended)

```bash
git clone https://github.com/Kistur/AutoCare-G-C4-3.git
cd AutoCare-G-C4-3

# before every push: get the latest version
git pull --rebase origin main

# copy your files into docs/member-<student number>/ and diagrams/

git add .
git commit -m "Add AutoCare-Owner member report (Tasks 1-4) and diagrams"
git push origin main
```

If the push is rejected because the remote has new commits, run `git pull --rebase origin main` and
push again. Commit with your own GitHub account so that the history records who contributed what.

## 4. Workflow without Git (web upload)

1. Accept the collaborator invitation in your e-mail or on GitHub.
2. Open the repository, click **Add file → Create new file**, type
   `docs/member-<student number>/README.md` in the file name box, write one line
   (`Member report of <student number>`) and click **Commit changes**. This creates your folder.
3. Open that folder, click **Add file → Upload files**, drag your PDF and Markdown files, and click
   **Commit changes**.
4. For diagrams, open `diagrams/`, click **Add file → Upload files** and upload your files.

## 5. Naming must follow the team interface contract

Before you rename anything inside a report or a diagram, check `docs/team/G-C4-3_Team_Specification.pdf`:

- components only from Section 2 (Section 7 rule R1);
- interfaces and operations only from the contract C1–C12 (rule R2), with exactly the provider listed there;
- `accessCode` is the last parameter of every secured operation; Owner and ServiceDesk use `bookingId`,
  Workshop uses `taskId` (rule R3);
- FR-M-2 belongs to `RepairStatusService`, FR-M-4 belongs to `WorkLogService`, `WorkRecordService` is a
  consumer only (rule R5);
- the shared components `Common-IdentityAuthService`, `NotificationService` and `AutoCare-MessageBroker`
  are owned by the team and are not selected as the Task 3 component (rule R4).

If a name in your report differs from the contract, the name in the contract replaces it. If you
believe the contract itself should change, raise it in the group chat; a change is valid only after
all four members agree and the decision is minuted.

## 6. Meeting records

The chair writes the agenda before the meeting (`meetings/YYYY-MM-DD-agenda.md`) and the minutes
immediately after it (`meetings/YYYY-MM-DD-minutes.md`), using the templates in `meetings/README.md`.
