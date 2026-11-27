# Hospital & Clinic Management System — Architecture

## 1. System Overview

The Hospital & Clinic Management System is a modular healthcare management platform designed to manage hospital operations, clinical services, patient records, inpatient care, pharmacy operations, and financial activities.

The application was developed from the ground up using a custom PHP MVC architecture and MySQL database.

Its architecture brings together multiple healthcare and administrative modules within an integrated application.

The system is completed and currently used by a healthcare clinic.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Backend | PHP |
| Application Architecture | Custom MVC |
| Database | MySQL |
| Frontend | JavaScript, jQuery |
| Navigation & Page Transitions | Swup |
| Routing | Custom Routing System |
| Charts & Visualization | Chart.js |
| Mobile Experience | Progressive Web App (PWA) |

## 3. Application Architecture

### Custom MVC Architecture

The application follows a custom Model-View-Controller architecture.

The architecture separates application responsibilities into three main layers:

- **Models:** Handle data operations and database interactions.
- **Views:** Manage the presentation layer and user interface.
- **Controllers:** Handle application requests, business logic, and communication between models and views.

This structure provides an organized foundation for the application's different functional modules.

### Modular Application Design

The application is organized into interconnected modules covering healthcare, administration, pharmacy, and financial operations.

Major modules include:

- Patient Management
- Medical Records
- Doctor Management
- Appointment Management
- Dynamic Department Management
- Inpatient Management
- Room and Bed Management
- Electronic Prescription Management
- Pharmacy Management
- Medicine Inventory
- Laboratory and Radiology
- Financial and Accounting Management
- Employee and Access Management
- Reporting

## 4. Database and Deployment Architecture

### Independent Deployment per Organization

Each hospital or clinic operates through its own independent installation and database.

This approach separates the operational data of different healthcare organizations.

### Multi-Branch Support

Multiple branches belonging to the same organization share the organization's database.

This allows branches to work with shared organizational information.

## 5. Dynamic Department Architecture

One of the key architectural features is the ability to create and configure departments dynamically.

Administrators can create new departments based on the healthcare organization's requirements without requiring additional application development.

Examples include:

- Dentistry
- Laboratory
- Radiology
- General Consultation
- Other specialized medical departments

Each department can have its own:

- Patient and service records.
- Medical services and pricing.
- Revenue and expense records.
- Financial reporting.

This design allows healthcare organizations to configure their operational structure according to their needs.

## 6. Patient Records and Medical History

The patient management module maintains a dedicated medical record for each patient.

The patient's record includes:

- Patient information.
- Visit history.
- Medical consultations.
- Symptoms and diagnoses.
- Medical notes.
- Prescriptions and prescription history.

Prescriptions are associated with the issuing doctor and their creation date, providing traceability throughout the patient's medical history.

## 7. Electronic Prescription Architecture

Doctors can create electronic prescriptions through the application.

Prescription records are associated with the relevant patient and issuing doctor.

### Prescription Printing Workflows

The system supports two printing approaches.

**Local Printing**

Doctors can print prescriptions directly from their consultation rooms using dedicated printers.

**Centralized Printing**

Prescriptions created by different doctors can be sent automatically to a centralized printing location.

The centralized printing workflow uses a shared printer and maintains printing status for individual prescriptions.

This makes it possible to distinguish printed prescriptions from pending ones.

## 8. Pharmacy and Medicine Management

The pharmacy module is integrated with the prescription and financial management workflows.

### Medicine Data Management

Medicine records support detailed product information, including:

- Medicine name and generic name.
- Brand or exclusive name.
- Pharmaceutical company.
- Packaging type.
- Sales units and measurement units.
- Purchase and selling prices.
- Unit-specific pricing.

### Inventory Management

The pharmacy inventory supports:

- Stock quantity management.
- Minimum stock configuration.
- Expiration date tracking.
- Inventory updates after sales.
- Multiple packaging and sales units.

### Prescription-to-Sale Integration

Electronic prescriptions can be transferred into pharmacy sales invoices.

The pharmacy module supports sales management, inventory updates, and profit and loss calculations for invoices and prescription sales.

## 9. Inpatient and Diagnostic Services

The system includes dedicated functionality for inpatient operations, including:

- Patient admission and discharge.
- Room management.
- Bed management.
- Inpatient records.

Diagnostic services such as laboratory and radiology are also supported through the healthcare department structure.

## 10. Integrated Financial Architecture

Financial operations are connected across the application's different modules.

The financial system supports:

- Department-level revenue and expense tracking.
- Pharmacy financial operations.
- Medical service revenue.
- Patient-related financial transactions.
- Department-specific financial reports.
- Consolidated financial reporting.

This integration provides financial visibility across individual departments and the overall healthcare organization.

## 11. User Interface and Mobile Architecture

### Web Interface

The frontend is developed using JavaScript and jQuery.

Swup is used for page transitions and an application-like navigation experience.

### Progressive Web App (PWA)

The application includes a mobile-oriented Progressive Web App interface.

Doctors can access the system through smartphones and create electronic prescriptions without being limited to desktop computers.

The mobile interface provides access to important application operations through a responsive user experience.

## 12. Multilingual Architecture

The application supports three interface languages:

- Persian
- English
- Pashto

## 13. Development and Ownership

The entire application was independently designed and developed from the ground up, including:

- Software architecture and system design.
- Database architecture and design.
- Backend development.
- Frontend development.
- Business logic implementation.
- Module integration.
- User interface design.
- Mobile PWA interface.

## 14. Source Code

The source code is proprietary and is not included in this public repository.

This repository documents the system's architecture, capabilities, and technical implementation through descriptions and selected screenshots.