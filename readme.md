# 🚀 MicroGoals – Secure Goal Management Backend API

MicroGoals is a secure and scalable RESTful backend API built using Node.js, Express.js, and MongoDB.  
It allows users to register, authenticate using JWT, and manage their personal goals with full CRUD functionality.

---

## 📌 Project Overview

This project demonstrates:

- User Registration & Login
- JWT-based Authentication
- Protected Routes
- Goal CRUD Operations
- Centralized Error Handling
- MVC Architecture Implementation

The system ensures secure access control and user-specific goal management.

---

## 🛠 Tech Stack

- Runtime: Node.js
- Framework: Express.js
- Database: MongoDB (Local / Atlas)
- Authentication: JSON Web Token (JWT)
- Architecture: MVC Pattern
- API Testing: Thunder Client

---

## 📂 Folder Structure
MicroGoals/
│
├── middleware/
│ ├── authMiddleware.js
│ └── errorMiddleware.js
│
├── models/
│ ├── userModel.js
│ └── goalModel.js
│
├── routes/
│ ├── authRoutes.js
│ └── goalRoutes.js
│
├── .env
├── index.js
└── package.json


---

## 🔐 Features

### 👤 Authentication
- Register User
- Login User
- JWT Token Generation
- Protected Routes using Middleware

### 🎯 Goal Management
- Create Goal
- View User-Specific Goals
- Update Goal Status
- Delete Goal

---

## 🧩 Database Design

### User Schema
- name
- email (unique)
- password (hashed)

### Goal Schema
- title
- completed
- userId (Reference to User)

Relationship:
One User → Many Goals

---

## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

git clone <your-repo-link>
cd MicroGoals


### 2️⃣ Install Dependencies

npm install


### 3️⃣ Configure Environment Variables

Create a `.env` file and add:


PORT=8000
MONGO_URL=your_mongodb_connection_string
SECRET_KEY=your_secret_key


### 4️⃣ Run Server

npm start


Server runs on:

http://localhost:8000


---

## 🧪 API Testing

APIs can be tested using Thunder Client.

### Flow:
1. Register User
2. Login User
3. Copy JWT Token
4. Add Token in Authorization Header:

Authorization: Bearer <your_token>

5. Perform CRUD operations

---

## 📹 Demo

The project demo includes:
- User Registration
- Login
- JWT Token Usage
- Protected Routes
- CRUD Operations
- Error Handling

---

## 🧠 Learning Outcome

Through this project, I learned:

- REST API development
- JWT authentication implementation
- Secure route protection
- MongoDB schema design
- Middleware & centralized error handling
- MVC architecture in backend development

---
