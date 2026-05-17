# GIG-WORKFLOW
Smart Leads Dashboard is a full-stack MERN application built with strict TypeScript, clean architecture, JWT authentication, RBAC, advanced lead filtering, backend pagination, CSV export, debounced search, Docker support, and a fully responsive React + TailwindCSS dashboard UI.
# Smart Leads Dashboard

A full-stack Lead Management Dashboard built using the MERN stack with strict TypeScript, clean architecture, scalable folder structure, JWT authentication, role-based access control, advanced filtering, pagination, CSV export, and Docker support.

---

# Tech Stack

## Frontend

* React.js
* TypeScript
* TailwindCSS
* React Router DOM
* Axios
* Context API

## Backend

* Node.js
* Express.js
* TypeScript
* MongoDB
* Mongoose
* JWT Authentication
* bcryptjs

## DevOps

* Docker
* Docker Compose

---

# Features

## Authentication & Security

* User Registration
* User Login
* JWT Authentication
* Password Hashing using bcrypt
* Protected Routes
* Role-Based Access Control (Admin & Sales User)

---

## Leads Management

* Create Lead
* Update Lead
* Delete Lead
* View Leads List
* View Single Lead Details

---

## Advanced Features

* Backend Pagination
* Debounced Search
* Filter by Status
* Filter by Source
* Search by Name/Email
* Sorting (Latest / Oldest)
* CSV Export Functionality

---

## UI/UX

* Responsive Dashboard
* Reusable Components
* Loading States
* Empty States
* Error Handling UI
* Form Validation
* Dark Mode Support

---

# Folder Structure

## Backend Structure

backend/
├── src/
│ ├── config/
│ ├── controllers/
│ ├── interfaces/
│ ├── middlewares/
│ ├── models/
│ ├── routes/
│ ├── services/
│ ├── utils/
│ ├── validators/
│ ├── app.ts
│ └── server.ts

---

## Frontend Structure

frontend/
├── src/
│ ├── components/
│ │ ├── ui/
│ │ └── features/
│ ├── context/
│ ├── hooks/
│ ├── pages/
│ ├── utils/
│ ├── App.tsx
│ └── main.tsx

---

# Environment Variables

Create a `.env` file inside the backend folder.

Example:

PORT=5000

MONGO_URI=mongodb://127.0.0.1:27017/smart-leads

JWT_SECRET=supersecretjwtkey

NODE_ENV=development

---

# Local Setup Instructions

## Clone Repository

git clone <your-repository-url>

cd smart-leads-dashboard

---

# Backend Setup

cd backend

npm install

npm run dev

Backend Runs On:
http://localhost:5000

---

# Frontend Setup

cd frontend

npm install

npm run dev

Frontend Runs On:
http://localhost:5173

---

# Docker Setup

Run the complete application using Docker.

docker compose up --build

---

# API Endpoints

## Authentication

POST /api/auth/register

POST /api/auth/login

---

## Leads

GET /api/leads

GET /api/leads/:id

POST /api/leads

PUT /api/leads/:id

DELETE /api/leads/:id

GET /api/leads/export/csv

---

# Pagination Example

GET /api/leads?page=1

Response includes:

{
"currentPage": 1,
"totalPages": 5,
"totalLeads": 50,
"hasNextPage": true,
"hasPrevPage": false
}

---

# Filtering Example

GET /api/leads?status=Qualified&source=Instagram&search=Rahul&sort=latest

---

# Design Principles Followed

* Clean Architecture
* Separation of Concerns
* Reusable Components
* Strict TypeScript
* Scalable Folder Structure
* RESTful API Design
* Centralized Error Handling
* Responsive UI Design

---

# Future Improvements

* React Query Integration
* Swagger API Documentation
* Unit & Integration Testing
* Redis Caching
* CI/CD Pipeline
* Refresh Token Authentication
* Analytics Dashboard

---

# Author

M Prudhvi Narayana Chowdary

B.Tech CSE

Vignan’s Institute of Information Technology

---

# License

This project is created for educational and internship assignment purposes.
