# 🏥 MediTrack — Healthcare Management System

A full-featured Healthcare Management System built as a Capstone Project using React, Redux Toolkit, React Router, Recharts, React Hook Form, and Tailwind CSS.

## 🚀 Features

| Feature | Details |
|---|---|
| 🔐 Authentication | Role-based login (Doctor / Admin / Patient) |
| 🛡️ Protected Routes | Pages restricted by role |
| 📊 Dashboard | Live stats + Line, Pie, Bar charts (Recharts) |
| 📅 Appointments | Full CRUD — add, update status, delete, search, filter |
| 🧑‍🤝‍🧑 Patients | Patient cards with status, blood group, condition |
| ➕ Book Appointment | 3-step multi-step form with full validation (React Hook Form) |
| 👤 Profile | User info + appointment history |
| 🌙 Dark Mode | Full dark mode via Tailwind |
| ⚡ Lazy Loading | React.lazy + Suspense on all pages |
| 🔍 Debounced Search | 350ms debounce on all search inputs |
| ❌ Error Boundary | Loading/failed states throughout |

## 🔐 Demo Login Credentials

| Role    | Email                      | Password    |
|---------|----------------------------|-------------|
| Doctor  | doctor@meditrack.com       | doctor123   |
| Admin   | admin@meditrack.com        | admin123    |
| Patient | patient@meditrack.com      | patient123  |

> Use the Quick Demo buttons on the login page for instant access!

## 🛠️ Tech Stack

- **React 18** (Vite)
- **Redux Toolkit** — global state
- **React Router v6** — protected routing
- **React Hook Form** — multi-step form validation
- **Recharts** — Line, Pie, Bar charts
- **Tailwind CSS** — dark mode + responsive UI
- **Axios** — HTTP client (ready for real API)

## 📁 Project Structure

```
src/
├── app/store.js                    # Redux store
├── features/
│   ├── auth/authSlice.js           # Login / logout / role
│   ├── appointments/               # Appointments CRUD slice
│   └── patients/                   # Patients slice
├── components/
│   ├── Sidebar.jsx                 # Navigation + dark toggle
│   └── StatCard.jsx                # Reusable stat card
├── pages/
│   ├── Login.jsx                   # Auth + demo buttons
│   ├── Dashboard.jsx               # Charts + stats
│   ├── Appointments.jsx            # Table with CRUD
│   ├── Patients.jsx                # Patient cards
│   ├── BookAppointment.jsx         # 3-step form
│   └── Profile.jsx                 # User profile
├── App.jsx                         # Routes + ProtectedRoute
└── main.jsx                        # Entry point
```

## ⚙️ Setup & Run

```bash
# 1. Install dependencies
npm install

# 2. Start dev server
npm run dev

# 3. Build for production
npm run build
```

Open http://localhost:5173 in your browser.

## 🌐 Deploy to Vercel

1. Push project to GitHub
2. Go to https://vercel.com → Import Repository
3. Click Deploy ✅

## ✅ Capstone Requirements Covered

| Requirement | ✅ |
|---|---|
| React (Vite) + ES6+ | ✅ |
| Redux Toolkit | ✅ |
| React Router v6 | ✅ |
| API / Async Thunk | ✅ |
| Search + Filter | ✅ |
| CRUD Operations | ✅ |
| Authentication + Role-based Access | ✅ |
| Multi-step Form with Validation | ✅ |
| Dashboard with Charts | ✅ |
| Dark Mode | ✅ |
| Lazy Loading | ✅ |
| Debounced API calls | ✅ |
| Error Handling | ✅ |
| Deployment Ready | ✅ |

---

Made with ❤️ as a Capstone Project — Frontend Development
