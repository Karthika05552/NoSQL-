# Bank Management System (MERN)

This archive contains a minimal **MERN** (MongoDB, Express, React, Node) project that implements:
- CRUD operations for bank accounts (create, read, update, delete)
- Simple transactions (credit/debit) that update account balance and store transaction history

## Structure
- backend/  (Express + Mongoose API)
- frontend/ (React app using axios)

## Quick start (local)
1. Start MongoDB locally (or use a MongoDB Atlas connection string).
2. Backend:
   - cd backend
   - copy `.env.example` to `.env` and set `MONGO_URI` if needed
   - npm install
   - npm run dev
3. Frontend:
   - cd frontend
   - npm install
   - npm start

The frontend expects the backend at `http://localhost:5000/api` by default. You can change `REACT_APP_API_URL` env variable in the frontend if needed.

