# TaskFlow - MERN Stack Task Management App

A premium, modern task management application built with the MERN stack.

## Features
- **User Authentication**: Secure JWT-based Login/Register.
- **Task Management**: Full CRUD operations with status toggling.
- **Modern UI**: Dark-themed glassmorphism design with Tailwind CSS and Framer Motion animations.
- **Productivity Tools**: Search, filter by status, and visual progress tracking.

## Getting Started

### Prerequisites
- Node.js installed.
- MongoDB running locally or a MongoDB Atlas URI.

### Setup Instructions

1. **Backend**:
   - Navigate to `/server`.
   - Update `.env` with your `MONGO_URI` and `JWT_SECRET`.
   - Run `npm install`.
   - Run `npm start` (using nodemon).

2. **Frontend**:
   - Navigate to `/client`.
   - Run `npm install`.
   - Run `npm run dev`.

## Tech Stack
- **Frontend**: React, Vite, Tailwind CSS, Framer Motion, Lucide Icons.
- **Backend**: Node.js, Express, MongoDB, Mongoose, JWT, Bcrypt.
