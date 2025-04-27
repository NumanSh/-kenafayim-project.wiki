# System Architecture

## Overview
Our Flutter app follows a **3-tier architecture**:

1. **Presentation Layer**: Flutter UI (Screens, Widgets)
2. **Logic Layer**: Business services (BLoC/Cubit)
3. **Data Layer**: Firebase (Firestore, Cloud Functions)

![Arch](https://github.com/user-attachments/assets/776b9456-e6d2-40ed-868b-1b1525fa5f9c)


### Key Components
| Layer              | Components                                                |
|--------------------|------------------------------------------------------------|
| Presentation       | Login Screen, Artist Home, Instructor Home, Attendance Screen, CalendarView, Notifications |
| Logic              | AuthenticationService, AttendanceService, ClassService, NotificationService, Bloc/Cubit State Management |
| Data               | Firestore collections (Users, Artists, Classes, Attendance, Medical Records), Firebase Auth, Firebase Functions, Cloud Messaging, Firebase Storage |



***

## Class Diagram
![design](https://github.com/user-attachments/assets/3fb8562d-ab4c-46fb-a7f7-187edb3a3bc8)

