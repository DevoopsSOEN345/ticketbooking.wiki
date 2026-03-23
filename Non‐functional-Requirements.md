# Non-Functional Requirements

The following non-functional requirements define the quality attributes and constraints of the system.

| NFR ID | Category | Related US | Non-Functional Requirement |
|--------|----------|------------|----------------------------|
| NFR-1  | Performance | US-003 | The system shall load the event list within 3 seconds under normal network conditions. |
| NFR-2  | Performance | US-004 | The system shall update filtered event results within 1 second of a filter being applied. |
| NFR-3  | Performance | US-006 | The system shall dispatch confirmation notifications within 30 seconds of a triggering action. |
| NFR-4  | Scalability | US-003 | The system shall support pagination or lazy loading to handle event lists exceeding 100 records without degradation in performance. |
| NFR-5  | Scalability | US-001, US-002 | The system shall support concurrent user registrations without data corruption or race conditions. |
| NFR-6  | Security | US-001, US-002 | The system shall hash all user passwords using a recognized secure hashing algorithm (e.g., bcrypt, Argon2) before storage. |
| NFR-7  | Security | US-001, US-002 | The system shall enforce a minimum password length and complexity policy during registration. |
| NFR-8  | Security | US-005, US-007, US-008, US-009 | The system shall enforce role-based access control (RBAC) to restrict admin features from non-admin users. |
| NFR-9  | Security | US-005 | The system shall validate resource ownership server-side before processing any cancellation request. |
| NFR-10 | Security | US-001, US-002 | The system shall transmit all user data over encrypted connections (HTTPS/TLS). |
| NFR-11 | Reliability | US-006 | The system shall ensure that a notification delivery failure does not cause the primary transaction (registration, reservation, cancellation) to fail or roll back. |
| NFR-12 | Reliability | US-006 | The system shall implement a retry mechanism for failed notification deliveries. |
| NFR-13 | Reliability | US-003, US-004 | The system shall display a user-friendly error message in the event of a failed API call, without exposing internal system details. |
| NFR-14 | Availability | US-003, US-004, US-005 | The system shall maintain a minimum uptime of 99.5% for all user-facing features. |
| NFR-15 | Maintainability | US-006 | The system shall log all notification events, including successes and failures, to a centralized logging service for monitoring and debugging. |
| NFR-16 | Maintainability | US-007, US-008, US-009 | The system shall log all admin actions (event creation, edits, and cancellations) in an audit trail for accountability. |
| NFR-17 | Maintainability | US-005 | The system shall log all reservation cancellation actions in an audit trail. |
| NFR-18 | Usability | US-001, US-002 | The system shall display inline validation error messages on registration forms without requiring a full page reload. |
| NFR-19 | Usability | US-003, US-004, US-005 | The system shall display loading indicators for all operations that may take longer than 500 milliseconds. |
| NFR-20 | Usability | US-005, US-009 | The system shall require explicit user or admin confirmation before executing any irreversible action such as cancellation. |
| NFR-21 | Usability | US-004 | The system shall preserve applied filter state when the user navigates back to the event list. |
| NFR-22 | Testability | US-001, US-002 | The system's registration logic shall be covered by unit tests for input validation and duplicate detection. |
| NFR-23 | Testability | US-003, US-004 | The system's event retrieval and filtering logic shall be covered by backend unit tests and frontend rendering tests. |
| NFR-24 | Testability | US-005, US-007, US-008, US-009 | The system's authorization logic shall be covered by tests verifying both authorized and unauthorized access scenarios. |
| NFR-25 | Testability | US-006 | The system's notification service shall be testable using mock providers for email and SMS without triggering real sends. |
| NFR-26 | Compliance | US-001, US-002, US-006 | The system shall handle and store personal user data (name, email, phone number) in compliance with applicable data privacy regulations (e.g., GDPR, PIPEDA). |
| NFR-27 | Compliance | US-006 | The system shall allow users to specify their preferred notification channel in accordance with user consent requirements. |
| NFR-28 | Interoperability | US-006 | The system shall integrate with third-party email service providers (e.g., SendGrid, Mailgun) via standard API interfaces. |
| NFR-29 | Interoperability | US-006 | The system shall integrate with third-party SMS service providers (e.g., Twilio) via standard API interfaces. |
| NFR-30 | Recoverability | US-007, US-008, US-009 | The system shall support soft deletion and status-based state management for events to allow data recovery without permanent loss. |