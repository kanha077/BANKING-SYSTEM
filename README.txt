Banking System with Encryption (Web-Only Architecture)

Problem Statement
Users need a secure online banking system where transaction records are protected with
encryption. Solution: A web application with login-based customer accounts, encrypted transaction
storage, and support for deposit/withdraw/transfer operations.

High-Level Architecture
Frontend (React/HTML/JS) → Backend (Node.js/Python API) → Database (SQLite/PostgreSQL).
The frontend handles UI, backend manages authentication, transactions, and encryption, while the
database stores user accounts and encrypted transaction records.
Core Components
Frontend: React/HTML/JS for Register/Login, Dashboard, Transactions.
Backend: Node.js/Express or Python/Flask. Handles authentication (bcrypt), transactions,
encryption (AES).
Database: SQLite (local) or PostgreSQL/MySQL (production).

API Endpoints
POST /register - Create new user
POST /login - Authenticate and return JWT
GET /balance - Get account balance
POST /deposit - Deposit money
POST /withdraw - Withdraw money
POST /transfer - Transfer money
GET /transactions - Get user transactions (decrypted).
Database Schema
Users Table: id, username, password_hash, balance, created_at
Transactions Table: id, from_user_id, to_user_id, type, amount, timestamp, encrypted_payload
Encryption & Security
Passwords: stored with bcrypt or Argon2.
Transactions: stored encrypted (AES-256 or demo Caesar/XOR).
Authentication: JWT tokens for session management.
Validation: Prevent invalid/negative amounts, sanitize inputs.
Workflow

Register/Login: User registers, password hashed, JWT issued.
Deposit: Backend updates balance and stores encrypted transaction.
Transfer: Deduct sender, add receiver, encrypted txn stored.
History: Fetch encrypted txns, decrypt, display to user.

Deployment Plan
Development: SQLite DB, local Node.js/Flask backend, React frontend.
Production: Backend on Heroku/AWS, Frontend on Vercel/Netlify, DB as PostgreSQL/MySQL,
encryption keys in environment variables.

Advantages
✔ Easier team collaboration
✔ Faster development & deployment
✔ Built-in encryption/auth libraries
✔ Scalable to cloud
✔ Realistic for real-world systems