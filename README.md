# Collab-Task
Build a Real-Time Task Collaboration Platform (similar to a lightweight Trello/Notion hybrid). Users should be able to create boards, lists, tasks, assign members, and see real-time updates.
Setup Instructions
Backend

Open terminal in the backend folder:
cd backend
Install dependencies:

npm install
Create a .env file in the backend folder with the following variables:

MONGO_URI=<Your MongoDB Connection URI>
JWT_SECRET=<Your JWT Secret>
PORT=9000
Start the backend server:

npm run dev   # or node src/server.js
Server will run on http://localhost:9000

Frontend
Open terminal in the frontend folder:

cd frontend
Install dependencies:

npm install
Start the frontend:

npm start
Frontend will run on http://localhost:3000
