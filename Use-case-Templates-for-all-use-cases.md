# Use Case Templates

## 1. Use Case: Update Personal Info
- **Name**: Update Personal Info
- **Brief Description**: This use case enables an artist to modify and update their personal information within the system to ensure accuracy and relevance.
- **Actors**: Artist
- **Preconditions**: The artist must be registered and logged into the system.
- **Basic Flow**:
  1. The artist logs into the system.
  2. The system displays the artist's current personal information.
  3. The artist modifies the desired fields (e.g., name, contact details).
  4. The artist submits the updated information.
  5. The system validates and saves the changes.
  6. The system confirms the successful update to the artist.
- **Alternate Flows**:
  - If the artist only partially updates the information, the system saves the changes and prompts for any missing optional fields.
- **Exception Flows**:
  - If the artist leaves required fields blank, the system displays an error and requests completion.
  - If the data format is invalid (e.g., wrong email), the system prompts for correction.
- **Post Conditions**: The artist's personal information is updated and stored in the database.

## 2. Use Case: Report Well-being
- **Name**: Report Well-being
- **Brief Description**: This use case allows an artist to submit their well-being status to the system, which may be shared with relevant parties for monitoring purposes.
- **Actors**: Artist
- **Preconditions**: The artist must be registered and logged into the system.
- **Basic Flow**:
  1. The artist logs into the system.
  2. The artist navigates to the well-being reporting section.
  3. The artist enters their well-being status (e.g., healthy, unwell).
  4. The artist submits the report.
  5. The system records the report and notifies the Health Ministry if applicable.
  6. The system confirms the submission to the artist.
- **Alternate Flows**:
  - If the artist chooses not to submit, the system may save a default status and prompt later.
- **Exception Flows**:
  - If the submission fails due to network issues, the system displays an error message.
- **Post Conditions**: The well-being report is stored in the database and potentially shared with the Health Ministry.

## 3. Use Case: View and Enroll Classes
- **Name**: View and Enroll Classes
- **Brief Description**: This use case permits an artist to browse available classes and enroll in those they wish to attend.
- **Actors**: Artist
- **Preconditions**: The artist must be registered and logged into the system.
- **Basic Flow**:
  1. The artist logs into the system.
  2. The system displays a list of available classes.
  3. The artist selects a class to enroll in.
  4. The system checks for availability and eligibility.
  5. The artist confirms enrollment.
  6. The system updates the enrollment and notifies the artist.
- **Alternate Flows**:
  - If the artist selects multiple classes, the system processes each enrollment sequentially.
- **Exception Flows**:
  - If the class is full, the system notifies the artist and suggests alternatives.
  - If eligibility fails, the system explains the issue.
- **Post Conditions**: The artist is enrolled in the selected class, and the database is updated.

## 4. Use Case: Mark Attendance
- **Name**: Mark Attendance
- **Brief Description**: This use case allows an artist to record their presence in a class session.
- **Actors**: Artist
- **Preconditions**: The artist must be enrolled in a class and logged into the system.
- **Basic Flow**:
  1. The artist logs into the system.
  2. The artist navigates to the attendance section.
  3. The artist selects the class and marks their attendance.
  4. The system records the attendance.
  5. The system confirms the marking to the artist.
- **Alternate Flows**:
  - If the artist marks attendance early, the system accepts it with a timestamp.
- **Exception Flows**:
  - If marked after the deadline, the system rejects it with a reason.
  - If the system fails to record, an error is displayed.
- **Post Conditions**: The artist's attendance is recorded in the database.

## 5. Use Case: Cancel Attendance Classes
- **Name**: Cancel Attendance Classes
- **Brief Description**: This use case enables an artist to cancel their attendance for a previously enrolled class.
- **Actors**: Artist
- **Preconditions**: The artist must be enrolled in a class and logged into the system.
- **Basic Flow**:
  1. The artist logs into the system.
  2. The artist navigates to the attendance section.
  3. The artist selects the class to cancel attendance for.
  4. The artist confirms the cancellation.
  5. The system updates the attendance records.
  6. The system confirms the cancellation to the artist.
- **Alternate Flows**:
  - If the artist cancels partially, the system adjusts the attendance accordingly.
- **Exception Flows**:
  - If cancellation is after a deadline, the system denies the request with a message.
  - If the system fails to update, an error is shown.
- **Post Conditions**: The artist's attendance is canceled in the database.

## 6. Use Case: Filling Personal Data
- **Name**: Filling Personal Data
- **Brief Description**: This use case allows an artist to input their personal details during registration or profile updates.
- **Actors**: Artist
- **Preconditions**: The artist must be in the registration process or updating their profile.
- **Basic Flow**:
  1. The artist starts the registration or profile update process.
  2. The system displays a form for personal data.
  3. The artist enters required information (e.g., name, contact).
  4. The artist submits the form.
  5. The system validates and saves the data.
  6. The system confirms the submission to the artist.
- **Alternate Flows**:
  - If the artist skips optional fields, the system proceeds with available data.
- **Exception Flows**:
  - If data is incomplete, the system prompts for missing details.
  - If data submission fails, an error message is displayed.
- **Post Conditions**: The personal data is stored in the database.

## 7. Use Case: Register and Login
- **Name**: Register and Login
- **Brief Description**: This use case enables an artist to create a new account and access the system using their credentials.
- **Actors**: Artist
- **Preconditions**: The artist has not yet registered.
- **Basic Flow**:
  1. The artist navigates to the registration page.
  2. The artist fills in registration details (e.g., email, password).
  3. The artist submits the registration.
  4. The system creates an account and sends a confirmation.
  5. The artist logs in with their credentials.
  6. The system grants access to the artist.
- **Alternate Flows**:
  - If the artist already has an account, they can directly log in.
- **Exception Flows**:
  - If the email is already registered, the system prompts to log in or recover a password.
  - If login credentials are incorrect, the system requests re-entry.
- **Post Conditions**: The artist is registered and logged into the system.

## 8. Use Case: View Enrolled Artists
- **Name**: View Enrolled Artists
- **Brief Description**: This use case allows an instructor to see a list of artists enrolled in their classes.
- **Actors**: Instructor
- **Preconditions**: The instructor must be logged into the system.
- **Basic Flow**:
  1. The instructor logs into the system.
  2. The instructor navigates to the enrolled artists section.
  3. The system displays the list of enrolled artists.
  4. The instructor reviews the list.
- **Alternate Flows**: None.
- **Exception Flows**:
  - If the list fails to load, the system displays an error message.
- **Post Conditions**: The instructor has viewed the list of enrolled artists.

## 9. Use Case: Mark Attendance for Artists
- **Name**: Mark Attendance for Artists
- **Brief Description**: This use case permits an instructor to record attendance for artists in their classes.
- **Actors**: Instructor
- **Preconditions**: The instructor must be logged into the system and have enrolled artists.
- **Basic Flow**:
  1. The instructor logs into the system.
  2. The instructor navigates to the attendance section.
  3. The instructor selects a class and marks attendance for artists.
  4. The system records the attendance.
  5. The system confirms the marking to the instructor.
- **Alternate Flows**:
  - If an artist is absent, the instructor marks them as such, and the system records it.
- **Exception Flows**:
  - If marking fails due to a system error, an error is displayed.
- **Post Conditions**: The attendance for artists is recorded in the database.

## 10. Use Case: Access Artist Contact Info
- **Name**: Access Artist Contact Info
- **Brief Description**: This use case allows an instructor to retrieve contact details of enrolled artists.
- **Actors**: Instructor
- **Preconditions**: The instructor must be logged into the system and have enrolled artists.
- **Basic Flow**:
  1. The instructor logs into the system.
  2. The instructor navigates to the artist contact section.
  3. The system displays contact information for enrolled artists.
  4. The instructor reviews the information.
- **Alternate Flows**: None.
- **Exception Flows**:
  - If contact info fails to load, the system displays an error message.
- **Post Conditions**: The instructor has accessed the contact information.

## 11. Use Case: Manage Classes
- **Name**: Manage Classes
- **Brief Description**: This use case enables an organization to oversee and modify class schedules and details.
- **Actors**: Organization
- **Preconditions**: The organization must be authorized and logged into the system.
- **Basic Flow**:
  1. The organization logs into the system.
  2. The organization navigates to the class management section.
  3. The organization adds, updates, or removes class details.
  4. The system saves the changes.
  5. The system confirms the management action to the organization.
- **Alternate Flows**:
  - If a class is updated with new timing, the system notifies enrolled artists.
- **Exception Flows**:
  - If a class conflict is detected, the system prompts for resolution.
  - If saving fails, an error is shown.
- **Post Conditions**: The class information is updated in the database.

## 12. Use Case: Generate Reports
- **Name**: Generate Reports
- **Brief Description**: This use case allows an organization to create reports based on system data such as attendance or well-being.
- **Actors**: Organization
- **Preconditions**: The organization must be authorized and logged into the system.
- **Basic Flow**:
  1. The organization logs into the system.
  2. The organization navigates to the reporting section.
  3. The organization selects report criteria (e.g., attendance, well-being).
  4. The system generates the report.
  5. The organization reviews the report.
- **Alternate Flows**: None.
- **Exception Flows**:
  - If report generation fails, the system displays an error message.
- **Post Conditions**: A report is generated and available for review.

## 13. Use Case: Export as Excel
- **Name**: Export as Excel
- **Brief Description**: This use case enables an organization to download generated reports in Excel format.
- **Actors**: Organization
- **Preconditions**: A report must be generated.
- **Basic Flow**:
  1. The organization generates a report.
  2. The organization selects the export option.
  3. The system converts the report to an Excel file.
  4. The system provides a download link.
  5. The organization downloads the file.
- **Alternate Flows**: None.
- **Exception Flows**:
  - If export fails, the system displays an error message.
- **Post Conditions**: The report is exported and downloaded as an Excel file.

## 14. Use Case: Manage Artist Profiles
- **Name**: Manage Artist Profiles
- **Brief Description**: This use case allows an organization to oversee and update artist profiles within the system.
- **Actors**: Organization
- **Preconditions**: The organization must be authorized and logged into the system.
- **Basic Flow**:
  1. The organization logs into the system.
  2. The organization navigates to the artist profile section.
  3. The organization updates or reviews artist profiles.
  4. The system saves the changes.
  5. The system confirms the action to the organization.
- **Alternate Flows**:
  - If a profile is partially updated, the system saves available data.
- **Exception Flows**:
  - If a profile is incomplete, the system prompts for additional data.
  - If saving fails, an error is displayed.
- **Post Conditions**: Artist profiles are updated in the database.

## 15. Use Case: Send Reports
- **Name**: Send Reports
- **Brief Description**: This use case permits an organization to transmit generated reports to relevant parties, such as the Health Ministry.
- **Actors**: Organization
- **Preconditions**: A report must be generated.
- **Basic Flow**:
  1. The organization generates a report.
  2. The organization selects the send option.
  3. The organization specifies the recipient (e.g., Health Ministry).
  4. The system sends the report.
  5. The system confirms the sending to the organization.
- **Alternate Flows**:
  - If multiple recipients are selected, the system sends to all specified.
- **Exception Flows**:
  - If the recipient is invalid, the system prompts for correction.
  - If sending fails, an error message is displayed.
- **Post Conditions**: The report is sent to the specified recipient.
