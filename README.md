# 🛠️ Software Engineering (2301CS405)

Laboratory practicals, Software Requirements Specification (SRS) deliverables, UML/system modeling diagrams, testing exercises, and previous university exam papers for the **Software Engineering (2301CS405)** coursework at Darshan University.

---

## 🎓 Course & Project Details

* **Course:** `2301CS405` — Software Engineering *(Theory: 3 | Practical: 2 | Credits: 4)*
* **Program:** B.Tech. Computer Science & Engineering — Semester IV *(Academic Year 2026–27)*
* **Institute:** Darshan Institute of Engineering & Technology, Darshan University
* **Course Guide:** Prof. R. B. Gondaliya
* **Course Project:** **Gym Management System**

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
├── Paper/                                             # Previous Darshan University exam question papers
│   ├── 2301CS405_273_Question_Paper.pdf               # Sem-5 | Winter-2024
│   ├── 2301CS405_3095_Question_Paper.pdf              # Sem-4/5 | Summer-2025
│   ├── 2301CS405_3464_Question_Paper.pdf              # Sem-4/5 | Winter-2025
│   └── 2301CS405_4220_5058140_Question_Paper.pdf      # Sem-4 | Summer-2026
│
└── PDF/                                               # Official laboratory manual
    └── Lab Manual.pdf                                 # Labs 01–15 syllabus & exercises
```

### Quick Links

* [`Lab/`](Lab/) — Practical lab submissions and project documentation:
  * [`Lab-01/`](Lab/Lab-01/) — [`Gym Management System 50 Website Points.pdf`](Lab/Lab-01/Gym%20Management%20System%2050%20Website%20Points.pdf), [`1. Gym Members (Customer App).txt`](Lab/Lab-01/1.%20Gym%20Members%20(Customer%20App).txt), and [`17122026010921PM.docx`](Lab/Lab-01/17122026010921PM.docx).
  * [`Lab-02/`](Lab/Lab-02/) — [`README.md`](Lab/Lab-02/README.md) (Epics, User Stories & Product Backlog tracker).
* [`Paper/`](Paper/) — Past university question papers (`2301CS405`):
  * [`Winter-2024 (Sem-5)`](Paper/2301CS405_273_Question_Paper.pdf) · [`Summer-2025 (Sem-4/5)`](Paper/2301CS405_3095_Question_Paper.pdf) · [`Winter-2025 (Sem-4/5)`](Paper/2301CS405_3464_Question_Paper.pdf) · [`Summer-2026 (Sem-4)`](Paper/2301CS405_4220_5058140_Question_Paper.pdf)
* [`PDF/`](PDF/) — Official lab manual ([`Lab Manual.pdf`](PDF/Lab%20Manual.pdf)).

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

---

## 👨‍💻 Author

**Prince Amreliya**  
* B.Tech. Computer Science & Engineering, Darshan University  
* [GitHub](https://github.com/princeamareliya1) • [LinkedIn](https://www.linkedin.com/in/prince-amareliya-848723379)
