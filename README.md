Simple Authentication System

Hey there! 👋 This is a basic authentication system I built using React (frontend), Node.js + Express (backend), and SQLite (database).
It covers the core features you’d expect in a login system:

Register (Sign Up) with email + password

Login with saved credentials

Stay logged in using sessions + cookies

Logout to end the session

Protected Dashboard (only visible when logged in)

What I Used

Frontend: React, Axios, React Router

Backend: Node.js, Express.js

Database: SQLite (lightweight, file-based)

Security: bcrypt for password hashing, express-session + cookies for login sessions

How the Project is Organized
project-root/
│── backend/              # Node.js + Express API
│   ├── server.js         # Main server file
│   ├── db.js             # SQLite connection
│   ├── routes/auth.js    # Auth logic (register/login/dashboard/logout)
│
│── frontend/             # React app
│   ├── src/
│   │   ├── App.js        # App routes
│   │   ├── components/
│   │   │   ├── Register.js
│   │   │   ├── Login.js
│   │   │   ├── Dashboard.js
│
│── README.md

 Getting Started
Run the Backend
cd backend
npm install
node server.js


Server will start on http://localhost:5000

 Run the Frontend
cd frontend
npm install
npm start


React app will start on http://localhost:3000

 How It Works
Endpoint	What it Does
POST /auth/register	Create a new user
POST /auth/login	Login + start session
GET /auth/dashboard	Protected route (must be logged in)
POST /auth/logout	Logout + clear session
 Screens You’ll See

Register Page → Sign up for an account

Login Page → Login with your email + password

Dashboard Page → Only shows if you’re logged in (protected route)

 What Can Be Added Later

JWT (token-based auth) instead of sessions

Forgot password + email reset

Admin/User roles

Some nice UI/UX polish with Tailwind or Material UI

 Final Note

This project is meant as a starter template for anyone learning how authentication works with React + Node. It’s simple, but it covers the real-world essentials.