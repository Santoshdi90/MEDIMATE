# MediMate 🩺

MediMate is a modern healthcare consultation and social community platform designed to bridge the gap between patients and healthcare professionals. The platform enables patients to share medical concerns, receive guidance from verified doctors in a structured Q&A environment, chat securely, and schedule consultations.

---

## 🚀 Directory Structure

The project has been reorganized into a unified directory structure under `medimate/`:

```
MediMate/
├── medimate/
│   ├── backend/        # Express API server (PostgreSQL integration)
│   └── frontend/       # React + Vite client application
├── Readme.md           # Project documentation
└── .gitignore          # Repository gitignore settings
```

---

## 🛠️ Technology Stack

### Frontend
- **React.js** (v19)
- **Vite** (Next-generation frontend tooling)
- **Framer Motion** (Smooth transitions & micro-animations)
- **Recharts** (Visual health analytics & feedback statistics)
- **Axios** (HTTP client for API calls)

### Backend
- **Node.js** & **Express.js**
- **JSON Web Tokens (JWT)** (Secure authentication)
- **Bcrypt** (Password hashing)
- **node-pg-migrate** (Database migrations tool)

### Database
- **PostgreSQL** (DBMS storing structured records)

---

## ⚙️ Setup and Installation

### 1. Prerequisites
- **Node.js** (v18 or higher recommended)
- **PostgreSQL** database service running locally

### 2. Clone the Repository
```bash
git clone https://github.com/Santoshdi90/MEDIMATE.git
cd MEDIMATE
```

### 3. Database Initialization
1. Start your local PostgreSQL server.
2. Create the target database `medimate_db`:
   ```sql
   CREATE DATABASE medimate_db;
   ```
3. Initialize the database schema and populate it with seed data:
   ```bash
   cd medimate/backend
   # Import the schema tables, views, and initial data
   psql -U postgres -d medimate_db -f schema.sql
   ```

### 4. Configure Backend Environment
Create a `.env` file in the `medimate/backend/` directory (you can copy `.env.example` as a template):
```env
# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=your_postgres_password
DB_NAME=medimate_db

# Server Configuration
PORT=5001
NODE_ENV=development

# JWT Configuration
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=7d

# CORS Configuration
CLIENT_URL=http://localhost:5174
```
*(Note: Using Port `5001` avoids conflicts with the default macOS AirPlay Receiver port `5000`)*

### 5. Install Dependencies

#### Backend Setup
```bash
cd medimate/backend
npm install
```

#### Frontend Setup
```bash
cd medimate/frontend
npm install --legacy-peer-deps
```

---

## 💻 Running the Application

### 1. Start the Backend Server
```bash
cd medimate/backend
npm start
```
The server will start and listen at **`http://localhost:5001/`**.

### 2. Start the Frontend Application
```bash
cd medimate/frontend
npm run dev
```
The Vite development server will start and be available at **`http://localhost:5174/`** (or `http://localhost:5173/` if available).

---

## 🔒 Key Modules

- **User Authentication**: Secure Login and Registration system with role-based segregation (`doctor` and `patient`).
- **Patient Dashboard**: Post medical queries, view doctor responses, manage active appointments, and feedback history.
- **Doctor Dashboard**: Review patient postings, provide replies/comments, consult through live chats, and view reviews.
- **Appointment Scheduler**: Appointment booking flow with specific slot timings and status management (`pending`, `confirmed`, `cancelled`).
- **Chat System**: Private message logs directly connecting patients to selected doctors.
- **Doctor Feedback**: Rating and review system allowing patients to rate their consultation experience.

---

## 🧑‍💻 Author

**Santosh Savalgi**  
GitHub Repository: [https://github.com/Santoshdi90/MEDIMATE.git](https://github.com/Santoshdi90/MEDIMATE.git)