Koos Matli Primary School Management System

Thuto ke Lesedi – Education is Light

A role-based mobile app and public website for Koos Matli Primary School in Mamelodi, Pretoria. It brings school announcements, schedules, learner information and admissions into one place for parents, teachers and administrators.

Built with: .NET MAUI · C# · XAML · MVVM · Node.js · REST API · Firebase

Group project. Built by a four-person student team as part of the Work-Integrated Learning (WIL) programme, for a real client. This repository documents the project and my contribution. The source code lives in the team's group repository: [add link here, if your team agrees to share it].

My contribution

I built two parts of the system:

The administrator interface in .NET MAUI and C#, using the MVVM pattern: user management, learner application review and approval, staff management and school information management.
The backend in Node.js: the REST API that the app talks to, and its integration with Firebase for data storage.
What the system does
Role	What they can do
Parent	Register and log in, view linked learner profiles, read announcements, and see schedules and timetables
Teacher	Log in with an account created by the school, and access classes, schedules and school updates
Administrator	Manage parent, teacher and admin accounts, review and approve learner applications, and maintain school information

Other features:

Languages: English, Sepedi and Setswana
Role-based access: each role sees only what it is allowed to see, and sensitive actions are limited to administrators
Public website: home, about, staff, admissions, news, gallery, calendar and contact pages
Architecture
.NET MAUI app (C# / XAML)  →  Node.js REST API  →  Firebase

The app sends requests to the Node.js API, which applies the business logic and reads and writes data in Firebase. The API returns the result to the app.

Screenshots
<!-- Add 3–5 screenshots of the admin screens and the app. Use demo data only: no real names, learner details or student numbers. -->
Admin dashboard	User management	Application approval
Admin dashboard	User management	Application approval
Demo

Mobile app demonstration: https://www.youtube.com/watch?v=Yk728COzKCY
Website demonstration: https://www.youtube.com/watch?v=H__yAlGE8Gg
Team
Name	Role
Moagi	Project Manager
Nkumbu	Backend and administrator interface
Oratile	Frontend
Tlhomamo	UI/UX Design
Status

The system is in the testing and demonstration phase. It will be deployed once the client approves the final changes. All data shown here is demo data.

Acknowledgements

Thank you to Koos Matli Primary School for the project and for the chance to build something for their community, and to our lecturers for their guidance through the WIL programme.
