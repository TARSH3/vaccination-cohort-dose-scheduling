# Vaccination Cohort & Dose Scheduling System

## 📌 Project Overview

The **Vaccination Cohort & Dose Scheduling System** is a healthcare and telemedicine system designed to organize vaccination rollouts, enforce minimum intervals between vaccine doses, schedule vaccination-center slots, and generate verifiable digital vaccination certificates.

The system has two main actors:

- **Citizen Registrant**
- **Vaccination Officer**

The main objective is to make vaccination scheduling easier while ensuring that citizens can only book their next dose after completing the required minimum interval.

---

## 👥 Actors

### Citizen Registrant

The Citizen Registrant interacts with the system to:

- Register in the system
- View vaccination status
- View previous dose information
- Check eligibility for the next dose
- Book vaccination-center slots
- View vaccination certificates
- Verify QR-based vaccination certificates

### Vaccination Officer

The Vaccination Officer interacts with the system to:

- View citizen details
- Check citizen eligibility
- Record vaccinations
- Generate vaccination certificates

---

## ⚙️ Functional Requirements

The system contains the following five functional requirements:

| ID | Requirement |
|---|---|
| **FR-001** | The system shall allow a Citizen Registrant to register by providing the required demographic information. |
| **FR-002** | The system shall allow a Citizen Registrant to view their vaccination status and previous dose information. |
| **FR-003** | The system shall enforce the minimum required interval between vaccination doses before allowing the next dose to be booked. |
| **FR-004** | The system shall allow eligible citizens to select and book an available vaccination-center slot. |
| **FR-005** | The system shall generate a digital vaccination certificate containing a verifiable QR code after vaccination. |

---

## 🔐 Non-Functional Requirements

| ID | Type | Requirement |
|---|---|---|
| **NFR-001** | Performance & Security | The vaccination certificate verification endpoint shall authenticate digitally signed QR codes in under 150 ms during expected system load. |
| **NFR-002** | Security | The system shall restrict access to citizen vaccination and demographic information to authorized users. |

---

## 📅 Dose Scheduling Rule

One of the key business rules of the system is enforcing the minimum interval between vaccination doses.

For example, if the required minimum interval after Dose 1 is **28 days**:

```text
Dose 1
   ↓
Minimum 28-day interval
   ↓
Dose 2 becomes eligible for booking
```

If a citizen attempts to book Dose 2 before the required interval has passed, the system must block the booking.

### Example

```text
Dose 1:       1 August
Required:     28 days
Earliest Date: 29 August

Before 29 August → ❌ Booking blocked
29 August onward → ✅ Booking allowed
```

---

## 📊 UML Use-Case Model

The UML use-case diagram represents the interactions between the two actors and the Vaccination Cohort & Dose Scheduling System.

### Main Citizen Use Cases

- Register
- View Vaccination Status
- Check Dose Eligibility
- Book Vaccination Slot
- View Vaccination Certificate
- Verify QR Certificate
- Cancel Appointment

### Main Vaccination Officer Use Cases

- View Citizen Details
- Check Citizen Eligibility
- Record Vaccination
- Generate Vaccination Certificate

### UML Relationships

The diagram contains the required UML relationships:

**`«include»`**

```text
Book Vaccination Slot
        |
     «include»
        ↓
Check Dose Eligibility
```

The eligibility check is included because the system must check whether the citizen is eligible before allowing the vaccination slot to be booked.

**`«extend»`**

```text
Cancel Appointment
        |
     «extend»
        ↓
Book Vaccination Slot
```

Cancellation represents an optional behavior associated with appointment booking.

---

## 📝 Core Use Case

### UC-001: Book Vaccination Slot

The core use case selected for this project is **Book Vaccination Slot**.

The use case allows an eligible citizen to select an available vaccination center, date, and time and create a vaccination appointment.

### Preconditions

- The citizen is registered.
- The citizen is logged into the system.
- The citizen has a vaccination record.
- The citizen is eligible for the requested dose.
- A vaccination-center slot is available.

### Postconditions

- A vaccination appointment is created.
- The selected slot is reserved.
- Appointment details are stored.
- The citizen receives a booking confirmation.

### Main Success Scenario

1. Citizen logs into the system.
2. Citizen selects **Book Vaccination Slot**.
3. System retrieves the citizen's vaccination history.
4. System checks dose eligibility.
5. System displays available vaccination centers and slots.
6. Citizen selects a center, date, and time.
7. System checks slot availability.
8. System reserves the selected slot.
9. System creates the vaccination appointment.
10. System displays the booking confirmation.

### Alternate Flow

**A1 — Citizen is not yet eligible**

1. System checks the citizen's vaccination history.
2. System determines that the minimum required interval has not passed.
3. System blocks the next-dose booking.
4. System informs the citizen that they are not yet eligible.
5. System displays the earliest date when the next dose can be booked.
6. No appointment is created.

---

## 📁 Repository Structure

```text
vaccination-cohort-dose-scheduling/
│
├── README.md
│
├── Requirements/
│   └── Requirements-Specification.pdf
│
├── UML/
│   └── Vaccination-Use-Case-Diagram.png
│
└── Use-Case-Flow/
    └── Book-Vaccination-Slot-Use-Case.pdf
```

---

## 📚 Lab 1 Deliverables

This repository contains the following deliverables:

### 1. Requirements Specification

Contains:

- 5 Functional Requirements
- 2 Non-Functional Requirements
- ID
- Type
- Description
- Priority
- Acceptance Criteria
- Rationale

### 2. UML Use-Case Diagram

Contains:

- Citizen Registrant
- Vaccination Officer
- Primary system use cases
- `«include»` relationship
- `«extend»` relationship

### 3. Use-Case Flow Specification

Contains the complete flow for:

> **UC-001: Book Vaccination Slot**

including:

- Preconditions
- Postconditions
- Main Success Scenario
- Alternate Flow

---

## 🎯 Project Objective

The objective of this project is to model a vaccination scheduling system that can organize citizen vaccination records, enforce dose scheduling rules, manage vaccination-center appointments, and provide verifiable digital vaccination certificates.

---

## 👨‍💻 Project Information

**Project:** Vaccination Cohort & Dose Scheduling System  
**Course:** Software Engineering  
**Lab:** Lab 1 — Requirements Engineering & UML Use-Case Modelling

**Student Name:** TARSH CHOUDHARY
**SRN:** PES2UG24CS556