
# Functional Requirements

The following functional requirements are derived from the project user stories across all epics.

| FR ID | Related US | Functional Requirement |
|-------|------------|------------------------|
| FR-1  | US-001 | The system shall display a registration form with fields for name, email, and password. |
| FR-2  | US-001 | The system shall validate the email address format on the registration form. |
| FR-3  | US-001 | The system shall prevent account creation if the submitted email address is already registered in the system. |
| FR-4  | US-001 | The system shall securely hash and store the user's password upon account creation. |
| FR-5  | US-001 | The system shall create a user account upon successful submission of valid registration data. |
| FR-6  | US-001 | The system shall display a success confirmation message after a user account is successfully created. |
| FR-7  | US-002 | The system shall provide a phone number registration option as an alternative to email registration. |
| FR-8  | US-002 | The system shall display a phone number input field, including country code support, on the phone registration form. |
| FR-9  | US-002 | The system shall validate the format of the phone number entered during registration. |
| FR-10 | US-002 | The system shall prevent account creation if the submitted phone number is already registered in the system. |
| FR-11 | US-002 | The system shall create a user account upon successful submission of valid phone registration data. |
| FR-12 | US-002 | The system shall display a success confirmation message after a user account is successfully created via phone registration. |
| FR-13 | US-003 | The system shall display a list of available and upcoming events to users. |
| FR-14 | US-003 | The system shall display key details for each event, including title, date, location, category, and availability status. |
| FR-15 | US-003 | The system shall display an empty-state message when no events are currently available. |
| FR-16 | US-003 | The system shall display a loading indicator while event data is being retrieved. |
| FR-17 | US-003 | The system shall display an error message if the event list fails to load. |
| FR-18 | US-004 | The system shall provide a filter control allowing users to filter events by date. |
| FR-19 | US-004 | The system shall provide a filter control allowing users to filter events by location. |
| FR-20 | US-004 | The system shall provide a filter control allowing users to filter events by category. |
| FR-21 | US-004 | The system shall allow users to apply multiple filters simultaneously. |
| FR-22 | US-004 | The system shall update the displayed event list in response to the selected filter criteria. |
| FR-23 | US-004 | The system shall provide a clear filters action that restores the full unfiltered event list. |
| FR-24 | US-004 | The system shall display a no-results message when no events match the applied filter criteria. |
| FR-25 | US-005 | The system shall display a list of reservations belonging to the currently authenticated user. |
| FR-26 | US-005 | The system shall provide a cancel action for each reservation owned by the user. |
| FR-27 | US-005 | The system shall present a confirmation dialog to the user before processing a reservation cancellation. |
| FR-28 | US-005 | The system shall update the reservation status to cancelled in the database upon confirmed cancellation. |
| FR-29 | US-005 | The system shall update the event's available seat count when a reservation is cancelled. |
| FR-30 | US-005 | The system shall display a cancellation success message after a reservation is successfully cancelled. |
| FR-31 | US-005 | The system shall prevent users from cancelling reservations that do not belong to them. |
| FR-32 | US-006 | The system shall send a confirmation notification to the user after applicable actions, including reservation creation, reservation cancellation, and account registration. |
| FR-33 | US-006 | The system shall deliver confirmation notifications via the user's selected channel (email or SMS). |
| FR-34 | US-006 | The system shall include relevant event details and the current status in all confirmation notifications. |
| FR-35 | US-006 | The system shall log notification delivery failures without interrupting or rolling back the associated transaction. |
| FR-36 | US-007 | The system shall provide a Create Event form accessible only to users with an admin role. |
| FR-37 | US-007 | The system shall require admin users to provide event details including title, date, location, category, and capacity when creating a new event. |
| FR-38 | US-007 | The system shall validate all required fields and data formats before saving a new event. |
| FR-39 | US-007 | The system shall restrict access to the event creation feature to authenticated users with admin privileges. |
| FR-40 | US-007 | The system shall persist the new event to the database and display it in the public event listing upon successful creation. |
| FR-41 | US-008 | The system shall provide an Edit Event form accessible only to admin users, pre-populated with the existing event's data. |
| FR-42 | US-008 | The system shall allow admin users to modify event fields such as date, location, and category. |
| FR-43 | US-008 | The system shall validate updated event data before persisting changes to the database. |
| FR-44 | US-008 | The system shall restrict access to the event editing feature to authenticated users with admin privileges. |
| FR-45 | US-008 | The system shall save the updated event information and reflect the changes in the event listing and event details view. |
| FR-46 | US-009 | The system shall provide a cancel action for each event in the admin event management interface. |
| FR-47 | US-009 | The system shall present a confirmation dialog to the admin before processing an event cancellation. |
| FR-48 | US-009 | The system shall mark a cancelled event with a cancelled status (soft cancel) rather than permanently deleting it. |
| FR-49 | US-009 | The system shall prevent new reservations from being made for events with a cancelled status. |
| FR-50 | US-009 | The system shall notify users with existing reservations when an event is cancelled by an admin. |
| FR-51 | US-009 | The system shall restrict the event cancellation action to authenticated users with admin privileges. |
| FR-52 | US-009 | The system shall display the cancelled status of an event in the admin event management view. |