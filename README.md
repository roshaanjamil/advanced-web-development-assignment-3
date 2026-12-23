# Assignment 3 — Login & Registration System with JWT Authentication

A full-stack web application built for the **Advanced Web Development** course. Users can register an account, log in, and view a protected dashboard. Authentication is handled with **JSON Web Tokens (JWT)**, and passwords are secured with **bcrypt** hashing.

**Course:** Advanced Web Development
**Assignment:** 3

## Group Members

| # | Name | Registration Number |
|---|---|---|
| 1 | Roshaan Jamil | 24014119-223 |
| 2 | Umer Farooq | 24014119-116 |
| 3 | Roha Ali | 24014119-250 |

## Technology Stack

| Layer | Technology | Why we chose it |
|---|---|---|
| Frontend | React 18 + Vite | Modern, fast, beginner-friendly; Vite gives instant dev server and simple config |
| Styling | Plain CSS (one stylesheet) | No extra libraries to learn; fully responsive |
| Backend | Node.js + Express.js | Simple routing and middleware — perfect for REST APIs and JWT middleware |
| Database | MongoDB (via Mongoose) | Easy local setup (no credentials needed), flexible documents, unique indexes |
| Authentication | JSON Web Token (jsonwebtoken) | Stateless token auth, standard in industry, supports expiry |
| Password security | bcrypt | Industry-standard one-way hashing with salt |
| Validation | express-validator (backend) + inline checks (frontend) | Validation enforced on the server, duplicated in the UI for good UX |
| API testing | Automated test script (`tests/api-tests.mjs`) + manual browser testing | Every requirement verified end-to-end (see `docs/TESTING_REPORT.md`) |
| Version control | Git + GitHub | Required for submission |

## Features

- **Registration page** with Full Name, Contact Number, Email, Password — all validated on both frontend and backend before anything is saved
- **Login page** that verifies credentials against the database (bcrypt comparison)
- **JWT issued on successful login only** — signed with a secret from an environment variable, expiring after 1 hour
- **Protected Dashboard** — the token is verified by the backend on every visit; typing the dashboard URL without a valid token redirects to Login
- **Logout** — removes the token from Local Storage and returns to Login
- **Responsive design** — works on mobile and desktop
- **Clear error/success messages** for every failure case (duplicate email, weak password, wrong credentials, expired session, server problems)

## Screenshots

### Register Page
![Register Page](docs/screenshots/01-register-page.png)

### Login Page
![Login Page](docs/screenshots/02-login-page.png)

### Dashboard (after login)
![Dashboard](docs/screenshots/03-dashboard.png)

### Register Page on Mobile (375px)
![Register Mobile](docs/screenshots/04-register-mobile.png)

## Project Structure

```
awd-assignment4-jwt-auth/
├── .env.local              # real local configuration (gitignored - never uploaded)
├── .env.example            # safe template with placeholders (committed)
├── .gitignore
├── package.json            # root scripts (install-all, dev, server, client, test)
├── backend/
│   ├── server.js           # Express app entry point
│   ├── config/db.js        # MongoDB connection
│   ├── models/User.js      # User schema (name, contact, email, password hash)
│   ├── middleware/authMiddleware.js   # JWT verification (protect) middleware
│   ├── routes/             # authRoutes, dashboardRoutes
│   ├── controllers/        # authController (register/login), dashboardController
│   └── validators/         # express-validator rules
├── frontend/
│   ├── index.html
│   ├── vite.config.js      # envDir=.. so the root .env.local is shared
│   └── src/
│       ├── main.jsx        # entry: BrowserRouter + AuthProvider
│       ├── App.jsx         # routes (public + protected)
│       ├── styles.css      # all styling, responsive
│       ├── components/     # Navbar, ProtectedRoute
│       ├── context/        # AuthContext (token + user state, login/logout)
│       ├── pages/          # Register, Login, Dashboard
│       └── services/api.js # every backend call in one place
├── tests/
│   └── api-tests.mjs       # automated API test suite (20 tests)
└── docs/                   # testing report, explanation, viva notes, screenshots
```

## Getting Started

### Prerequisites

- Node.js 18+ installed
- MongoDB installed and running locally (default: `mongodb://127.0.0.1:27017`)

### 1. Configure the environment file

Copy the example and edit it:

```bash
cp .env.example .env.local
```

Then open `.env.local` and set your values:

| Variable | Meaning | Example |
|---|---|---|
| `MONGO_URI` | MongoDB connection string | `mongodb://127.0.0.1:27017/awd_assignment` |
| `PORT` | Backend port | `5000` |
| `JWT_SECRET` | Secret key used to sign tokens — generate your own! | `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| `JWT_EXPIRES_IN` | Token lifetime | `1h` |
| `VITE_API_URL` | Backend URL used by the frontend | `http://localhost:5000/api` |

> `.env.local` is in `.gitignore` — it is never pushed to GitHub. Only `.env.example` (with placeholders) is committed.

### 2. Install dependencies

```bash
npm run install-all
```

(Installs root, backend and frontend packages.)

### 3. Run the application

Open **two terminals** (or use the combined command):

```bash
# Terminal 1 - backend (http://localhost:5000)
npm run server

# Terminal 2 - frontend (http://localhost:5173)
npm run client
```

Or both together:

```bash
npm run dev
```

### 4. Open the app

Visit **http://localhost:5173**

## How to Test Registration and Login

1. Open the app → you land on the **Login** page.
2. Click **Register** (top navigation or the link below the form).
3. Fill in Full Name, Contact Number, Email, Password (min 8 chars, at least 1 letter and 1 number) and click **Register**.
4. You are redirected to **Login** with a success message.
5. Enter the email + password and click **Login**.
6. You are redirected to the **Dashboard**, which shows your profile. The JWT is now in Local Storage (browser DevTools → Application → Local Storage → `authToken`).
7. Try wrong passwords, duplicate emails, or opening `/dashboard` in a private window — every case is handled with a clear message or a redirect to Login.
8. Click **Logout** — the token is removed and you are back at Login.

The full test results are in [docs/TESTING_REPORT.md](docs/TESTING_REPORT.md).

## Security Notes

- Passwords are hashed with **bcrypt** (10 salt rounds) — plain passwords are never stored or returned.
- The JWT secret lives only in `.env.local` on the backend; it is never included in frontend code.
- Login failure always returns the same generic message ("Invalid email or password") so attackers cannot discover which emails exist.
- Protected routes verify the token **with the backend** on every request — a fake or expired token in Local Storage is rejected and cleared.
- `.env.local` is gitignored; `.env.example` contains only placeholders.

## License

MIT (for course purposes).
