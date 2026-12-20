# RoPA Management Platform — UX Case Study

**Role:** UI/UX Designer & Frontend Developer · **Team:** 3 members · **Result:** 1st Place, NETBAY Hackathon

This case study covers the user experience design of a platform that helps organizations keep their Records of Processing Activities (RoPA) up to date under Thailand's Personal Data Protection Act (PDPA). It focuses on my part of the project: turning the requirements into user flows and screens in Figma, and building the frontend.

[View the Figma file](https://www.figma.com/design/kAZI5uStT3UADRwwMJWMy4/RoPA-Platform-%E2%80%93-UI-Design?node-id=1-201) · [Source code](https://github.com/Neroadawat/ROPA-project)

---

## 1. Problem

Under the PDPA, an organization must keep a record of every activity that processes personal data. In practice, each department kept these records in its own Excel file. This led to three problems:

- **Scattered data:** records lived in separate files, so no one had a complete, current view.
- **No review step:** there was no structured way for the Data Protection Officer (DPO) to check and approve a record.
- **No traceability:** it was hard to tell who changed a record, when, and why.

## 2. Users

| User | Goal | Pain point today |
| --- | --- | --- |
| Department user | Record how the department uses personal data | Long, unfamiliar PDPA fields; existing data already sits in Excel |
| Data Protection Officer (DPO) | Review records and confirm they comply with the PDPA | No single queue of records waiting for review |
| Auditor / Viewer | Check that records are complete and changes are justified | No history of who changed what |
| Admin | Maintain users, departments and master data | Reference data is duplicated across files |

## 3. Requirements

Key user stories that guided the design:

1. As a **department user**, I want a guided form that splits a record into clear sections, so that I do not miss required PDPA fields.
2. As a **department user**, I want to import my existing Excel file and see which rows are valid before importing, so that I do not re-enter data by hand.
3. As a **department user**, I want the system to suggest a legal basis for an activity, so that I can choose the right PDPA section faster while keeping the final decision.
4. As a **DPO**, I want to approve a record, or reject it with a reason, so that the department knows exactly what to fix.
5. As an **auditor**, I want a log of every change with the person, action, time and reason, so that I can trace any record.
6. As an **admin**, I want to manage departments, controllers and processors in one place, so that every record uses the same reference data.

## 4. User flow

```mermaid
flowchart LR
A[Department user] --> B{How to add records?}
B -->|New record| C[8-section guided form]
B -->|Existing data| D[Excel import with validation preview]
C --> E[System suggests legal basis]
D --> E
E --> F[User confirms and submits]
F --> G{DPO review}
G -->|Approve| H[Approved record]
G -->|Reject with reason| I[Rejected record with reason]
H --> J[Audit log and version history]
I --> J
```

## 5. Design

### Guided 8-section record form
A PDPA record has many fields. The form splits it into eight labelled steps, with the current step highlighted and required fields marked, so users always know where they are and what is left.

![RoPA record form](images/01-ropa-record-form.png)

### Excel import with a validation preview
Departments already had their data in Excel. Before anything is saved, the import screen shows the total rows, valid rows and rows with errors, a summary per sheet, and a preview of each row, so users can fix problems first.

![Excel import](images/02-excel-import.png)

### AI suggestion log
Each legal-basis suggestion is logged with the user, activity, suggested basis, whether it was accepted, and the engine version. This keeps the suggestion transparent and leaves the decision with the user.

![AI suggestion logs](images/03-ai-suggestion-logs.png)

### From wireframe to mockup
Screens started as greyscale wireframes to agree on layout and content, then moved to high-fidelity mockups. In the audit log, colour-coded action labels (for example, delete in red and create in blue) make changes easy to scan.

![Audit log: wireframe (left) and mockup (right)](images/04-audit-log-wireframe-to-mockup.png)

## 6. Outcome

- The team won **1st Place at the NETBAY Hackathon** (Build a PDPA-ready RoPA System Competition).
- I presented the solution to the judging panel.
- The design covers the full flow: record creation, Excel import, legal-basis suggestion, DPO approval and audit history.

## 7. Credits

This was a team project. Workflow analysis (BPMN, Service Blueprint), backend services and automated testing were led by [@Neroadawat](https://github.com/Neroadawat). My contribution was the UI/UX design in Figma, the frontend in Next.js and TypeScript, and the presentation to the judges.
