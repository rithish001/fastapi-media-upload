# 🚀 Production-Grade Media Backend API

📦 GitHub Repo: https://github.com/rithish001/fastapi-media-upload

## 📌 Overview
A production-ready backend system built using FastAPI, featuring JWT authentication,
async database operations, and a scalable media upload pipeline powered by ImageKit.
Includes a lightweight Streamlit frontend to demonstrate complete end-to-end functionality.

---

## 📌 Features

- ⚡ Async REST APIs built with FastAPI for high-performance request handling
- 🔐 JWT-based authentication & authorization (login, protected routes, user access control)
- 🖼️ Image & video upload pipeline supporting 100MB+ files
- ☁️ CDN-backed media storage using ImageKit for optimized delivery
- 🗄️ Async database integration using SQLAlchemy Async ORM
- 👤 User-level authorization (users can modify/delete only their own posts)
- 🧩 Modular backend architecture (routes, schemas, auth, database, services)
- 🎯 End-to-end system demo via Streamlit frontend

---
🧠 System Architecture 

Client (Streamlit UI)
|
v
FastAPI Backend (Async)
├── JWT Authentication
├── Media Upload APIs
├── Protected Feed APIs
└── Async DB Layer (SQLAlchemy)
|
v
Database + ImageKit CDN

## 🔐 Authentication Flow

1. User registers / logs in
2. JWT token is issued
3. Token is required for:
   - Uploading media
   - Viewing feed
   - Deleting posts
4. Authorization ensures:
   - Only owners can delete their posts

---

## 📂 API Endpoints (Sample)

| Method | Endpoint | Description |
|------|--------|------------|
| POST | /auth/jwt/login | User login |
| POST | /upload | Upload image/video (protected) |
| GET | /feed | Fetch media feed (protected) |
| DELETE | /posts/{id} | Delete user’s own post |

---

## 🏗️ Tech Stack

### Backend
- FastAPI
- SQLAlchemy (Async)
- JWT Authentication
- AsyncIO

### Media & Storage
- ImageKit (Image & Video CDN)

### Frontend
- Streamlit

### Database
- PostgreSQL / SQLite (configurable)

---


