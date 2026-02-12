# 💰 FinWise – Your AI Financial Coach

A premium, AI-powered personal finance dashboard built with **React, Node.js, Express, and MongoDB**.

FinWise helps users track expenses, manage financial goals, and gain real-time financial insights with a clean, responsive and modern UI.

---

## 🚀 Tech Stack

### 🎨 Frontend
- React (Vite)
- Tailwind CSS
- Context API
- Axios

### ⚙️ Backend
- Node.js
- Express.js
- MongoDB (Mongoose ODM)
- JWT Authentication
- bcrypt for password hashing

---

## ✨ Features

- 🔐 Secure User Authentication (JWT-based login & registration)
- 💳 Transaction Tracking & Categorization
- 📊 Financial Data Visualization
- 🎯 Financial Goal Management
- ⚡ Real-time Data Fetching & Updates
- 📱 Fully Responsive Design
- 🧠 AI-powered Financial Insights (Coming Soon)

---

## 📂 Project Structure

FINANCE/
│
├── backend/
│ ├── node_modules/
│ ├── scripts/
│ │ └── check-goals.js
│ ├── src/
│ ├── tests/
│ │ ├── auth.test.js
│ │ ├── goals.test.js
│ │ ├── preferences.test.js
│ │ └── transactions.test.js
│ ├── .env
│ ├── .env.example
│ ├── package.json
│ └── ...
│
├── frontend/
│ ├── dist/
│ ├── public/
│ ├── src/
│ │ ├── components/
│ │ ├── context/
│ │ ├── pages/
│ │ ├── utils/
│ │ ├── App.jsx
│ │ ├── index.css
│ │ └── main.jsx
│ ├── index.html
│ ├── tailwind.config.js
│ ├── vite.config.js
│ ├── package.json
│ └── ...
│
└── README.md


---

## ⚙️ Environment Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/finwise.git
cd finwise

###  Backend Setup
cd backend
npm install

Create a .env file inside backend/:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_key


Start backend server:

npm run dev


Backend runs on:

http://localhost:5000

🎨 Frontend Setup
cd frontend
npm install
npm run dev


Frontend runs on:

http://localhost:5173

🧪 Running Backend Tests
cd backend
npm test

🔐 Security Implementation
Password hashing using bcrypt
JWT-based authentication
Protected API routes using middleware
Environment variables for sensitive data

🌍 Deployment Options
Frontend → Vercel / Netlify
Backend → Render / Railway / AWS
Database → MongoDB Atlas

🚀 Future Enhancements
AI-based spending predictions
Smart budgeting assistant
Email alerts for goals
Advanced analytics dashboard
