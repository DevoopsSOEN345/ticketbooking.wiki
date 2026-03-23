# Test Case Design

The following test cases are derived from the acceptance criteria of each user story.

---

## Epic 1 — User Account Registration

### US-001: Register with Email

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-001-01 | Successful registration with valid email | No existing account with the email | 1. Open registration form. 2. Enter valid name, email, and password. 3. Submit form. | Account is created. Success confirmation message is displayed. | Positive |
| TC-001-02 | Registration form displays all required fields | User navigates to registration page | 1. Open registration form. | Form displays name, email, and password fields. | Positive |
| TC-001-03 | Registration fails with invalid email format | None | 1. Open registration form. 2. Enter name and password. 3. Enter malformed email (e.g., "user@"). 4. Submit form. | Validation error is shown. Account is not created. | Negative |
| TC-001-04 | Registration fails with empty name field | None | 1. Open registration form. 2. Leave name blank. 3. Enter valid email and password. 4. Submit form. | Validation error is shown for the name field. Account is not created. | Negative |
| TC-001-05 | Registration fails with empty email field | None | 1. Open registration form. 2. Leave email blank. 3. Enter valid name and password. 4. Submit form. | Validation error is shown for the email field. Account is not created. | Negative |
| TC-001-06 | Registration fails with empty password field | None | 1. Open registration form. 2. Enter valid name and email. 3. Leave password blank. 4. Submit form. | Validation error is shown for the password field. Account is not created. | Negative |
| TC-001-07 | Registration fails with duplicate email | An account with the same email already exists | 1. Open registration form. 2. Enter the same email as an existing account. 3. Enter valid name and password. 4. Submit form. | Error message indicates email is already in use. Account is not created. | Negative |
| TC-001-08 | Password is stored securely | Valid registration data entered | 1. Complete a valid registration. 2. Query the database for the stored user record. | Password is stored as a hash, not in plain text. | Security |
| TC-001-09 | Registration with all fields empty | None | 1. Open registration form. 2. Submit without entering any data. | Validation errors are shown for all required fields. Account is not created. | Negative |
| TC-001-10 | Registration with whitespace-only name | None | 1. Open registration form. 2. Enter whitespace as name. 3. Enter valid email and password. 4. Submit form. | Validation error is shown. Account is not created. | Negative |

---

### US-002: Register with Phone Number

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-002-01 | Successful registration with valid phone number | No existing account with the phone number | 1. Select phone registration option. 2. Enter valid name, phone number, and password. 3. Submit form. | Account is created. Success confirmation message is displayed. | Positive |
| TC-002-02 | Phone registration option is visible on registration page | User navigates to registration page | 1. Open registration page. | Phone registration option is displayed alongside email registration. | Positive |
| TC-002-03 | Registration fails with invalid phone number format | None | 1. Select phone registration option. 2. Enter malformed phone number (e.g., "12abc"). 3. Submit form. | Validation error is shown. Account is not created. | Negative |
| TC-002-04 | Registration fails with duplicate phone number | An account with the same phone number already exists | 1. Select phone registration option. 2. Enter an already-registered phone number. 3. Submit form. | Error message indicates the phone number is already in use. Account is not created. | Negative |
| TC-002-05 | Registration fails with empty phone number field | None | 1. Select phone registration option. 2. Leave phone number blank. 3. Submit form. | Validation error is shown for the phone number field. Account is not created. | Negative |
| TC-002-06 | Registration accepts valid international phone number with country code | None | 1. Select phone registration option. 2. Enter a valid international number (e.g., +1-514-000-0000). 3. Submit form. | Account is created successfully. | Positive |
| TC-002-07 | Password is stored securely for phone-registered account | Valid phone registration data entered | 1. Complete a valid phone registration. 2. Query the database for the stored user record. | Password is stored as a hash, not in plain text. | Security |
| TC-002-08 | Success confirmation message is displayed after phone registration | None | 1. Complete a valid phone registration. | Success confirmation message is displayed to the user. | Positive |

---

## Epic 2 — Browse Events

### US-003: View List of Available Events

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-003-01 | Events page displays a list of available events | At least one upcoming event exists | 1. Navigate to the events page. | List of available/upcoming events is displayed. | Positive |
| TC-003-02 | Each event card displays required details | At least one event exists | 1. Navigate to the events page. 2. Inspect an event card. | Event card shows title, date, location, category, and availability. | Positive |
| TC-003-03 | Empty-state message is shown when no events are available | No events exist in the database | 1. Navigate to the events page. | A clear empty-state message is displayed. No event cards are shown. | Positive |
| TC-003-04 | Loading indicator is shown while events are fetched | Events page is not yet loaded | 1. Navigate to the events page. 2. Observe UI before data loads. | A loading indicator is visible while events are being retrieved. | Positive |
| TC-003-05 | Error message is shown when event retrieval fails | Backend is unavailable or returns an error | 1. Navigate to the events page while the API is unreachable. | A user-friendly error message is displayed. App does not crash. | Negative |
| TC-003-06 | Past or cancelled events are not displayed in the list | Past and cancelled events exist in the database | 1. Navigate to the events page. | Only upcoming and available events are displayed. | Positive |
| TC-003-07 | Event list loads within acceptable time | Normal network conditions | 1. Navigate to the events page. 2. Measure load time. | Event list loads within 3 seconds. | Performance |

---

## Epic 3 — Search and Filter Events

### US-004: Search and Filter Events

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-004-01 | Filter events by date returns correct results | Events with different dates exist | 1. Navigate to events page. 2. Select a specific date filter. | Only events matching the selected date are displayed. | Positive |
| TC-004-02 | Filter events by location returns correct results | Events with different locations exist | 1. Navigate to events page. 2. Select a specific location filter. | Only events matching the selected location are displayed. | Positive |
| TC-004-03 | Filter events by category returns correct results | Events with different categories exist | 1. Navigate to events page. 2. Select a specific category filter. | Only events matching the selected category are displayed. | Positive |
| TC-004-04 | Multiple filters applied simultaneously return correct results | Events with varied date, location, and category exist | 1. Navigate to events page. 2. Apply date, location, and category filters together. | Only events matching all selected criteria are displayed. | Positive |
| TC-004-05 | Clear filters action restores full event list | Filters are currently applied | 1. Apply one or more filters. 2. Click the clear filters action. | All available events are displayed. Filter controls are reset. | Positive |
| TC-004-06 | No-results message is shown when filters match no events | Filters are applied that match no existing events | 1. Apply a filter combination that yields no matches. | A no-results message is displayed. No event cards are shown. | Negative |
| TC-004-07 | Event list updates immediately upon filter change | Events page is loaded | 1. Apply a filter. 2. Observe the event list. | Event list updates to reflect the filter without requiring a page reload. | Positive |
| TC-004-08 | Filter state is preserved on back navigation | Filters are applied | 1. Apply a filter. 2. Select an event. 3. Navigate back. | Previously applied filters remain active. | Positive |

---

## Epic 4 — Reservation Management

### US-005: Cancel Reservation

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-005-01 | Authenticated user can view their reservations | User has at least one existing reservation | 1. Log in as a user. 2. Navigate to My Reservations. | List of user's reservations is displayed. | Positive |
| TC-005-02 | Cancel button is visible for eligible reservations | User has an active reservation | 1. Log in as a user. 2. Navigate to My Reservations. | A cancel action is visible for each active reservation. | Positive |
| TC-005-03 | Confirmation dialog appears before cancellation | User has an active reservation | 1. Click the cancel button on a reservation. | A confirmation dialog is displayed asking the user to confirm. | Positive |
| TC-005-04 | Reservation is cancelled after user confirms | Confirmation dialog is displayed | 1. Click confirm in the cancellation dialog. | Reservation status is updated to cancelled. Success message is displayed. | Positive |
| TC-005-05 | Reservation is not cancelled if user dismisses confirmation dialog | Confirmation dialog is displayed | 1. Click cancel/dismiss in the confirmation dialog. | Reservation remains active. No changes are made. | Positive |
| TC-005-06 | Event seat count is updated after reservation cancellation | User cancels an active reservation for a capacity-based event | 1. Note available seats before cancellation. 2. Cancel the reservation. 3. Check available seat count. | Event's available seat count increases by 1. | Positive |
| TC-005-07 | User cannot cancel a reservation that belongs to another user | Two user accounts exist with separate reservations | 1. Log in as User A. 2. Attempt to cancel a reservation belonging to User B via API. | Request is rejected with an authorization error. Reservation remains unchanged. | Security |
| TC-005-08 | Cancellation success message is shown after successful cancellation | User confirms cancellation | 1. Complete a reservation cancellation. | A success message is displayed to the user. | Positive |
| TC-005-09 | My Reservations page shows no reservations when none exist | User has no reservations | 1. Log in. 2. Navigate to My Reservations. | An appropriate empty-state message is displayed. | Positive |
| TC-005-10 | Unauthenticated user cannot access My Reservations | User is not logged in | 1. Attempt to navigate to My Reservations without logging in. | User is redirected to login page. | Security |

---

## Epic 5 — Notifications

### US-006: Receive Confirmation via Email or SMS

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-006-01 | Confirmation notification is sent after successful registration | User completes registration | 1. Register a new account. | A confirmation notification is delivered to the user's email or phone. | Positive |
| TC-006-02 | Confirmation notification is sent after reservation creation | User creates a reservation | 1. Log in and create a reservation for an event. | A confirmation notification with event details is delivered. | Positive |
| TC-006-03 | Confirmation notification is sent after reservation cancellation | User cancels a reservation | 1. Log in and cancel an existing reservation. | A cancellation confirmation notification is delivered to the user. | Positive |
| TC-006-04 | Notification is delivered via email when email is selected channel | User's notification preference is set to email | 1. Trigger a notifiable action. | Notification is received at the user's registered email address. | Positive |
| TC-006-05 | Notification is delivered via SMS when SMS is selected channel | User's notification preference is set to SMS | 1. Trigger a notifiable action. | Notification is received at the user's registered phone number. | Positive |
| TC-006-06 | Notification content includes relevant event details and status | User triggers a notifiable action | 1. Trigger a notifiable action. 2. Inspect received notification. | Notification includes event title, date, location, and current status. | Positive |
| TC-006-07 | Transaction completes successfully even if notification delivery fails | Notification provider is unavailable | 1. Simulate a notification provider failure. 2. Trigger a notifiable action. | Primary transaction completes successfully. Failure is logged. App does not crash. | Negative |
| TC-006-08 | Notification delivery failure is logged | Notification provider is unavailable | 1. Simulate a notification failure. 2. Trigger a notifiable action. | Failure is recorded in the system log with relevant details. | Negative |

---

## Epic 6 — Admin Event Management

### US-007: Admin Adds a New Event

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-007-01 | Admin can access the Create Event form | User is logged in as admin | 1. Log in as admin. 2. Navigate to the Create Event page. | Create Event form is displayed with all required fields. | Positive |
| TC-007-02 | Admin successfully creates a new event with valid data | Admin is on the Create Event form | 1. Fill in all required fields (title, date, location, category, capacity). 2. Submit the form. | Event is saved. It appears in the public event listing. | Positive |
| TC-007-03 | Event creation fails when required fields are missing | Admin is on the Create Event form | 1. Leave one or more required fields blank. 2. Submit the form. | Validation errors are displayed. Event is not created. | Negative |
| TC-007-04 | Event creation fails with invalid date format | Admin is on the Create Event form | 1. Enter an invalid date value. 2. Submit the form. | Validation error is shown for the date field. Event is not created. | Negative |
| TC-007-05 | Non-admin user cannot access the Create Event form | User is logged in without admin role | 1. Attempt to navigate to the Create Event page. | Access is denied. User sees an authorization error or is redirected. | Security |
| TC-007-06 | Unauthenticated user cannot access the Create Event form | User is not logged in | 1. Attempt to navigate to the Create Event page without logging in. | User is redirected to the login page. | Security |
| TC-007-07 | New event appears in the public event listing after creation | Admin creates a new event | 1. Create a valid event as admin. 2. Navigate to the public events page. | The newly created event appears in the event list. | Positive |
| TC-007-08 | Event creation endpoint rejects request from non-admin via API | User is authenticated but not an admin | 1. Send a POST request to the event creation endpoint with a non-admin token. | Request is rejected with a 403 Forbidden response. | Security |

---

### US-008: Admin Edits an Existing Event

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-008-01 | Admin can access the Edit Event form | Admin is logged in and an event exists | 1. Log in as admin. 2. Navigate to the Edit Event page for an existing event. | Edit Event form is displayed, pre-filled with the event's current data. | Positive |
| TC-008-02 | Edit form is pre-populated with existing event data | Admin opens the edit form for an event | 1. Open the Edit Event form. 2. Inspect each field. | All fields display the current event values. | Positive |
| TC-008-03 | Admin successfully updates an event with valid data | Admin is on the Edit Event form | 1. Modify one or more fields with valid values. 2. Submit the form. | Changes are saved. Updated information is reflected in the event listing and details view. | Positive |
| TC-008-04 | Event update fails with invalid data | Admin is on the Edit Event form | 1. Enter an invalid value in a field (e.g., past date). 2. Submit the form. | Validation error is shown. Changes are not saved. | Negative |
| TC-008-05 | Event update fails when required fields are cleared | Admin is on the Edit Event form | 1. Clear a required field. 2. Submit the form. | Validation error is shown. Changes are not saved. | Negative |
| TC-008-06 | Non-admin user cannot access the Edit Event form | User is logged in without admin role | 1. Attempt to navigate to the Edit Event page. | Access is denied. User sees an authorization error or is redirected. | Security |
| TC-008-07 | Edit event endpoint rejects request from non-admin via API | User is authenticated but not an admin | 1. Send a PUT/PATCH request to the edit event endpoint with a non-admin token. | Request is rejected with a 403 Forbidden response. | Security |
| TC-008-08 | Updated event details are reflected in the public event listing | Admin submits valid edits | 1. Edit an event and save. 2. Navigate to the public events page. | Updated event details are visible to users. | Positive |

---

### US-009: Admin Cancels an Event

| TC ID   | Test Case Description | Preconditions | Test Steps | Expected Result | Type |
|---------|-----------------------|---------------|------------|-----------------|------|
| TC-009-01 | Admin can cancel an event from the admin interface | Admin is logged in and an active event exists | 1. Log in as admin. 2. Navigate to event management. 3. Click the cancel action for an event. | Confirmation dialog is displayed. | Positive |
| TC-009-02 | Confirmation dialog is shown before event cancellation | Admin clicks the cancel action | 1. Click the cancel action for an event. | A confirmation dialog is displayed asking the admin to confirm. | Positive |
| TC-009-03 | Event status is updated to cancelled after admin confirms | Admin confirms event cancellation | 1. Confirm the cancellation. | Event status is updated to cancelled in the database. | Positive |
| TC-009-04 | Cancelled event is no longer available for new reservations | An event has been cancelled | 1. Attempt to make a new reservation for the cancelled event. | Reservation is rejected. Event is shown as unavailable. | Negative |
| TC-009-05 | Cancelled event is not permanently deleted from the database | Admin cancels an event | 1. Cancel an event. 2. Query the database for the event record. | Event record still exists with a cancelled status. | Positive |
| TC-009-06 | Affected users are notified when an event is cancelled | Users have reservations for the event being cancelled | 1. Admin cancels an event with existing reservations. | All users with reservations for the event receive a cancellation notification. | Positive |
| TC-009-07 | Cancelled event status is visible in the admin event management view | Admin cancels an event | 1. Navigate to the admin event list after cancellation. | Cancelled event is displayed with a cancelled status indicator. | Positive |
| TC-009-08 | Non-admin user cannot cancel an event | User is logged in without admin role | 1. Attempt to access the event cancellation action. | Access is denied. User sees an authorization error or is redirected. | Security |
| TC-009-09 | Event cancellation endpoint rejects request from non-admin via API | User is authenticated but not an admin | 1. Send a DELETE/PATCH request to the event cancellation endpoint with a non-admin token. | Request is rejected with a 403 Forbidden response. | Security |
| TC-009-10 | Event is not cancelled if admin dismisses the confirmation dialog | Confirmation dialog is displayed | 1. Click cancel/dismiss in the confirmation dialog. | Event status remains unchanged. | Positive |