Enterprise Dashboard (MERN Stack)

[Live demo · Enterprise Event Dashboard](https://enterprise-dashboard-green.vercel.app/login)

Overview

Enterprise Dashboard is a full-stack web application built using the MERN stack (MongoDB, Express, React, Node.js).
It provides role-based authentication and dashboard management for Admins and Users, along with analytics for events and user participation.

Features
👤 Roles & Authentication

Admin login (role: Admin)

User login (role: User)

JWT-based authentication

Role-based access control (Admin vs User)

🛠 Admin Features

Manage Users (CRUD): Create, read, update, and delete users.

Manage Events (CRUD):

Create new events

Edit/update existing events

Delete events

View all events

Approve/Reject Participants:

Admin can approve or reject user participation requests.

Approved participants visible inside "Manage Events".

Separate "Approved Participants" page shows consolidated approvals.

Analytics Dashboard:

KPIs: Total Users, Total Events, Participation Counts

Event Popularity: Pie chart showing participation per event

User Growth: Line chart showing user signups by month/year

🙋 User Features

Event Registration / Participation:

Users can sign up for events.

Participation requests remain in pending status until Admin approves/rejects.

View Approved Status:

Once Admin approves, users are shown as approved participants.

Tech Stack

Frontend: React.js, Tailwind CSS

Backend: Node.js, Express.js

Database: MongoDB

Authentication: JWT (JSON Web Tokens)

Deployment: Vercel (Frontend), Render (Backend)

Usage

Open the [login page](https://enterprise-dashboard-green.vercel.app/login).

Login as Admin or User

Explore dashboard features according to your role

## Contact and credits

For questions about this deployment, contact [Karan (@karanb24)](https://github.com/karanb24).

Based on [Rutwik8257/mern-event-management](https://github.com/Rutwik8257/mern-event-management).
