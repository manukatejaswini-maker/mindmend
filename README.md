MINDMEND


MindMend is a mental wellness application that helps users track emotions, write journals, and use AI-based tools for mental support. It includes user role management (User, Doctor, Admin) and supports asynchronous background processing using Celery and Redis.

Features

Role-Based Dashboards
Users, Doctors, and Admins each have separate dashboards with dedicated features.

Emotional Rhythm Tracking
Users can track mood history through charts updated from journals and mood logs.

AI Companion and Analysis
Uses a Python FastAPI backend with NLP (TextBlob) to analyze journal entries, generate affirmations, and support chatbot responses.

Dynamic Data Polling
The frontend updates stats, streaks, and counts using context providers and efficient polling.

Asynchronous Reporting
Celery and Redis handle background jobs like weekly report generation and bulk emails.

Secure Authentication
JWT-based user authentication with protected routes in Node/Express backend.

Technology Stack
Frontend: React, Vite, Axios
Backend: Node.js, Express, Mongoose
Database: MongoDB
ML Service: Python, FastAPI, TextBlob
Task Queue: Celery, Redis

Setup Instructions
The project needs four terminals running at the same time.

Prerequisites
Install the following before running the project:

Node.js (v16 or above)

MongoDB

Python 3.10 or above

Redis Server

Step 1: Start Redis (Terminal 1)
Navigate to the Redis installation directory and run:
cd \Downloads
cd \Redis
redis-server.exe
Step 2: Backend Setup (Terminal 2)
Navigate to the server folder, install dependencies, and start the backend:
cd server
npm install
node server.js

Step 3: ML Service and Celery Worker (Terminal 3 and 4)
Terminal 3:
Activate virtual environment:
.\venv\Scripts\activate
Start FastAPI server:
uvicorn main:app --reload --port 8000

Terminal 4:
Activate virtual environment:
.\venv\Scripts\activate
Start Celery worker:
celery -A tasks worker --pool=solo --loglevel=info
Step 4: Frontend Setup (Terminal 5)
Navigate to the client folder and start the frontend:
cd client
npm install
npm run dev

The frontend will be available at:
http://localhost:5173

Optional: Database Seeding
Run the following once after the server is running:
cd server
node seed.js



