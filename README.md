# Koos Matli Primary School Management System

**Thuto ke Lesedi – Education is Light**

A role-based mobile application and public website developed for **Koos Matli Primary School** in Mamelodi, Pretoria. The system brings school announcements, schedules, learner information, and admissions into one centralised platform for parents, teachers, and administrators.

**Built with:** `.NET MAUI` · `C#` · `XAML` · `MVVM` · `Node.js` · `REST API` · `Firebase`

> **Group Project:** Developed by a four-person student team as part of the Work-Integrated Learning (WIL) programme for a real-world client. This repository documents the project, its functionality, and my individual contributions.

---

## My Contribution

I was responsible for developing two key components of the system:

### 1. Administrator Interface – .NET MAUI, C# and XAML
Developed the administrator section of the mobile application using the MVVM architectural pattern. My responsibilities included:

- **User Management:** Managing parent, teacher, and administrator accounts.
- **Learner Applications:** Reviewing and approving learner admission applications.
- **Staff Management:** Managing school staff information.
- **School Information Management:** Maintaining relevant school information within the system.

### 2. Backend Development – Node.js
Contributed to the backend by developing the REST API that connects the mobile application to Firebase.

- Developed API endpoints to handle application requests.
- Implemented backend business logic.
- Integrated Firebase for data storage and retrieval.
- Facilitated communication between the mobile application and the database.

---

## System Functionality

The system provides role-based functionality to accommodate the different users within the school environment.

| User Role | Functionality |
|---|---|
| **Parent** | Register and log in, view linked learner profiles, read announcements, and access schedules and timetables. |
| **Teacher** | Log in using an account created by the school and access classes, schedules, and school updates. |
| **Administrator** | Manage parent, teacher, and administrator accounts; review and approve learner applications; and maintain school information. |

### Additional Features

- **Multilingual Support:** Interface available in English, Sepedi, and Setswana.
- **Role-Based Access Control:** Users can only access functionality permitted by their assigned roles, with sensitive administrative actions restricted to administrators.
- **Public School Website:** Provides general school information through the following pages:
  - Home
  - About
  - Staff
  - Admissions
  - News
  - Gallery
  - Calendar
  - Contact

---

## System Architecture

The system follows a client-server architecture, with a Node.js REST API serving as the communication layer between the mobile application and Firebase.

```text
.NET MAUI Application
    (C# / XAML)
         |
         v
    Node.js REST API
         |
         v
       Firebase
```

The mobile application sends requests to the Node.js API, which processes the requests, applies the relevant business logic, and performs data operations in Firebase. The API then returns the appropriate response to the application.

---

## Demonstrations

- **Mobile Application:** https://www.youtube.com/watch?v=Yk728COzKCY
- **Public Website:** https://www.youtube.com/watch?v=H__yAlGE8Gg

---

## Team

| Team Member | Responsibility |
|---|---|
| Moagi | Project Manager |
| Nkumbu | Backend Development & Administrator Interface |
| Oratile | Frontend Development |
| Tlhomamo | UI/UX Design |

---

## Project Status

**Current Status:** Testing and Demonstration Phase

The system is currently undergoing testing and demonstrations. Deployment is planned following the client's approval of the final changes.

> **Note:** All data currently displayed in the system is demonstration data.

---

## Acknowledgements

We would like to thank **Koos Matli Primary School** for providing us with the opportunity to develop a solution for their community. We also extend our appreciation to our lecturers for their guidance and support throughout the Work-Integrated Learning (WIL) programme.
