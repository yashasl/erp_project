# Mini ERP - Project Management System

A full-stack MERN ERP-style project management system with role-based access control.

## 🚀 Live Demo
- **Frontend:** https://your-app.vercel.app
- **Backend:** https://your-backend.onrender.com

## 🛠 Tech Stack
- **Frontend:** React, React Router, Recharts, Lucide Icons
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas
- **Auth:** JWT

## 👥 Roles
| Role | Permissions |
|------|------------|
| Admin | Full access — manage all projects, tasks, users |
| Manager | Create/manage projects & tasks, add members |
| Developer | View assigned projects, update task status, add comments |

## 📦 Setup

### Backend
```bash
cd backend
npm install
cp .env.example .env   # then fill in the values
npm run dev
```

### Frontend
```bash
cd frontend
npm install
cp .env.example .env   # optional, only needed for a non-local API
npm start
```

### Environment Variables
| Variable | Where | Description |
|----------|-------|-------------|
| `PORT` | backend | Port the API listens on (default `5000`) |
| `MONGO_URI` | backend | MongoDB connection string (required) |
| `JWT_SECRET` | backend | Secret used to sign auth tokens (required) |
| `CLIENT_URL` | backend | Deployed frontend origin allowed by CORS |
| `REACT_APP_API_URL` | frontend | API base URL (default `http://localhost:5000/api`) |

## 🌐 Deployment
- Backend deployed on **Render**
- Frontend deployed on **Vercel**
