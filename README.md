# Mini CRM - Full Stack MERN Application

A production-ready full-stack CRM (Customer Relationship Management) application built with the MERN stack (MongoDB, Express.js, React.js, Node.js). Features secure JWT authentication, CRUD operations, activity logging, pagination, CSV export, and responsive UI.

![MERN Stack](https://img.shields.io/badge/Stack-MERN-green)
![Node.js](https://img.shields.io/badge/Node.js-18+-green)
![React](https://img.shields.io/badge/React-18-blue)
![MongoDB](https://img.shields.io/badge/MongoDB-7+-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📋 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Setup Instructions](#-setup-instructions)
- [MongoDB Setup](#-mongodb-setup)
- [API Documentation](#-api-documentation)
- [Deployment](#-deployment)
- [Testing](#-testing)

---

## ✨ Features

### Authentication Module
- ✅ User Sign Up & Sign In
- ✅ JWT-based authentication (Access + Refresh tokens)
- ✅ Password hashing with bcrypt (12 rounds)
- ✅ Protected backend routes via middleware
- ✅ Protected frontend routes (redirect if not logged in)
- ✅ Token stored securely (httpOnly cookies for refresh, localStorage for access)
- ✅ Token refresh mechanism with rotation
- ✅ Login rate limiting (3 requests per 10 minutes)
- ✅ Role-based access (Admin/User)

### CRM Module
- ✅ Contacts Dashboard with statistics
- ✅ Add, Edit, Delete contacts
- ✅ View contacts list (Table + Card views)
- ✅ Search by name or email
- ✅ Filter by status (Lead/Prospect/Customer)
- ✅ Pagination (10 items per page)
- ✅ Activity logs (add/edit/delete events)
- ✅ CSV export for contacts
- ✅ Form validation (frontend + backend)
- ✅ Responsive layout (mobile-first)

### Technical Features
- ✅ Proper folder structure (MVC pattern)
- ✅ REST API with correct HTTP status codes
- ✅ Input validation (express-validator)
- ✅ Global error handling
- ✅ Mongoose pagination
- ✅ Schema validation
- ✅ Unit tests (backend + frontend)
- ✅ Security headers (Helmet)
- ✅ CORS configuration
- ✅ Response compression
- ✅ Dockerized backend

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT (React)                       │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│   │  Login   │  │  Signup  │  │Dashboard │  │ Contacts │  │
│   └──────────┘  └──────────┘  └──────────┘  └──────────┘  │
│                      │                                      │
│              ┌───────┴───────┐                              │
│              │  Axios + JWT  │                              │
│              │  Interceptors │                              │
│              └───────┬───────┘                              │
└──────────────────────┼──────────────────────────────────────┘
                       │ HTTP REST API
┌──────────────────────┼──────────────────────────────────────┐
│                SERVER (Node.js + Express)                    │
│              ┌───────┴───────┐                              │
│              │   Middleware   │                              │
│              │ Auth │ Rate   │                              │
│              │ Limit│Validate│                              │
│              └───────┬───────┘                              │
│    ┌─────────────────┼─────────────────┐                    │
│    │                 │                 │                    │
│  ┌─┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐            │
│  │  Auth  │  │  Contacts   │  │  Activity   │            │
│  │ Routes │  │   Routes    │  │   Routes    │            │
│  └─┬──────┘  └──────┬──────┘  └──────┬──────┘            │
│    │                 │                 │                    │
│  ┌─┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐            │
│  │  Auth  │  │  Contact    │  │  Activity   │            │
│  │  Ctrl  │  │    Ctrl     │  │  Log Ctrl   │            │
│  └─┬──────┘  └──────┬──────┘  └──────┬──────┘            │
└────┼─────────────────┼─────────────────┼────────────────────┘
     │                 │                 │
┌────┼─────────────────┼─────────────────┼────────────────────┐
│    │          MongoDB (Mongoose)       │                    │
│  ┌─┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐            │
│  │ Users  │  │  Contacts   │  │  Activity   │            │
│  │ Model  │  │   Model     │  │  Log Model  │            │
│  └────────┘  └─────────────┘  └─────────────┘            │
└─────────────────────────────────────────────────────────────┘
```

### Request Flow
1. Client sends HTTP request with JWT in Authorization header
2. Express middleware validates JWT, rate limits, and input
3. Controller processes request, interacts with MongoDB via Mongoose
4. Response sent back with appropriate HTTP status code
5. If token expired, client automatically refreshes via interceptor

---

## 🛠 Tech Stack

### Backend
| Technology | Purpose |
|------------|---------|
| Node.js 18+ | Runtime |
| Express.js 4 | Web framework |
| MongoDB + Mongoose 8 | Database + ODM |
| JWT (jsonwebtoken) | Authentication |
| bcryptjs | Password hashing |
| express-validator | Input validation |
| express-rate-limit | Rate limiting |
| Helmet | Security headers |
| Jest + Supertest | Testing |

### Frontend
| Technology | Purpose |
|------------|---------|
| React 18 | UI library |
| Vite 5 | Build tool |
| React Router 6 | Routing |
| Axios | HTTP client |
| Tailwind CSS 3 | Styling |
| Lucide React | Icons |
| React Hot Toast | Notifications |
| Vitest | Testing |

---

## 📁 Project Structure

```
CRM-APP/
├── backend/
│   ├── config/
│   │   └── db.js                 # MongoDB connection
│   ├── controllers/
│   │   ├── authController.js     # Auth logic
│   │   ├── contactController.js  # Contact CRUD logic
│   │   └── activityLogController.js
│   ├── middleware/
│   │   ├── auth.js               # JWT authentication
│   │   ├── errorHandler.js       # Global error handler
│   │   ├── rateLimiter.js        # Rate limiting
│   │   └── validate.js           # Input validation
│   ├── models/
│   │   ├── User.js               # User schema
│   │   ├── Contact.js            # Contact schema
│   │   └── ActivityLog.js        # Activity log schema
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── contactRoutes.js
│   │   └── activityLogRoutes.js
│   ├── tests/
│   │   ├── auth.test.js
│   │   ├── contact.test.js
│   │   └── models.test.js
│   ├── utils/
│   │   └── helpers.js
│   ├── .env                      # Environment variables
│   ├── .env.example
│   ├── Dockerfile
│   ├── package.json
│   └── server.js                 # Entry point
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   │   ├── axios.js          # Axios config + interceptors
│   │   │   └── services.js       # API service functions
│   │   ├── components/
│   │   │   ├── common/           # Reusable components
│   │   │   ├── contacts/         # Contact-specific components
│   │   │   └── layout/           # Layout components
│   │   ├── context/
│   │   │   └── AuthContext.jsx   # Auth state management
│   │   ├── pages/
│   │   │   ├── LoginPage.jsx
│   │   │   ├── SignupPage.jsx
│   │   │   ├── DashboardPage.jsx
│   │   │   ├── ContactsPage.jsx
│   │   │   ├── ActivityLogsPage.jsx
│   │   │   └── NotFoundPage.jsx
│   │   ├── tests/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── .env
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── postman/
│   └── CRM-API.postman_collection.json
├── docker-compose.yml
└── README.md
```

---

## 🚀 Setup Instructions

### Prerequisites
- **Node.js** 18+ installed ([Download](https://nodejs.org/))
- **MongoDB** installed locally OR MongoDB Atlas account
- **MongoDB Compass** (for visual database management)
- **Git** installed

### Step 1: Clone the Repository
```bash
git clone <your-repo-url>
cd CRM-APP
```

### Step 2: Setup Backend
```bash
cd backend
npm install
```

Create `.env` file (or copy from `.env.example`):
```env
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/crm_app
JWT_ACCESS_SECRET=your_access_secret_key_here
JWT_REFRESH_SECRET=your_refresh_secret_key_here
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d
CLIENT_URL=http://localhost:5173
LOGIN_RATE_LIMIT_MAX=3
LOGIN_RATE_LIMIT_WINDOW_MS=600000
```

Start the backend:
```bash
npm run dev
```

### Step 3: Setup Frontend
```bash
cd frontend
npm install
```

Create `.env` file:
```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:
```bash
npm run dev
```

### Step 4: Open the Application
- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api
- Health Check: http://localhost:5000/api/health

---

## 🗄 MongoDB Setup

### Option 1: Local MongoDB (MongoDB Compass)

1. **Install MongoDB Community Server** from [mongodb.com/try/download](https://www.mongodb.com/try/download/community)

2. **Open MongoDB Compass**

3. **Connect** with the default connection string:
   ```
   mongodb://localhost:27017
   ```

4. **No need to manually create the database!** When you start the backend server, Mongoose will automatically:
   - Create the `crm_app` database
   - Create collections: `users`, `contacts`, `activitylogs`
   - Create all necessary indexes

5. After running the app, refresh Compass and you'll see the `crm_app` database with all collections.

### Option 2: MongoDB Atlas (Cloud)

1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free cluster
3. Create a database user
4. Whitelist your IP (or use 0.0.0.0/0 for development)
5. Get your connection string
6. Replace `MONGODB_URI` in `.env`:
   ```env
   MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/crm_app?retryWrites=true&w=majority
   ```

### Database Schema

**Users Collection:**
```json
{
  "_id": "ObjectId",
  "name": "String (required, 2-50 chars)",
  "email": "String (required, unique, valid email)",
  "password": "String (hashed, min 6 chars)",
  "role": "String (admin | user, default: user)",
  "refreshTokens": ["String"],
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

**Contacts Collection:**
```json
{
  "_id": "ObjectId",
  "name": "String (required, 2-100 chars)",
  "email": "String (required, valid email)",
  "phone": "String (optional)",
  "company": "String (optional)",
  "status": "String (Lead | Prospect | Customer)",
  "notes": "String (optional, max 1000)",
  "user": "ObjectId (ref: User)",
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

**ActivityLogs Collection:**
```json
{
  "_id": "ObjectId",
  "user": "ObjectId (ref: User)",
  "action": "String (CREATE | UPDATE | DELETE)",
  "entityType": "String (Contact)",
  "entityId": "ObjectId",
  "contactName": "String",
  "details": "String",
  "changes": "Mixed (stores field changes)",
  "createdAt": "Date"
}
```

---

## 📡 API Documentation

### Base URL
```
http://localhost:5000/api
```

### Authentication Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/auth/signup` | Register new user | No |
| POST | `/auth/signin` | Login user | No (Rate Limited) |
| POST | `/auth/refresh` | Refresh access token | No |
| POST | `/auth/logout` | Logout user | Yes |
| GET | `/auth/me` | Get current user | Yes |

### Contact Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/contacts` | Get all contacts (paginated) | Yes |
| GET | `/contacts/:id` | Get single contact | Yes |
| POST | `/contacts` | Create new contact | Yes |
| PUT | `/contacts/:id` | Update contact | Yes |
| DELETE | `/contacts/:id` | Delete contact | Yes |
| GET | `/contacts/stats` | Get contact statistics | Yes |
| GET | `/contacts/export/csv` | Export contacts as CSV | Yes |

### Activity Log Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | `/activity-logs` | Get activity logs (paginated) | Yes |

### Query Parameters (GET /contacts)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | number | 1 | Page number |
| limit | number | 10 | Items per page |
| search | string | - | Search by name/email |
| status | string | - | Filter: Lead/Prospect/Customer |
| sortBy | string | createdAt | Sort field |
| sortOrder | string | desc | Sort order: asc/desc |

### Example Requests

**Sign Up:**
```bash
curl -X POST http://localhost:5000/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com","password":"Test123"}'
```

**Create Contact:**
```bash
curl -X POST http://localhost:5000/api/contacts \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your_access_token>" \
  -d '{"name":"Jane Smith","email":"jane@acme.com","phone":"+1234567890","company":"Acme Corp","status":"Lead"}'
```

---

## 🐳 Docker

### Run with Docker Compose
```bash
docker-compose up --build
```

This will start:
- MongoDB on port 27017
- Backend API on port 5000
- Frontend on port 5173

---

## 🧪 Testing

### Backend Tests
```bash
cd backend
npm test
```

### Frontend Tests
```bash
cd frontend
npm test
```

### Test Coverage
```bash
# Backend
cd backend && npm test -- --coverage

# Frontend
cd frontend && npm run test:coverage
```

---

## 🌐 Deployment

### Backend Deployment (Render / Railway)

1. Push code to GitHub
2. Connect repository to Render/Railway
3. Set environment variables
4. Deploy

### Frontend Deployment (Vercel / Netlify)

1. Push code to GitHub
2. Import project in Vercel/Netlify
3. Set `VITE_API_URL` to your deployed backend URL
4. Deploy

### Environment Variables for Production

**Backend:**
```env
NODE_ENV=production
MONGODB_URI=<your_mongodb_atlas_uri>
JWT_ACCESS_SECRET=<strong_random_secret>
JWT_REFRESH_SECRET=<different_strong_random_secret>
CLIENT_URL=<your_frontend_url>
```

**Frontend:**
```env
VITE_API_URL=<your_backend_url>/api
```

---

## 📄 License

MIT License - feel free to use this project for your assignments and learning.

---

Built with ❤️ using the MERN Stack
