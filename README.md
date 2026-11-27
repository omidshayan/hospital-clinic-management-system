# Hospital & Clinic Management System

A comprehensive hospital and clinic management platform with integrated patient records, medical services, inpatient management, electronic prescriptions, pharmacy operations, and financial management.

The system is designed to manage different healthcare operations through an interconnected and configurable platform, supporting hospitals, clinics, and multiple medical departments.

## Overview

This system provides an integrated solution for managing healthcare facilities, from patient registration and medical consultations to pharmacy operations, inpatient care, and financial reporting.

It supports dynamically configurable departments, allowing administrators to create and manage departments such as dentistry, laboratory, radiology, and other medical services without requiring additional application development.

The system is completed and currently in use by a healthcare clinic.

## Key Features

### 1. Patient Management & Medical Records

- Patient registration and management.
- Dedicated medical records for each patient.
- Complete patient visit history.
- Medical history and consultation records.
- Diagnosis, symptoms, and medical notes.
- Prescription history associated with each patient.
- Doctor identification and prescription history tracking.

### 2. Doctor & Employee Management

- Doctor and employee registration.
- Employee management and administration.
- Role-based access management.
- Configurable permissions for different users.
- Tracking prescriptions by issuing doctor.

### 3. Dynamic Department Management

Administrators can create and configure new departments based on the healthcare facility's requirements.

Examples include:

- Dentistry
- Laboratory
- Radiology
- General consultation
- Other specialized medical departments

Each department can have its own:

- Patients and service records.
- Medical services and pricing.
- Revenue and expense records.
- Financial reports.

### 4. Appointments & Medical Services

- Patient appointment and consultation management.
- Medical service registration.
- Service pricing and financial records.
- Department-based service management.

### 5. Electronic Prescription Management

- Electronic prescription creation by doctors.
- Prescription records linked to patients and issuing doctors.
- Prescription history and date tracking.
- Mobile prescription creation through the PWA interface.

#### Prescription Printing

The system supports two prescription printing workflows:

**Local Printing**

Prescriptions can be printed directly from the doctor's consultation room using a dedicated printer.

**Centralized Printing**

Prescriptions issued by different doctors are automatically sent to a centralized printing location.

The centralized printing system uses a shared printer and maintains prescription printing status, allowing printed and pending prescriptions to be identified.

### 6. Pharmacy & Medicine Management

A dedicated pharmacy management and accounting module is integrated into the system.

#### Medicine Information Management

Each medicine can be registered with detailed information, including:

- Medicine name and generic name.
- Brand or exclusive name.
- Pharmaceutical company.
- Packaging type.
- Sales and measurement units.
- Purchase and selling prices.
- Unit-specific purchase and selling prices.

#### Inventory Management

- Medicine inventory management.
- Minimum stock level configuration.
- Expiration date tracking.
- Stock updates after sales.
- Different packaging and sales units.

#### Pharmacy Sales & Accounting

- Pharmacy sales and invoice management.
- Converting electronic prescriptions into pharmacy sales invoices.
- Automatic inventory updates.
- Profit and loss calculation for invoices and prescription sales.
- Detailed pharmacy financial records.

### 7. Inpatient & Bed Management

- Patient admission and discharge management.
- Inpatient records.
- Room management.
- Bed management.
- Tracking inpatient operations.

### 8. Laboratory & Diagnostic Services

The system supports diagnostic departments such as:

- Laboratory
- Radiology
- Other configurable diagnostic departments

These departments can be managed through the dynamic department management capabilities.

### 9. Integrated Financial Management

Financial operations are connected across the different modules of the application.

- Department-specific revenue and expense tracking.
- Pharmacy financial management.
- Medical service revenue management.
- Patient-related financial transactions.
- Consolidated financial reporting.
- Department-level financial reports.
- Overall healthcare facility financial reports.

### 10. Mobile Application Experience (PWA)

The system includes a Progressive Web App (PWA) interface designed for mobile devices.

- Mobile-friendly application interface.
- Doctors can access the system using their smartphones.
- Electronic prescriptions can be created from mobile devices.
- Access to important system operations through the mobile interface.

### 11. Multilingual Support

The application supports three languages:

- Persian
- English
- Pashto

## Technical Architecture

| Component | Technology |
|---|---|
| Backend | PHP |
| Architecture | Custom MVC |
| Database | MySQL |
| Frontend | JavaScript, jQuery |
| Navigation | Swup |
| Routing | Custom Routing System |
| Charts | Chart.js |
| Mobile | Progressive Web App (PWA) |

The application uses a custom MVC architecture with a modular structure to organize healthcare, administrative, pharmacy, and financial operations.

For more technical information, see [Architecture Documentation](docs/architecture.md).
For detailed functionality and module descriptions, see [Features Documentation](docs/features.md).

## Deployment Architecture

The system supports independent deployments for different healthcare organizations.

- Each hospital or clinic has its own installation and independent database.
- Multiple branches belonging to the same organization share the organization's database.
- This structure allows each organization to maintain independent operational data while supporting centralized information management across its branches.

## Product Status

The application is completed and currently used by a healthcare clinic.

## Development & Ownership

The entire system was designed and developed independently from the ground up, including:

- Software architecture and system design.
- Database architecture and design.
- Backend development.
- Frontend development.
- Business logic and module integration.
- User interface design.
- Mobile PWA interface.

The project represents end-to-end software engineering and product development.

## Screenshots

Screenshots of the application will be added to this section.

The screenshots may be captured from the Persian-language interface. The application also supports English and Pashto.

## Source Code

The source code is proprietary and is not included in this public repository.

This repository documents the application's features, architecture, and technical capabilities through descriptions and selected screenshots.