# 🏥 CliniCare Enterprise — Clinic Management System (Backend API & Documentation)

<div align="center">

[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C# 13](https://img.shields.io/badge/C%23-13.0-239120?style=for-the-badge&logo=csharp&logoColor=white)](https://learn.microsoft.com/dotnet/csharp/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![EF Core](https://img.shields.io/badge/EF%20Core-10.0-512BD4?style=for-the-badge)](https://learn.microsoft.com/ef/core/)
[![MediatR CQRS](https://img.shields.io/badge/MediatR-CQRS-blueviolet?style=for-the-badge)](https://github.com/jbogard/MediatR)
[![SignalR](https://img.shields.io/badge/SignalR-RealTime-orange?style=for-the-badge)](https://learn.microsoft.com/aspnet/core/signalr/)
[![Automated Tests](https://img.shields.io/badge/Tests-80%2F80%20Passing-brightgreen?style=for-the-badge&logo=checkmarx)](tests/)
[![Live Website](https://img.shields.io/badge/Website-Vercel%20Live-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://clinic-management-lake-eight.vercel.app)
[![Live API](https://img.shields.io/badge/Backend%20API-Render%20Live-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://clinic-management-api-kitk.onrender.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<p align="center">
  <b>Enterprise Healthcare Information System (HIS) & Electronic Medical Records (EMR) Platform.</b>
  <br />
  Powering <b>9 Dedicated Clinical & Operational Roles</b> with <b>Clean Architecture</b>, <b>PostgreSQL 17</b>, and <b>Real-Time SignalR</b>.
</p>

### 🌐 Live Production Links
| Service | Live URL | Description |
|---|---|---|
| **Website URL (Web Portal)** | **[https://clinic-management-lake-eight.vercel.app](https://clinic-management-lake-eight.vercel.app)** | Live Angular 22 clinical portal (Desktop, Tablet & Mobile) |
| **Backend API** | **[https://clinic-management-api-kitk.onrender.com](https://clinic-management-api-kitk.onrender.com)** | Live .NET 10 REST API & SignalR WebSocket Hub |
| **API Explorer (Swagger)** | **[https://clinic-management-api-kitk.onrender.com/swagger](https://clinic-management-api-kitk.onrender.com/swagger)** | Interactive OpenAPI endpoint documentation |
| **Frontend Repository** | **[Merdikai/Clinic-client](https://github.com/Merdikai/Clinic-client)** | Angular 22 standalone SPA source code |

</div>

---

## 📋 Table of Contents
1. [Executive Overview](#-executive-overview)
2. [9-Role Word User Guides (.docx)](#-9-role-word-user-guides-docx)
3. [Visual UI & 9-Role Cockpit Showcase](#-visual-ui--9-role-cockpit-showcase)
4. [Architecture & System Design](#-architecture--system-design)
5. [12 Comprehensive Clinical & Enterprise Modules](#-12-comprehensive-clinical--enterprise-modules)
6. [Policy-Based Access Control (PBAC) & Permissions](#-policy-based-access-control-pbac--permissions)
7. [Real-Time Clinical Event Stream (SignalR)](#-real-time-clinical-event-stream-signalr)
8. [Database Schema & Migrations](#-database-schema--migrations)
9. [Getting Started & Installation](#-getting-started--installation)
10. [Automated Test Suite & Quality Gates](#-automated-test-suite--quality-gates)
11. [Security & HIPAA Compliance](#-security--hipaa-compliance)

---

## 🌟 Executive Overview

**CliniCare Enterprise** is a full-stack Hospital Information System (HIS) and Electronic Medical Record (EMR) platform built for real-world clinic operations. Every screen, workflow, and permission is tailored to one of **9 distinct healthcare roles**, connecting front-desk reception, nursing triage, physician consultations, laboratory diagnostics, radiology imaging, pharmacy dispensing, financial accounting, and patient self-service in real time.

### Key Highlights
- **9 Tailored Clinical & Operational Portals:** Every role sees only the tools, queues, and actions relevant to their daily work.
- **Plain-English Client Guides:** Complete step-by-step Word (`.docx`) manuals with screenshots and button-by-button explanations for every role.
- **Clean Architecture & CQRS:** Strict separation across Domain, Application (MediatR + FluentValidation), Infrastructure (EF Core 10 + PostgreSQL 17), and REST API layers.
- **Zero-Latency SignalR Updates:** Instant live updates for patient check-ins, triage vitals, critical lab alerts, STAT imaging orders, and billing settlements.
- **Light & Deep Dark Blue Themes:** Full theme switching with WCAG 2.1 AA contrast and dedicated mobile/tablet responsiveness.

---

## 📘 9-Role Word User Guides (`.docx`)

Each role has its own dedicated folder under [`project-documentation/`](project-documentation/) containing verified screenshots and a client-friendly **Word User Guide (`.docx`)** explaining every screen, section, table, and button in plain language:

| # | Role | Demo Username | Key Capabilities Covered | Verified Screens | Word User Guide (`.docx`) |
|---|---|---|---|:---:|---|
| **1** | **Admin** | `admin` | Governance, Staff Provisioning, PBAC Matrix, HIPAA Audit, Reports, Dark/Mobile UI | 16 | [Admin_Role_Documentation.docx](project-documentation/admin/Admin_Role_Documentation.docx) |
| **2** | **Doctor** | `dr.smith` | Consultations Queue, SOAP Encounter Modal, InBasket, EMR, Lab/Rad Orders, Delegations | 12 | [Doctor_Role_Documentation.docx](project-documentation/doctor/Doctor_Role_Documentation.docx) |
| **3** | **Nurse** | `nurse.joy` | Triage & Vitals Modal, Nursing Procedures, SBAR Shift Handover, Lab/Rad Tracking | 12 | [Nurse_Role_Documentation.docx](project-documentation/nurse/Nurse_Role_Documentation.docx) |
| **4** | **Receptionist** | `receptionist.clara` | Arrivals & Check-In, Appointment Booking, Patient Intake, Cashier & Shift Reconciliation | 9 | [Receptionist_Role_Documentation.docx](project-documentation/receptionist/Receptionist_Role_Documentation.docx) |
| **5** | **Pharmacist** | `pharmacist.sam` | Dispense Queue, Counter POS, Drug Formulary, Register Medicine, Requisitions, Controlled Audit | 9 | [Pharmacist_Role_Documentation.docx](project-documentation/pharmacist/Pharmacist_Role_Documentation.docx) |
| **6** | **Accountant** | `accountant.dave` | Invoices, Claims, Adjustments, Expenses, Petty Cash, Payroll, EOD Reconciliation, Reports | 12 | [Accountant_Role_Documentation.docx](project-documentation/accountant/Accountant_Role_Documentation.docx) |
| **7** | **Lab Technician** | `lab.tech` | All 7 LIMS Tabs (Worklist, Accession, Execution, Reagents, Requisitions, QC, Catalog) | 12 | [LabTechnician_Role_Documentation.docx](project-documentation/lab_technician/LabTechnician_Role_Documentation.docx) |
| **8** | **Radiologist** | `radiologist.ray` | All 6 RIS Tabs (Overview, Worklist, Image Viewer, Reports, Safety, Suites) + InBasket | 11 | [Radiologist_Role_Documentation.docx](project-documentation/radiologist/Radiologist_Role_Documentation.docx) |
| **9** | **Patient** | `patient.alice` | Patient Home, My Appointments, Self-Booking, Medical Record, Prescriptions, Invoices | 6 | [Patient_Role_Documentation.docx](project-documentation/patient/Patient_Role_Documentation.docx) |

---

## 🖥️ Visual UI & 9-Role Cockpit Showcase

All screenshots below are freshly captured from the live application and verified with **zero console or API errors**:

### 1. Hospital Administration & Governance (`Admin`)
> Multi-role shift rostering, PBAC permission matrix, staff provisioning, HIPAA audit trail, Light & Deep Dark Blue themes, and responsive mobile layout.

<div align="center">
  <img src="project-documentation/admin/screenshots/04_admin_dashboard_light.png" alt="Admin Dashboard Light" width="49%" />
  <img src="project-documentation/admin/screenshots/05_admin_dashboard_dark.png" alt="Admin Dashboard Dark Blue" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/admin/screenshots/11_admin_pbac_matrix.png" alt="Admin PBAC Permission Matrix" width="49%" />
  <img src="project-documentation/admin/screenshots/12_admin_hipaa_audit.png" alt="Admin HIPAA Audit Trail" width="49%" />
</div>

---

### 2. Medical Doctor & Clinical Cockpit (`Doctor`)
> Real-time consultation queue, structured SOAP Clinical Encounter modal (vitals, ICD-10 diagnosis, e-prescriptions, lab & imaging orders), and Physician InBasket.

<div align="center">
  <img src="project-documentation/doctor/screenshots/01_doctor_dashboard.png" alt="Doctor Dashboard" width="49%" />
  <img src="project-documentation/doctor/screenshots/03_doctor_soap_encounter_modal.png" alt="Doctor SOAP Clinical Encounter Modal" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/doctor/screenshots/04_doctor_inbasket.png" alt="Doctor InBasket" width="49%" />
  <img src="project-documentation/doctor/screenshots/07_doctor_patient_emr_detail.png" alt="Patient EMR Chart" width="49%" />
</div>

---

### 3. Clinical Nurse Triage Desk (`Nurse`)
> Emergency triage vitals capture (BP, HR, SpO2, Temp), nursing procedure execution, and structured SBAR shift handover.

<div align="center">
  <img src="project-documentation/nurse/screenshots/01_nurse_dashboard.png" alt="Nurse Dashboard" width="49%" />
  <img src="project-documentation/nurse/screenshots/02_nurse_triage_vitals_modal.png" alt="Nurse Triage & Vitals Modal" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/nurse/screenshots/07_nurse_procedures.png" alt="Nursing Procedures" width="49%" />
  <img src="project-documentation/nurse/screenshots/08_nurse_shift_handover.png" alt="Nurse SBAR Shift Handover" width="49%" />
</div>

---

### 4. Front-Desk Receptionist (`Receptionist`)
> Patient intake registration, appointment booking wizard, check-in queue management, and front-desk billing & shift reconciliation.

<div align="center">
  <img src="project-documentation/receptionist/screenshots/01_receptionist_dashboard.png" alt="Receptionist Dashboard" width="49%" />
  <img src="project-documentation/receptionist/screenshots/02_receptionist_appointments.png" alt="Receptionist Appointments & Check-In" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/receptionist/screenshots/03_receptionist_book_appointment.png" alt="Book Appointment Wizard" width="49%" />
  <img src="project-documentation/receptionist/screenshots/08_receptionist_billing_reconciliation.png" alt="Receptionist Shift Reconciliation" width="49%" />
</div>

---

### 5. Dispensary Pharmacist (`Pharmacist`)
> Live prescription dispense queue, Counter Point-of-Sale (POS), Drug Formulary management, medicine registration, and Controlled Substances Safe Audit.

<div align="center">
  <img src="project-documentation/pharmacist/screenshots/02_pharmacist_dispense_queue.png" alt="Pharmacist Dispense Queue" width="49%" />
  <img src="project-documentation/pharmacist/screenshots/03_pharmacist_counter_pos.png" alt="Pharmacy Counter POS" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/pharmacist/screenshots/04_pharmacist_formulary.png" alt="Drug Formulary" width="49%" />
  <img src="project-documentation/pharmacist/screenshots/07_pharmacist_controlled_audit.png" alt="Controlled Substances Safe Audit" width="49%" />
</div>

---

### 6. Financial Accountant (`Accountant`)
> Complete financial control center: Invoices, Insurance Claims, Adjustments, Expenses, Petty Cash, Staff Payroll, End-of-Day Reconciliation, and Financial Reports.

<div align="center">
  <img src="project-documentation/accountant/screenshots/01_accountant_dashboard.png" alt="Accountant Dashboard" width="49%" />
  <img src="project-documentation/accountant/screenshots/02_accountant_billing_invoices.png" alt="Accountant Invoices Ledger" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/accountant/screenshots/04_accountant_billing_claims.png" alt="Insurance Claims Clearinghouse" width="49%" />
  <img src="project-documentation/accountant/screenshots/10_accountant_reports.png" alt="Financial & Revenue Reports" width="49%" />
</div>

---

### 7. Laboratory Technician (`LabTechnician`)
> Full 7-tab LIMS workflow: Orders Worklist, Sample Accessioning, Result Execution, Reagents Inventory, Stock Requisitions, Equipment QC, and Test Catalog.

<div align="center">
  <img src="project-documentation/lab_technician/screenshots/01_lab_dashboard.png" alt="Lab Dashboard" width="49%" />
  <img src="project-documentation/lab_technician/screenshots/02_lab_worklist_tab.png" alt="Lab Worklist Tab" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/lab_technician/screenshots/04_lab_accession_tab.png" alt="Lab Sample Accessioning" width="49%" />
  <img src="project-documentation/lab_technician/screenshots/05_lab_execution_tab.png" alt="Lab Result Execution" width="49%" />
</div>

---

### 8. Diagnostic Radiologist (`Radiologist`)
> Full 6-tab RIS & Web-PACS workflow: Overview, Modality Worklist, Diagnostic Image Viewer, Structured Reporting, Radiation Safety, and Imaging Suites.

<div align="center">
  <img src="project-documentation/radiologist/screenshots/01_radiologist_dashboard.png" alt="Radiology Dashboard" width="49%" />
  <img src="project-documentation/radiologist/screenshots/06_radiologist_viewer_tab.png" alt="Radiology Image Viewer" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/radiologist/screenshots/07_radiologist_reports_tab.png" alt="Radiology Diagnostic Reports" width="49%" />
  <img src="project-documentation/radiologist/screenshots/08_radiologist_safety_tab.png" alt="Radiation Safety & Compliance" width="49%" />
</div>

---

### 9. Patient Health Portal (`Patient`)
> Self-service patient portal for booking appointments, viewing released lab and radiology results, checking active prescriptions, and reviewing clinic invoices.

<div align="center">
  <img src="project-documentation/patient/screenshots/01_patient_portal_home.png" alt="Patient Portal Home" width="49%" />
  <img src="project-documentation/patient/screenshots/04_patient_medical_file.png" alt="Patient Medical Record" width="49%" />
</div>
<div align="center">
  <img src="project-documentation/patient/screenshots/05_patient_prescriptions.png" alt="Patient Prescriptions" width="49%" />
  <img src="project-documentation/patient/screenshots/06_patient_invoices.png" alt="Patient Invoices" width="49%" />
</div>

---

## 🏛️ Architecture & System Design

CliniCare adheres strictly to the **Clean Architecture** paradigm, ensuring enterprise modularity, testability, and technological independence:

```mermaid
flowchart TD
    subgraph Client["Presentation Tier"]
        AngularClient["Angular 22 SPA (Zoneless + Signals)"]
        MobileClient["Mobile / Tablet Portal"]
    end

    subgraph API["ClinicManagementSystem.API"]
        Controllers["REST API Controllers (Swagger / OpenAPI)"]
        SignalRHubs["SignalR Hubs (/hubs/notifications, /hubs/clinical-queue)"]
        AuthMiddleware["JWT Bearer & PBAC Authorization Middleware"]
        ExceptionMiddleware["Global RFC-7807 ProblemDetails Handler"]
    end

    subgraph Application["ClinicManagementSystem.Application"]
        MediatRCommands["CQRS Commands (Create, Update, Delete)"]
        MediatRQueries["CQRS Queries (Projections, DTOs)"]
        FluentValidation["FluentValidation Pipeline Behaviors"]
        DomainEventHandlers["Domain Event Handlers & Outbox Publisher"]
    end

    subgraph Domain["ClinicManagementSystem.Domain"]
        Entities["Core Domain Entities (Aggregate Roots)"]
        Enums["Clinical & Financial Enums (ICD-10, CPT, Triage)"]
        ValueObjects["Value Objects (Money, Dosing, Vitals)"]
        DomainEvents["Domain Events (PatientArrived, OrderSigned)"]
    end

    subgraph Infrastructure["ClinicManagementSystem.Infrastructure"]
        DbContext["ApplicationDbContext (EF Core 10)"]
        PostgreSQL[("PostgreSQL 17 Database Engine")]
        EmailService["SMTP / SendGrid Communication Engine"]
        StorageService["Medical Document & DICOM File Store"]
    end

    AngularClient -->|HTTPS REST / JSON| Controllers
    AngularClient <-->|WSS WebSockets| SignalRHubs
    MobileClient -->|HTTPS REST| Controllers

    Controllers --> AuthMiddleware
    AuthMiddleware --> MediatRCommands
    AuthMiddleware --> MediatRQueries

    MediatRCommands --> FluentValidation
    FluentValidation --> Entities
    MediatRQueries --> DbContext

    DomainEventHandlers --> SignalRHubs
    Entities --> DbContext
    DbContext --> PostgreSQL
```

---

## 📦 12 Comprehensive Clinical & Enterprise Modules

The backend implements all 12 core healthcare operational modules:

| # | Module | Scope & Core Capabilities | Primary Controllers |
|---|---|---|---|
| **01** | **Master Patient Index (MPI)** | Comprehensive demographics, national IDs, emergency contacts, blood groups, and insurance policy verification. | `PatientsController` |
| **02** | **Electronic Medical Records (EMR)** | Clinical encounter tracking, SOAP notes (Subjective, Objective, Assessment, Plan), allergy alerts, and diagnosis histories. | `ConsultationsController`, `MedicalRecordsController` |
| **03** | **Scheduling & Shift Rostering** | Multi-provider appointment booking, room assignments, doctor shift scheduling, check-in queue management. | `AppointmentsController`, `RostersController` |
| **04** | **Clinical Triage & Vitals** | Emergency severity index (ESI), automated vital sign alerts (BP, SpO2, HR, Temp, RR), and nurse queue prioritization. | `TriageController`, `VitalsController` |
| **05** | **Pharmacy Information System (PIS)** | Drug formulary catalog, e-prescriptions, counter POS, automated batch inventory deduction, reorder alerts, and controlled substance ledgers. | `PharmacyController`, `PrescriptionsController` |
| **06** | **Laboratory Information (LIMS)** | Specimen accessioning, test panels (CBC, BMP, Lipid), reference range flags, delta-checks, reagents, and equipment QC logs. | `LabOrdersController`, `LabTestsController` |
| **07** | **Radiology Information System (RIS)** | Modality worklists (X-Ray, CT, MRI, Ultrasound), Web-PACS viewer, radiation safety, and structured radiological reports. | `RadiologyOrdersController`, `ModalityController` |
| **08** | **Outpatient Cashier & Invoicing** | Comprehensive itemized bills, tax computation, cash drawer shifts, split payments (Cash, Card, Transfer), and PDF receipts. | `BillingController`, `InvoicesController` |
| **09** | **Insurance Claims Clearinghouse** | EDI claim generation, pre-authorization tracking, policy deductible deductions, and remittance reconciliation. | `InsuranceClaimsController` |
| **10** | **Accounts Payable (AP) & Petty Cash** | Medical vendor invoices, supply expense settlement, disbursement approvals, and petty cash float reconciliation. | `AccountsPayableController`, `PettyCashController` |
| **11** | **Staff Payroll & Commissions** | Multi-role staff directory, automated salary computation, doctor consultation commissions, and payroll disbursements. | `StaffController`, `PayrollController` |
| **12** | **HIPAA Security & Audit Trails** | Tamper-evident logging of every PHI access, role delegations, PBAC permission enforcement, and cryptographic authentication. | `AuditTrailController`, `AuthController`, `UsersController` |

---

## 🛡️ Policy-Based Access Control (PBAC) & Permissions

Security is enforced at both the API Gateway and MediatR request boundary using ASP.NET Core Claims and Policy-Based Authorization:

| Healthcare Role | EMR / SOAP | Triage & Vitals | Pharmacy / Rx | LIMS Lab | RIS Radiology | Billing & Cashier | Insurance Claims | Staff & Roster | Audit Logs |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Admin** | Read | Read | Read | Read | Read | Full | Full | **Full** | **Full** |
| **Doctor** | **Full** | Read | Sign/Order | Order/Review | Order/Review | Read | Read | Read Schedule | View Own |
| **Nurse** | Read/Note | **Full** | Administer | Collect/Track | Prep/Track | Read | Read | Read Schedule | View Own |
| **Receptionist**| Read Demog | Check-In | - | - | - | **Cashier** | Verify Policy | View Roster | View Own |
| **Pharmacist** | Read Rx | - | **Dispense/Stock** | - | - | Invoice Rx | Read | - | View Own |
| **Accountant** | Read Financial| - | Inventory Cost | Bill Review | Bill Review | **Full** | **Full** | **Payroll** | Financial Audit |
| **Lab Technician**| Read Orders| - | - | **Run/Verify** | - | Bill Tests | Read | Read Schedule | View Own |
| **Radiologist** | Read Orders | - | - | - | **Sign/Report** | Bill Studies | Read | Read Schedule | View Own |
| **Patient** | View Own | View Own | View Own Rx | View Own | View Own | View Own | View Claims | - | - |

---

## ⚡ Real-Time Clinical Event Stream (SignalR)

CliniCare broadcasts domain state changes via bidirectional SignalR WebSockets:

- **`/hubs/clinical-queue`**:
  - `PatientCheckedIn`: Alerts triage nurses and doctor queues of patient arrival.
  - `TriageCompleted`: Updates patient acuity tier in the doctor cockpit.
  - `ConsultationStarted` / `ConsultationCompleted`: Updates real-time wait times and cashier desk.
- **`/hubs/notifications`**:
  - `CriticalLabAlert`: Immediate high-priority notification to attending physician when panic lab values occur.
  - `StatRadiologyOrder`: Notifies on-duty radiologist of emergency imaging requirements.
  - `LowStockAlert`: Notifies pharmacy director when critical drugs fall below safety stock.
  - `InvoiceSettled`: Synchronizes accounting ledger upon cashier payment.

---

## 🗄️ Database Schema & Migrations

The database engine is **PostgreSQL 17** managed via Entity Framework Core code-first migrations.

### Key Database Conventions
- **Audit Columns:** Every table implements `CreatedAt`, `CreatedBy`, `LastModifiedAt`, and `LastModifiedBy`.
- **Soft Deletion:** Core master records employ `IsDeleted` and `DeletedAt` query filters to preserve audit integrity.
- **Optimistic Concurrency:** RowVersion tokens protect critical transactions (inventory deduction, billing settlement).
- **Indexing:** High-performance B-tree and composite indexes on `PatientId`, `AppointmentDate`, `Status`, and `NationalId`.

### Applying Database Migrations
```bash
dotnet ef database update --project src/ClinicManagementSystem.Infrastructure --startup-project src/ClinicManagementSystem.API
```

---

## 🚀 Getting Started & Installation

### Prerequisites
- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (or latest LTS)
- [PostgreSQL 16+](https://www.postgresql.org/download/)
- [Git](https://git-scm.com/)

### Step 1: Clone Repository
```bash
git clone https://github.com/Merdikai/ClinicManagementSystem.git
cd ClinicManagementSystem
```

### Step 2: Configure Environment Settings
```bash
cp src/ClinicManagementSystem.API/appsettings.template.json src/ClinicManagementSystem.API/appsettings.json
cp src/ClinicManagementSystem.API/appsettings.Development.template.json src/ClinicManagementSystem.API/appsettings.Development.json
```

### Step 3: Run Database Migrations & Start the Web API
```bash
dotnet ef database update --project src/ClinicManagementSystem.Infrastructure --startup-project src/ClinicManagementSystem.API
dotnet run --project src/ClinicManagementSystem.API
```

The Web API launches locally at:
- **API Base URL:** `http://localhost:5041`
- **Interactive Swagger UI:** `http://localhost:5041/swagger`
- **SignalR Queue Hub:** `http://localhost:5041/hubs/clinical-queue`
- **SignalR Notifications:** `http://localhost:5041/hubs/notifications`

---

## 🧪 Automated Test Suite & Quality Gates

```
Total Test Suites: 2 projects (Unit & Integration)
Total Tests:       80 Passing (66 Unit + 14 Integration)
Compiler Warnings: 0
Compiler Errors:   0
```

```bash
dotnet test ClinicManagementSystem.slnx
```

---

## 🔒 Security & HIPAA Compliance

- **Cryptographic Password Hashing:** ASP.NET Core Identity PBKDF2 with SHA-512 and unique per-user salts.
- **Token Security:** Short-lived JWT access tokens paired with HttpOnly refresh tokens featuring automated reuse detection and revocation.
- **Audit Logging:** Immutable `AuditLog` table capturing actor ID, timestamp, IP address, HTTP action, resource entity, old values, and new values.
- **Data Protection at Rest & Transit:** Enforced TLS 1.3 for API endpoints and encrypted Neon PostgreSQL connections.
- **CORS Protection:** Strict origin whitelisting restricting API communication exclusively to authorized clinic web clients.

---

## 🔗 Live Links & Companion Repositories
- **Live Website (Frontend):** [https://clinic-management-lake-eight.vercel.app](https://clinic-management-lake-eight.vercel.app)
- **Live Backend API:** [https://clinic-management-api-kitk.onrender.com](https://clinic-management-api-kitk.onrender.com)
- **Frontend Companion Repository:** [Merdikai/Clinic-client (Angular 22)](https://github.com/Merdikai/Clinic-client)

<div align="center">
  <sub>Built with ❤️ for modern healthcare professionals.</sub>
</div>
