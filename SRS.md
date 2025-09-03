# Software Requirements Specification (SRS)
# HireMeMaybe - Employment System for Kasetsart University

## Document Control

| Document Information | Details |
|---------------------|---------|
| Title | Software Requirements Specification for HireMeMaybe Employment System |
| Date | September 3rd, 2025 |
| Status | Draft |
| Version | 1.0 |
| Prepared for | Kasetsart University - Software and Knowledge Engineering (SKE) and Computer Engineering (CPE) Programs |
| Reference | SRS_HireMeMaybe_V1.0_Sep_2025 |

**Disclaimer:**
This document is provided for the HireMeMaybe employment system development project. It remains the intellectual property of the development team and Kasetsart University. Unauthorized modification, distribution or misrepresentation is prohibited.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [System Features and Functional Requirements](#3-system-features-and-functional-requirements)
4. [External Interface Requirements](#4-external-interface-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Other Requirements](#6-other-requirements)

## Glossary

| Term | Definition |
|------|------------|
| CPSK | Refers to both CPE and SKE students and alumni |
| CPE | Computer Engineering |
| SKE | Software and Knowledge Engineering |
| KU | Kasetsart University |
| Admin | System administrators responsible for verification and management |
| Company Profile | A dedicated page describing a company, including branding, dashboard, phone, and email |
| Verified Company | Entities who have passed the admin's validation checks |
| @ku.th | KU organization email domain |

## 1. Introduction

### 1.1. Purpose

This Software Requirements Specification (SRS) document provides a comprehensive description of the HireMeMaybe employment system to be developed for Kasetsart University's Software and Knowledge Engineering (SKE) and Computer Engineering (CPE) programs. The document details the functional and non-functional requirements for the platform, which aims to create a centralized hub for job and internship opportunities tailored specifically for KU's CPSK students.

This SRS will serve as the foundation for the system design and development phases, ensuring that all stakeholders have a clear understanding of what the system will do and how it will operate.

### 1.2. Document Conventions

This document follows these conventions:

| Term | Description |
|------|-------------|
| SHALL | Refers to a mandatory requirement that must be fulfilled during development |
| SHOULD | Indicates a desirable requirement that should be implemented if resources permit |
| MAY | Refers to an optional requirement that could be implemented in future phases |
| TBD | To Be Determined, indicates information that is not yet available |

Requirements are categorized as follows:

| Requirement Number | Description |
|-------------------|-------------|
| FR-XX | Functional Requirements |
| NFR-XX | Non-Functional Requirements |
| IR-XX | Interface Requirements |
| DR-XX | Data Requirements |
| SR-XX | Security Requirements |

### 1.3. Intended Audience

This document is intended for the following stakeholders:

| Stakeholder | Role |
|------------|------|
| Kasetsart University Administration | Officials who will review and approve the requirements |
| SKE and CPE Department Staff | Academic department representatives |
| Development Team | The 4-person team who will design and implement the system |
| CPSK Students | Primary end users of the system |
| Corporate Partners | Companies who will post job opportunities |
| System Administrators | Who will maintain and support the system |

### 1.4. Project Scope

The HireMeMaybe platform is designed to serve as a dedicated employment system for students in the Software and Knowledge Engineering (SKE) and Computer Engineering (CPE) programs at Kasetsart University.

#### In Scope

The platform will include the following key components:

- **User Management System**: Registration and profile management for CPSK students/alumni, companies, administrators, and KU visitors
- **Job Posting Management System**: Creation, publishing, and search for job opportunities with technical field categorization
- **Company Profile System**: Dedicated pages for companies with branding and detailed information
- **Verification and Trust System**: Admin verification for companies and reporting mechanisms
- **Search and Filter System**: Advanced filtering by technical specializations, location, salary, and other criteria
- **Application Management**: Job application tracking and history
- **Administrative Tools**: User management, content moderation, and system monitoring

#### Out of Scope

The following items are explicitly excluded from this phase:

1. Integration with external job boards
2. Mobile application development (web-responsive only)
3. AI-driven matching algorithms
4. Advanced analytics and reporting
5. International job postings (Thailand-focused)
6. Video interview capabilities

### 1.5. References

This SRS is based on the following documents and sources:

1. HireMeMaybe Project Proposal Document
2. Kasetsart University IT policies and standards
3. Best practices for employment platform development
4. Thailand data protection and privacy regulations

## 2. Overall Description

### 2.1. Product Perspective

The HireMeMaybe platform is a new web-based system designed specifically for Kasetsart University's CPSK students. It operates as a standalone system that interfaces with:

- Kasetsart University's authentication systems
- Email services for notifications
- Company verification databases
- Student information systems

### 2.2. Product Functions

The HireMeMaybe platform will provide the following major functions:

1. **User Registration and Profile Management**
   - CPSK student registration with @ku.th email verification
   - Company registration and profile creation
   - Visitor access for browsing (KU organization members only)
   - Administrator account management

2. **Job Posting and Management**
   - Job creation and publishing by verified companies
   - Job classification by technical fields (frontend, backend, AI/ML, etc.)
   - Job search and filtering capabilities
   - Job status management

3. **Company Verification and Profiles**
   - Company verification process
   - Company profile pages with branding
   - Trust badge system for verified companies

4. **Application Management**
   - Job application submission
   - Application tracking and history
   - Status updates and notifications

5. **Administrative Functions**
   - User management and verification
   - Content moderation
   - System monitoring and reporting
   - Job posting approval

### 2.3. User Classes, Characteristics, and Needs

The platform will serve the following user classes:

#### 1. CPSK Students/Alumni
- **Characteristics**: SKE and CPE students and recent graduates from Kasetsart University
- **Technical Skills**: High technical proficiency in software and computer engineering
- **Primary Needs**: Finding relevant job opportunities, building professional profiles, tracking applications

#### 2. Companies
- **Characteristics**: Thai and international companies seeking CPSK talent
- **Technical Skills**: Varying levels of technical sophistication
- **Primary Needs**: Posting job opportunities, finding qualified candidates, building company brand

#### 3. Administrators
- **Characteristics**: KU staff responsible for platform management
- **Technical Skills**: System administration and moderation capabilities
- **Primary Needs**: User verification, content moderation, system monitoring

#### 4. Visitors
- **Characteristics**: KU organization members with @ku.th email
- **Technical Skills**: Basic digital literacy
- **Primary Needs**: Browsing job opportunities, exploring career options

### 2.4. Operating Environment

The platform will operate in the following environment:

#### Technical Environment
- Web-based application accessible via standard browsers
- Responsive design for desktop, tablet, and mobile access
- Hosting on reliable cloud infrastructure or university servers

#### Hardware Environment
- Standard web servers capable of handling concurrent users
- Database servers for user and job data storage
- Backup and disaster recovery systems

#### Software Environment
- Modern web technologies and frameworks
- Relational database management system
- Email service integration
- Security frameworks for authentication and authorization

#### User Environment
- Various devices including desktops, laptops, tablets, smartphones
- Different browsers and operating systems
- University network and external internet connections

### 2.5. Design and Implementation Constraints

#### Technical Constraints
- Must integrate with KU's existing authentication systems
- Must support @ku.th email verification
- Must be accessible via standard web browsers
- Must function on university network infrastructure

#### Regulatory Constraints
- Must comply with Thai data privacy regulations
- Must adhere to university IT policies
- Must support student data protection requirements

#### Business Constraints
- 12-week development timeline
- 1 million THB budget constraint
- 4-person development team limitation
- Agile development methodology

### 2.6. User Documentation

The following user documentation will be developed:

#### Online Help System
- Context-sensitive help for all functions
- Frequently Asked Questions (FAQs)

#### User Manuals
- CPSK Student User Guide
- Company User Guide
- Administrator User Guide

#### Training Materials
- Video tutorials
- Quick reference guides
- System demonstration materials

### 2.7. Assumptions and Dependencies

#### Assumptions
- KU will provide access to authentication systems
- Companies will comply with job posting policies
- Students will provide accurate profile information
- Adequate technical infrastructure will be available

#### Dependencies
- University IT support and cooperation
- Reliable internet connectivity
- Email service availability
- Student and company participation in the platform

## 3. System Features and Functional Requirements

### 3.1. User Management and Authentication

#### 3.1.1. CPSK Student Registration and Profile Management

| ID | Requirement |
|---|---|
| FR-01 | The system SHALL provide a self-registration process for CPSK students using @ku.th email addresses. |
| FR-02 | The system SHALL verify student email addresses through email confirmation. |
| FR-03 | The system SHALL collect the following information from students: name, student ID, program (SKE/CPE), graduation year, email, phone number, skills, interests, and career preferences. |
| FR-04 | The system SHALL allow students to upload resumes/CVs in PDF or DOCX format. |
| FR-05 | The system SHALL provide a profile completion wizard to guide students through profile creation. |
| FR-06 | The system SHALL allow students to set job preferences including job type, location, salary expectations, and technical specializations. |
| FR-07 | The system SHALL allow students to edit and update their profiles at any time. |
| FR-08 | The system SHALL provide privacy controls for profile visibility. |
| FR-09 | The system SHALL generate shareable profile URLs for students. |

#### 3.1.2. Company Registration and Profile Management

| ID | Requirement |
|---|---|
| FR-10 | The system SHALL provide a registration process for companies including company name, contact information, industry, and company size. |
| FR-11 | The system SHALL require company verification through submitted documentation. |
| FR-12 | The system SHALL allow companies to create detailed profile pages with logo, banner, description, and company culture information. |
| FR-13 | The system SHALL provide a dashboard for companies to manage job postings and view applicants. |
| FR-14 | The system SHALL display verified company badges for trusted employers. |
| FR-15 | The system SHALL allow companies to upload supplementary documents for verification. |

#### 3.1.3. Visitor Access

| ID | Requirement |
|---|---|
| FR-16 | The system SHALL allow visitors with @ku.th email addresses to browse job listings. |
| FR-17 | The system SHALL restrict visitor access to browsing only (no application capabilities). |
| FR-18 | The system SHALL provide visitor registration for enhanced browsing features. |

#### 3.1.4. Administrator User Management

| ID | Requirement |
|---|---|
| FR-19 | The system SHALL provide administrative interfaces for user management. |
| FR-20 | The system SHALL allow administrators to verify company registrations. |
| FR-21 | The system SHALL provide tools for content moderation and job posting approval. |
| FR-22 | The system SHALL maintain audit logs of administrative actions. |
| FR-23 | The system SHALL allow administrators to manage system settings and configurations. |

#### 3.1.5. Authentication and Authorization

| ID | Requirement |
|---|---|
| FR-24 | The system SHALL implement secure authentication with username/password and email verification. |
| FR-25 | The system SHALL enforce strong password policies. |
| FR-26 | The system SHALL implement role-based access control for different user types. |
| FR-27 | The system SHALL provide session management with appropriate timeout settings. |
| FR-28 | The system SHALL maintain access logs for security monitoring. |

### 3.2. Job Posting and Management

#### 3.2.1. Job Creation and Publishing

| ID | Requirement |
|---|---|
| FR-29 | The system SHALL provide a structured job posting form for companies. |
| FR-30 | The system SHALL support job categorization by technical fields (frontend, backend, AI/ML, cybersecurity, data science, DevOps, etc.). |
| FR-31 | The system SHALL allow specification of job requirements including skills, experience level, education, and qualifications. |
| FR-32 | The system SHALL support different job types (internship, full-time, part-time). |
| FR-33 | The system SHALL allow companies to set application deadlines and job posting expiration dates. |
| FR-34 | The system SHALL require admin approval for job postings before publication. |

#### 3.2.2. Job Search and Filtering

| ID | Requirement |
|---|---|
| FR-35 | The system SHALL provide a comprehensive search interface for job seekers. |
| FR-36 | The system SHALL support filtering by technical categories, location, salary, job type, and company. |
| FR-37 | The system SHALL provide keyword search functionality across job titles and descriptions. |
| FR-38 | The system SHALL display search results with relevant job information and company details. |
| FR-39 | The system SHALL allow users to save searches and job listings. |

#### 3.2.3. Job Application Process

| ID | Requirement |
|---|---|
| FR-40 | The system SHALL allow CPSK students to apply for jobs through the platform. |
| FR-41 | The system SHALL provide an application form with resume attachment capability. |
| FR-42 | The system SHALL allow students to include cover letters with applications. |
| FR-43 | The system SHALL track application status and provide updates to students. |
| FR-44 | The system SHALL notify companies of new applications. |

#### 3.2.4. Application History and Tracking

| ID | Requirement |
|---|---|
| FR-45 | The system SHALL maintain a history of job applications for each student. |
| FR-46 | The system SHALL provide application status tracking (submitted, reviewed, accepted, rejected). |
| FR-47 | The system SHALL allow students to view and manage their application history. |
| FR-48 | The system SHALL provide companies with applicant management tools. |

### 3.3. Company Profile and Verification System

#### 3.3.1. Company Profile Management

| ID | Requirement |
|---|---|
| FR-49 | The system SHALL provide dedicated profile pages for each registered company. |
| FR-50 | The system SHALL allow companies to upload logos, banners, and company images. |
| FR-51 | The system SHALL display company information including description, size, industry, and location. |
| FR-52 | The system SHALL show all active job postings from each company on their profile page. |
| FR-53 | The system SHALL provide contact information and social media links for companies. |

#### 3.3.2. Verification and Trust System

| ID | Requirement |
|---|---|
| FR-54 | The system SHALL implement a company verification process requiring documentation submission. |
| FR-55 | The system SHALL allow administrators to review and approve company verifications. |
| FR-56 | The system SHALL display verification badges for approved companies. |
| FR-57 | The system SHALL provide a reporting system for users to flag suspicious activities. |
| FR-58 | The system SHALL allow administrators to investigate and respond to reports. |

### 3.4. Administrative Functions

#### 3.4.1. User Management

| ID | Requirement |
|---|---|
| FR-59 | The system SHALL provide comprehensive user management tools for administrators. |
| FR-60 | The system SHALL allow administrators to view, edit, and manage user accounts. |
| FR-61 | The system SHALL provide tools for user verification and account activation. |
| FR-62 | The system SHALL allow administrators to suspend or deactivate problematic accounts. |

#### 3.4.2. Content Moderation

| ID | Requirement |
|---|---|
| FR-63 | The system SHALL provide tools for moderating job postings and user content. |
| FR-64 | The system SHALL require administrative approval for new job postings. |
| FR-65 | The system SHALL allow administrators to edit or remove inappropriate content. |
| FR-66 | The system SHALL maintain logs of all moderation activities. |

#### 3.4.3. System Monitoring and Reporting

| ID | Requirement |
|---|---|
| FR-67 | The system SHALL provide administrative dashboards for system monitoring. |
| FR-68 | The system SHALL generate reports on user registrations, job postings, and applications. |
| FR-69 | The system SHALL provide analytics on system usage and performance. |
| FR-70 | The system SHALL allow administrators to export data for analysis. |

### 3.5. Notification System

#### 3.5.1. Email Notifications

| ID | Requirement |
|---|---|
| FR-71 | The system SHALL send email notifications for important events and updates. |
| FR-72 | The system SHALL support customizable email templates. |
| FR-73 | The system SHALL allow users to configure notification preferences. |
| FR-74 | The system SHALL send notifications for application status changes. |

#### 3.5.2. In-App Notifications

| ID | Requirement |
|---|---|
| FR-75 | The system SHALL provide an in-app notification system. |
| FR-76 | The system SHALL display real-time notifications for important events. |
| FR-77 | The system SHALL maintain a notification history for users. |
| FR-78 | The system SHALL allow users to manage and clear notifications. |

## 4. External Interface Requirements

### 4.1. User Interfaces

The system shall provide user interfaces for the following user types:

#### 1. CPSK Students
- Registration and profile management interface
- Job search and application interface
- Dashboard for tracking applications and saved jobs
- Notification and messaging interface

#### 2. Companies
- Registration and company profile management interface
- Job posting and management interface
- Applicant review and management interface
- Company dashboard for analytics

#### 3. Administrators
- User management interface
- Content moderation interface
- System monitoring and reporting interface
- Configuration management interface

#### 4. Visitors
- Job browsing interface
- Company profile viewing interface
- Registration prompts for enhanced features

All user interfaces shall adhere to the following requirements:
- Responsive design for desktop and mobile devices
- Consistent navigation and design patterns
- Accessibility compliance (WCAG 2.1)
- Context-sensitive help and guidance

### 4.2. Hardware Interfaces

The system shall interface with:
- Web servers for application hosting
- Database servers for data storage
- Email servers for notification delivery
- Backup systems for data protection

### 4.3. Software Interfaces

The system shall interface with:
- Kasetsart University authentication systems
- Email service providers
- File storage systems for document management
- Web browsers for client access

### 4.4. Communications Interfaces

The system shall support:
- HTTP/HTTPS for web communications
- SMTP for email delivery
- JSON for data exchange
- RESTful APIs for system integration

## 5. Non-Functional Requirements

### 5.1. Performance Requirements

#### 5.1.1. Response Time

| ID | Requirement |
|---|---|
| NFR-01 | The system SHALL provide page load times of less than 3 seconds under normal load conditions. |
| NFR-02 | The system SHALL provide search results within 2 seconds for standard queries. |
| NFR-03 | The system SHALL process job applications within 1 second. |

#### 5.1.2. Throughput

| ID | Requirement |
|---|---|
| NFR-04 | The system SHALL support at least 500 concurrent users during normal operations. |
| NFR-05 | The system SHALL support at least 1,000 concurrent users during peak periods. |
| NFR-06 | The system SHALL process at least 50 job applications per minute during peak periods. |

#### 5.1.3. Scalability

| ID | Requirement |
|---|---|
| NFR-07 | The system SHALL be designed to scale to support 10,000 registered CPSK students. |
| NFR-08 | The system SHALL support at least 1,000 registered companies. |
| NFR-09 | The system SHALL support at least 5,000 active job postings. |

### 5.2. Security Requirements

#### 5.2.1. Authentication and Authorization

| ID | Requirement |
|---|---|
| NFR-10 | The system SHALL implement secure authentication mechanisms. |
| NFR-11 | The system SHALL enforce strong password policies. |
| NFR-12 | The system SHALL implement role-based access control. |
| NFR-13 | The system SHALL maintain detailed access logs. |

#### 5.2.2. Data Protection

| ID | Requirement |
|---|---|
| NFR-14 | The system SHALL encrypt sensitive data at rest and in transit. |
| NFR-15 | The system SHALL implement secure data storage practices. |
| NFR-16 | The system SHALL provide data backup and recovery mechanisms. |

### 5.3. Reliability and Availability

| ID | Requirement |
|---|---|
| NFR-17 | The system SHALL maintain 99% availability during standard operating hours. |
| NFR-18 | The system SHALL implement fault tolerance mechanisms. |
| NFR-19 | The system SHALL provide automated backup procedures. |

### 5.4. Usability and Accessibility

| ID | Requirement |
|---|---|
| NFR-20 | The system SHALL provide an intuitive and user-friendly interface. |
| NFR-21 | The system SHALL implement responsive design for various devices. |
| NFR-22 | The system SHALL comply with accessibility standards (WCAG 2.1). |
| NFR-23 | The system SHALL provide context-sensitive help and guidance. |

### 5.5. Maintainability and Portability

| ID | Requirement |
|---|---|
| NFR-24 | The system SHALL be designed with modular architecture for easy maintenance. |
| NFR-25 | The system SHALL include comprehensive documentation. |
| NFR-26 | The system SHALL implement automated testing with adequate code coverage. |

## 6. Other Requirements

### 6.1. Legal and Compliance Requirements

The system shall comply with:
- Thai data protection regulations
- Kasetsart University IT policies
- Student privacy requirements
- Employment law regulations

### 6.2. Training Requirements

The system shall include provisions for:
- Administrator training on system management
- User training materials and documentation
- Online help and tutorial systems
- Train-the-trainer programs for university staff

### 6.3. Implementation Timeline

The system development shall follow this timeline:
- Week 1-3: Planning and requirements finalization
- Week 4: UI/UX design
- Week 5: Technical setup and database design
- Week 6-7: Authentication and profile management
- Week 7-8: Job search and posting features
- Week 8: Application management
- Week 9-10: Admin features and testing
- Week 10-11: Final testing and deployment preparation

### 6.4. Budget Constraints

The total project budget is limited to 1 million Thai Baht, allocated as follows:
- UI/UX Design: 120,000 THB (12%)
- Frontend Development: 300,000 THB (30%)
- Backend Development: 250,000 THB (25%)
- Admin & Verification Tools: 100,000 THB (10%)
- Testing & Quality Assurance: 50,000 THB (5%)
- Project Management & Documentation: 60,000 THB (6%)
- Marketing & Promotion: 30,000 THB (3%)
- Contingency: 90,000 THB (9%)

---

**Document Version:** 1.0  
**Last Updated:** September 3rd, 2025  
**Prepared by:** HireMeMaybe Development Team  
**Approved by:** Kasetsart University Administration