# Risk Management Plan

## Overview
This document outlines the identified risks associated with the system, their potential impact, likelihood, and proposed mitigation strategies. The plan is designed to ensure the stability, security, and usability of the system used by artists, instructors, and administrators.

## Risk Assessment Table
| Sort | Name                | Description / Impact                                                                 | Owner | Prob (%) | Impact (L, M, H) | Risk Code | Mitigation Plan / Contingency Plan                                      | Status (to be checked periodically) |
|------|---------------------|-------------------------------------------------------------------------------------|-------|----------|------------------|-----------|-------------------------------------------------------------------------|-------------------------------------|
| 1    | Data Loss           | Loss of critical data such as attendance records, course registrations, and artist information. |       |          | Medium            | 3         | Implement regular automated backups.                                    |                                     |
| 2    | Unauthorized Access | Sensitive data (e.g., artist details, attendance records) could be leaked or misused. |       |          | High              | 4         | Restrict access based on user roles (e.g., artists, instructors, admins). |                                     |
| 3    | System Downtime     | Artists and instructors cannot register for courses, mark attendance, or access the system. |       |          | Medium            | 2         | Implement a failover system to ensure continuity.                       |                                     |
| 4    | Incorrect Attendance Marking | Errors in attendance records could lead to incorrect reporting and compliance issues. |       |          | High              | 4         | Provide a clear and intuitive interface for instructors to mark attendance. Allow artists to confirm their attendance to reduce errors. |                                     |
| 5    | Absence Reason Not Provided | Instructors cannot follow up with artists due to missing absence reasons. |       |          | Medium            | 2         | Make it mandatory for artists to provide a reason when canceling or marking absence. |                                     |
| 6    | User Errors in Registration | Artists may register for the wrong course or cancel by mistake, leading to confusion. |       |          | Medium            | 2         | Add a confirmation step before finalizing registration or cancellation.  |                                     |
| 7    | User Adoption Challenges | Some artists and instructors may struggle with using a digital system instead of Excel. |       |          | Medium            | 3         | Provide simple UI/UX design, offer onboarding sessions, and have an in-app help section. |                                     |


