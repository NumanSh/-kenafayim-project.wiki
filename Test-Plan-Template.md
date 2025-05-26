<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test Plan for Attendance System</h1>

Test ID | Test Description | Pre-condition | Test Steps | Test Data (inputs) | Expected Results | Actual Results | Pass / Fail | Notes
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | Update Personal Info with Valid Data | Artist is logged in, has existing personal info | 1. Navigate to the personal info section2. Update name to "John Doe"3. Update phone to "123-456-7890"4. Submit the changes | Name: "John Doe"Phone: "123-456-7890" | System confirms the update, and database reflects the new info | Update confirmed, data saved in database | Pass |  
2 | Report Well-being as Unwell | Artist is logged in | 1. Navigate to the well-being reporting section2. Select "unwell" status3. Submit the report | Status: "unwell" | System confirms submission, notifies Health Ministry (mocked) | Submission confirmed, notification triggered | Pass |  
3 | Enroll in an Available Class | Artist is logged in, classes available | 1. Navigate to the class enrollment section2. Select "Class A"3. Confirm enrollment | Class: "Class A" | System confirms enrollment, database updates enrollment | Enrollment confirmed, database updated | Pass |  
4 | Mark Attendance for a Class (Artist) | Artist is logged in, enrolled in a class, deadline not passed | 1. Navigate to the attendance section2. Select "Class A"3. Mark attendance as present | Class: "Class A", Status: "present" | System confirms attendance marking, database records entry | Attendance recorded successfully | Pass |  
5 | Cancel Attendance for a Class | Artist is logged in, has marked attendance | 1. Navigate to the attendance section2. Select "Class A"3. Cancel attendance | Class: "Class A" | System confirms cancellation, database updates record | Cancellation confirmed, record updated | Pass |  
6 | View Enrolled Artists (Instructor) | Instructor is logged in, has a class with enrolled artists | 1. Navigate to the enrolled artists section2. View list for "Class A" | Class: "Class A" | System displays correct list of enrolled artists | List matches test data | Pass |  
7 | Mark Attendance for Artists (Instructor) | Instructor is logged in, has a class with enrolled artists | 1. Navigate to the attendance section2. Select "Class A"3. Mark "Artist X" as absent with reason "sick" | Class: "Class A", Artist: "Artist X", Reason: "sick" | System records attendance with reason, artist can view status | Attendance recorded with reason | Pass | Addresses risk of incorrect marking
8 | Access Artist Contact Info (Instructor) | Instructor is logged in, has enrolled artists | 1. Navigate to the artist contact section2. Select "Artist X" | Artist: "Artist X" | System displays contact info (e.g., email, phone) | Contact info displayed correctly | Pass |  
9 | Generate Attendance Report (Organization) | Organization is logged in, attendance data exists | 1. Navigate to the reporting section2. Select attendance report for "Class A"3. Generate report | Class: "Class A" | System generates report with accurate attendance data | Report matches test data | Pass |  
10 | Export Report as Excel | Organization is logged in, report generated | 1. Generate attendance report for "Class A"2. Select export as Excel | Class: "Class A" | System provides a downloadable Excel file with data | Excel file generated and downloadable | Failed|  


</body></html><!--EndFragment-->
</body>
</html>