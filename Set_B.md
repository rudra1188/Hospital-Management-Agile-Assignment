SET B – HOSPITAL MANAGEMENT SYSTEM
1. Acceptance Criteria

Acceptance criteria define the conditions that must be satisfied for a user story to be accepted.

US01 – Patient Registration
Given a patient is on the registration page, When the patient enters valid details and clicks Register, Then a new patient account should be created successfully.
Given a patient enters invalid details, When the registration form is submitted, Then an error message should be displayed.
US02 – Patient Login
Given a patient has a registered account, When the patient enters valid login credentials, Then the patient should successfully log in.
Given a patient enters an incorrect password, When the patient clicks Login, Then an error message should be displayed.
US03 – Book Appointment
Given a patient is logged into the system, When the patient selects a doctor and an available time slot, Then the appointment should be booked successfully.
Given a selected time slot is unavailable, When the patient tries to book it, Then the system should display an appropriate message.
US04 – Doctor Management
Given the admin is logged into the system, When the admin enters doctor details and clicks Add Doctor, Then the doctor should be added successfully.
Given a doctor record exists, When the admin updates the details, Then the updated information should be saved.
US05 – Patient Medical Records
Given a doctor is logged into the system, When the doctor opens a patient's medical record, Then the patient's medical history should be displayed.
Given a doctor updates a patient's medical record, When the doctor saves the changes, Then the updated record should be stored successfully.
US06 – Billing and Payment
Given a patient has received hospital services, When the billing details are entered, Then the system should generate a bill.
Given a patient makes a successful payment, When the transaction is completed, Then the payment status should be updated to Paid.
2. Definition of Ready (DoR)

Definition of Ready is a checklist that ensures a user story has all the necessary information before development begins.

DoR Checklist
The user story must be clearly written.
Requirements must be understood by the development team.
Acceptance criteria must be defined.
The user story must be prioritized by the Product Owner.
Required resources and information must be available.
Dependencies on other tasks must be identified.
The development effort must be estimated.
3. Definition of Done (DoD)

Definition of Done is a checklist that ensures a user story is completed successfully.

DoD Checklist
All requirements must be implemented.
All acceptance criteria must be satisfied.
Code review must be completed.
Unit testing must be successful.
Integration testing must be completed.
No critical bugs should remain unresolved.
Quality assurance testing must be completed.
Technical documentation must be updated.
Product Owner must approve the completed user story.
