# Vpass_Backend
Visitor Management System API

The VPass Backend is a secure, scalable, and fully featured RESTful API designed to manage visitor registration, authentication, access control, and multi-location operations. Built with Node.js, Express.js, and MongoDB, the backend powers the VPass ecosystem, enabling seamless visitor onboarding, secure QR/PIN authentication, admin management, and real-time monitoring.

| Technology       | Purpose                       |
| ---------------- | ----------------------------- |
| **Node.js**      | Runtime environment           |
| **Express.js**   | API framework                 |
| **MongoDB**      | NoSQL database                |
| **Mongoose**     | ODM for MongoDB               |
| **JWT**          | Token-based authentication    |
| **Bcrypt**       | Password hashing              |
| **Nodemailer**   | Email sending for invitations |
| **QR Generator** | QR code creation              |


📌 Core Features
🔐 Authentication

Admin & host login with JWT

Secure password hashing using bcrypt

Role-based authorization (Admin / Host / Visitor)

🎫 Visitor Pass Management

Create dynamic visitor passes

Auto-generate encrypted QR codes

Generate time-sensitive PIN codes

Assign host and visit purpose

Define access areas and time limits

🏢 Location Management

Support for multi-site organizations

Create buildings, floors, zones

Configure entry/exit points

Real-time occupancy tracking

🧾 Visitor Form & Data Collection

Personal details capture

Photo upload

Digital signature

Visit purpose & meeting details

Safety declarations

Time-in / Time-out tracking

📧 Email Invitation System

Sends visitor invitations via email

Includes:

QR Code

PIN Code

Visit details

Building/location instructions

🛡 Security

Multi-factor authentication

Blacklist handling

Automatic credential expiration

Full audit logs

End-to-end encrypted communication

📊 Admin Dashboard Support

Real-time visitor monitoring

Registered visitor history

Reporting & analytics

Alerts for unauthorized entry attempts


📁 Project Structure
VPass_Backend/
│── src/
│   ├── config/        # Database, environment config
│   ├── controllers/   # Business logic
│   ├── middleware/    # Auth, error handling
│   ├── models/        # Mongoose schemas
│   ├── routes/        # API routes
│   ├── services/      # QR, Email, Token services
│   └── utils/         # Helpers
│
│── .env               # Environment variables
│── package.json
│── README.md
└── server.js          # Entry point


🔌 API Endpoints Overview
| Method | Endpoint             | Description         |
| ------ | -------------------- | ------------------- |
| POST   | `/api/auth/login`    | Admin/Host login    |
| POST   | `/api/auth/register` | Register admin/host |


| Method | Endpoint                   | Description                 |
| ------ | -------------------------- | --------------------------- |
| POST   | `/api/visitors/create`     | Create visitor pass         |
| GET    | `/api/visitors/all`        | Get all registered visitors |
| GET    | `/api/visitors/:id`        | Get visitor details         |
| PUT    | `/api/visitors/update/:id` | Update visitor info         |
| DELETE | `/api/visitors/delete/:id` | Delete a visitor            |


| Method | Endpoint             | Description               |
| ------ | -------------------- | ------------------------- |
| POST   | `/api/access/scan`   | Scan QR/PIN               |
| POST   | `/api/access/verify` | Verify access credentials |


| Method | Endpoint                    | Description       |
| ------ | --------------------------- | ----------------- |
| POST   | `/api/locations/create`     | Create a location |
| GET    | `/api/locations/all`        | List locations    |
| PUT    | `/api/locations/update/:id` | Update location   |
| DELETE | `/api/locations/delete/:id` | Remove location   |





