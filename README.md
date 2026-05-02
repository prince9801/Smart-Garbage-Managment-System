# 🚀 Smart Garbage Management System (Task Manager Based)

A full-stack web application that applies the concept of a **Team Task Manager** to real-world waste management.

In this system:

* Garbage complaints are treated as **tasks**
* Locations/areas are treated as **projects**
* Workers/NGOs are treated as **team members**

This enables efficient assignment, tracking, and monitoring of garbage collection activities with **role-based access control (Admin & Member)**.

---

## 📌 Problem Statement

Manual garbage complaint handling leads to:

* Delayed responses
* Poor tracking
* Lack of accountability

This system solves these issues using a **task management approach**, ensuring proper assignment and real-time status tracking.

---

## 🚀 Key Features

### 🔐 Authentication (Signup/Login)

* Secure user registration & login
* JWT-based authentication
* Role-based access (Admin / Member)

---

### 📁 Project Management (Areas as Projects)

* Different locations/zones are managed as projects
* Admin controls and monitors all areas
* Organized tracking of complaints per area

---

### 📝 Task Creation (Garbage Complaints)

* Users can raise complaints as tasks
* Each task includes:

  * Description
  * Location
  * Image proof
  * Date & time

---

### 👥 Task Assignment (Team Management)

* Admin assigns tasks to workers/NGOs
* Workers act as team members
* Clear responsibility allocation

---

### 🔄 Task Status Tracking

* Task lifecycle:

  * Pending
  * Assigned
  * Completed
  * Verified
* Workers update progress
* Admin verifies completion

---

### 📊 Dashboard (Task Monitoring)

* Total complaints (tasks)
* Pending tasks
* Completed tasks
* Verified reports
* Overall system analytics

---

## ⚙️ Requirements Implemented

### ✅ REST APIs + Database

* RESTful APIs using Express.js
* MongoDB database for:

  * Users
  * Complaints (tasks)
  * Assignments

---

### ✅ Proper Validation & Relationships

* Input validation (frontend + backend)
* Data relationships:

  * User → Complaints (Tasks)
  * Admin → Assignments
  * Tasks → Status updates

---

### ✅ Role-Based Access Control

| Feature            | Admin | Member |
| ------------------ | ----- | ------ |
| Manage Areas       | ✅     | ❌      |
| Assign Tasks       | ✅     | ❌      |
| Update Task Status | ✅     | ✅      |
| Verify Completion  | ✅     | ❌      |
| View Dashboard     | ✅     | ✅      |

---

## 🛠️ Tech Stack

### Frontend

* React.js (Vite)
* Tailwind CSS

### Backend

* Node.js
* Express.js

### Database

* MongoDB (Mongoose)

### Authentication

* JWT (JSON Web Token)

---

## 🗂️ Project Structure

Smart-Garbage-Management-System/
│
├── client/          # Frontend (React)
│   ├── src/
│   ├── assets/
│   └── package.json
│
├── server/          # Backend (Node + Express)
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
│
└── README.md

---

## 🔌 API Endpoints

### Auth

* POST /api/auth/signup
* POST /api/auth/login

### Complaints (Tasks)

* POST /api/complaints
* GET /api/complaints
* PUT /api/complaints/:id
* DELETE /api/complaints/:id

### Assignment

* PUT /api/assign/:id

---

## 🚀 Getting Started

### 1️⃣ Clone Repository

git clone https://github.com/your-username/smart-garbage-management.git
cd smart-garbage-management

---

### 2️⃣ Install Dependencies

#### Frontend

cd client
npm install
npm run dev

#### Backend

cd server
npm install
npm run dev

---

## 🌍 Environment Variables

Create a `.env` file in server folder:

PORT=5000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key

---

## 📈 Future Enhancements

* AI-based garbage detection
* Real-time notifications
* GPS tracking for workers
* Mobile application

---

## 👨‍💻 Author

Prince Kumar

---

## ⭐ Final Note

This project is a **real-world implementation of a Team Task Manager system**, where:

* Tasks → Garbage complaints
* Projects → Locations/areas
* Team members → Workers/NGOs

Thus, fulfilling all assignment requirements using a **task management approach in waste management domain**.
