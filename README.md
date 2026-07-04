# Nexus MD Academy

A full-stack student management and learning portal for a software development and bot development academy.

## Features
- Public landing page with academy-style hero, featured learning tracks, testimonials, and highlights
- Student registration and login
- Student dashboard with profile, progress, assignments, announcements, and notifications
- Admin dashboard with student overview and analytics cards
- JWT authentication, role-based routing, and MongoDB-backed API

## Tech Stack
- Frontend: React + Vite + Tailwind CSS
- Backend: Node.js + Express.js
- Database: MongoDB + Mongoose
- Auth: JWT + bcryptjs
- Uploads: Multer-ready server structure

## Setup
1. Install dependencies:
   - npm install
2. Start MongoDB locally.
3. Update server environment values if needed in server/.env.
4. Run the app:
   - npm run dev

The frontend will run on http://localhost:3000 and the API on http://localhost:5000.
