# 🛠️ Software Engineering

Laboratory practicals, Software Requirements Specification (SRS) deliverables, UML/system modeling diagrams, testing exercises, and previous exam papers for the **Software Engineering** coursework.

---

## 🛠 Concepts & Tools Covered

* **Requirements Engineering & Agile Planning:** Problem definition, SRS documentation, functional & non-functional requirements, epics, user stories (`US-xx`), MoSCoW prioritization, product backlog, Given–When–Then acceptance criteria, and Planning Poker estimation.
* **UI/UX & System Modeling:** Screen wireframes and element specifications (**Figma**, **Bootstrap**), along with Use Case, Activity, Sequence, State, Class, Level 0–2 Data Flow (DFD), and ER diagrams (**draw.io** / **Lucidchart**).
* **Software Testing & QA:** White-box testing (Control Flow Graphs, Cyclomatic Complexity `V(G) = E - N + 2`, independent paths in C & Java) and Black-box testing (Equivalence Partitioning, Boundary Value Analysis, test suites, defect reports, Requirement Traceability Matrix).
* **Agile Management & API Tooling:** Scrum project tracking, sprints, and burndown charts (**Jira Software**), plus API collections, tests, mock servers, and documentation (**Postman**).

---

## 📁 Repository Structure

```text
software-engineering/
├── README.md                                          # Course overview, structure & 15-lab roadmap
├── .gitignore                                         # Excludes Office lock files, build outputs & OS files
│
├── Lab/                                               # Course project practicals (Gym Management System)
│   ├── Lab-01/                                        # Project definition, 50 features, 27 user stories & SRS draft
│   └── Lab-02/                                        # User stories, epics & prioritized product backlog
│
├── Paper/                                             # Previous exam question papers
│   ├── 2301CS405_273_Question_Paper.pdf               # Sem-5 | Winter-2024
│   ├── 2301CS405_3095_Question_Paper.pdf              # Sem-4/5 | Summer-2025
│   ├── 2301CS405_3464_Question_Paper.pdf              # Sem-4/5 | Winter-2025
│   └── 2301CS405_4220_5058140_Question_Paper.pdf      # Sem-4 | Summer-2026
│
├── PDF/                                               # Official laboratory manual
│   └── Lab Manual.pdf                                 # Labs 01–15 syllabus & exercises
│
└── PPT/                                               # Lecture presentations (Units 1–5)
    ├── Ch-1.pptx                                      # Unit 1: Software Development Process (62 slides)
    ├── Ch-2.pptx                                      # Unit 2: Agile Development (78 slides)
    ├── Ch-3.pptx                                      # Unit 3: Software Analysis & Design (77 slides)
    ├── Ch-4.pptx                                      # Unit 4: Coding, Testing & Quality Management (77 slides)
    └── Ch-5.pptx                                      # Unit 5: Project & Configuration Management (70 slides)
```

### Quick Links

* [`Lab/`](Lab/) — Practical lab submissions and project documentation:
  * [`Lab-01/`](Lab/Lab-01/) — [`Gym Management System 50 Website Points.pdf`](Lab/Lab-01/Gym%20Management%20System%2050%20Website%20Points.pdf), [`1. Gym Members (Customer App).txt`](Lab/Lab-01/1.%20Gym%20Members%20(Customer%20App).txt), and [`17122026010921PM.docx`](Lab/Lab-01/17122026010921PM.docx).
  * [`Lab-02/`](Lab/Lab-02/) — [`README.md`](Lab/Lab-02/README.md) (Epics, User Stories & Product Backlog tracker).
* [`Paper/`](Paper/) — Previous exam question papers (`2301CS405`):
  * [`Winter-2024 (Sem-5)`](Paper/2301CS405_273_Question_Paper.pdf) · [`Summer-2025 (Sem-4/5)`](Paper/2301CS405_3095_Question_Paper.pdf) · [`Winter-2025 (Sem-4/5)`](Paper/2301CS405_3464_Question_Paper.pdf) · [`Summer-2026 (Sem-4)`](Paper/2301CS405_4220_5058140_Question_Paper.pdf)
* [`PDF/`](PDF/) — Official lab manual ([`Lab Manual.pdf`](PDF/Lab%20Manual.pdf)).
* [`PPT/`](PPT/) — Chapter presentations (`364` slides total):
  * [`Ch-1.pptx`](PPT/Ch-1.pptx) · [`Ch-2.pptx`](PPT/Ch-2.pptx) · [`Ch-3.pptx`](PPT/Ch-3.pptx) · [`Ch-4.pptx`](PPT/Ch-4.pptx) · [`Ch-5.pptx`](PPT/Ch-5.pptx)

---

## 📖 Chapter Overview (`PPT/`)

| Chapter | Unit Title | Slides | Key Topics Covered |
| :---: | :--- | :---: | :--- |
| [**Ch-1**](PPT/Ch-1.pptx) | Software Development Process | 62 | Software characteristics & application domains, SE layered approach, process framework (`CPMCD`) & umbrella activities, software myths, SDLC models (Waterfall, Incremental, Prototyping, Spiral, RAD, Component-Based) & comparison |
| [**Ch-2**](PPT/Ch-2.pptx) | Agile Development | 78 | Agility, Agile Manifesto & 12 principles, XP, ASD, DSDM, FDD, Traditional vs. Agile, Scrum roles, Planning Poker & T-Shirt sizing, Scrum & Sprint phases, Product/Sprint Backlog, velocity & burn-down chart |
| [**Ch-3**](PPT/Ch-3.pptx) | Software Analysis & Design | 77 | Requirement Engineering tasks, functional vs. non-functional requirements, elicitation, QFD, analysis models, Good SRS characteristics & template, design concepts, FURPS attributes, architectural styles, component-level design, cohesion & coupling, UI golden rules & WebApp design pyramid |
| [**Ch-4**](PPT/Ch-4.pptx) | Software Coding, Testing & Quality Management | 77 | Coding standards & guidelines, code review (walkthrough & inspection), documentation, verification vs. validation, testing strategies (Unit, Integration, Regression, Smoke, Alpha/Beta, System, Acceptance), Black-Box (EP, BVA), White-Box (statement, branch, path), OO & WebApp testing, FTR, SQA vs. SQC, reliability (`MTBF`), ISO 9001, Six Sigma & CMM |
| [**Ch-5**](PPT/Ch-5.pptx) | Project Management & Configuration Management | 70 | W5HH principle, process/project/product metrics, LOC, Function Point Analysis (FPA), Use Case Points (UCP), estimation & COCOMO models (Basic, Intermediate, Complete), scheduling (PERT/CPM, Gantt), risk strategies & RMMM/RIS, maintenance types, re-engineering (reverse & forward), SCM process (change control, version control, audits, status reporting) |

---

## 🏋️ Course Project — Gym Management System

The semester practicals center on designing and documenting a **Gym Management System** covering **50 planned website/system points** and **27 initial user stories (`US-01` – `US-27`)** across key user roles:

* **Gym Members (Customer App):** Registration, digital waivers, plan selection & online payments, QR check-in, class schedules & booking, attendance, workout/diet plans, and progress tracking.
* **Trainers & Coaches:** Daily session calendars, booked member lists, attendance marking, workout & diet plan creation, session rescheduling, and member feedback.
* **Front Desk & Receptionists:** Member lookup, QR/manual check-ins, walk-in inquiry & free-trial tracking, locker assignment, and POS/product sales.
* **Gym Owners, Managers & Staff:** Membership plan configuration, recurring timetables, staff & equipment management, financial/revenue dashboards, automated renewal reminders, and maintenance reporting.

---

## 📚 Lab Index & Roadmap

| Lab | Topic | Key Tools / Deliverables | Status |
| :---: | :--- | :--- | :---: |
| **01** | Project Definition & Basic Analysis | Project Title, Abstract, Intro, Existing Systems, Features ([`Lab-01/`](Lab/Lab-01/)) | 🟡 In Progress |
| **02** | User Stories & Product Backlog | Epics, `US-xx` Stories, MoSCoW Priority, Product Backlog ([`Lab-02/`](Lab/Lab-02/)) | 🟡 In Progress |
| **03** | Screen Design & Element Descriptions | Wireframes, Validation Rules & Element Tables (Figma, Bootstrap) | ⚪ Planned |
| **04** | Use Case Diagram | Actors, System Boundary, `«include»`/`«extend»` (draw.io) | ⚪ Planned |
| **05** | Activity Diagrams | Core Workflow Diagrams (minimum 3, draw.io) | ⚪ Planned |
| **06** | Sequence & State Diagrams | Lifelines/Messages & Object State Transitions (draw.io) | ⚪ Planned |
| **07** | Class Diagram | Classes, Visibility, Multiplicity & Relationships (draw.io) | ⚪ Planned |
| **08** | Data Flow Diagrams (DFD) | Level 0 Context, Level 1 & Level 2 DFDs (draw.io / Lucidchart) | ⚪ Planned |
| **09** | ER Diagram & Database Design | ER Model & Relational Table Specifications (draw.io) | ⚪ Planned |
| **10** | Acceptance Criteria & Estimation | Given–When–Then Criteria & Planning Poker Story Points | ⚪ Planned |
| **11** | White-Box Testing | Control Flow Graphs, `V(G) = E - N + 2`, C/Java Test Cases | ⚪ Planned |
| **12** | Black-Box Testing — Part 1 | Test Scenarios, Equivalence Partitioning & BVA Test Cases | ⚪ Planned |
| **13** | Black-Box Testing — Part 2 | Test Suites, Execution, Defect Reports & Traceability Matrix | ⚪ Planned |
| **14** | Agile Project Management in Jira | Scrum Project, Epics, Sub-tasks, Sprints 1–2, Burndown Chart | ⚪ Planned |
| **15** | API Documentation using Postman | Postman Collection, Env Variables, Tests, Mock Server & Docs | ⚪ Planned |
