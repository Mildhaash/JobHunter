# JobHunteR

A full-stack job tracker application with AI-powered email parsing, built with Node.js, Express, MongoDB, and vanilla JavaScript frontend.

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Node.js, Express.js
- **Database:** MongoDB (Mongoose)
- **Auth:** Passport.js (Google OAuth, GitHub OAuth), express-session
- **AI Parser:** Express microservice for parsing job-related emails
- **Deployment:** Vercel

## Project Structure

```
JobHunter/
├── frontend/              # Static frontend files
│   ├── Homepage/          # Landing, login, signup, forgot/reset password pages
│   ├── dashboard/         # Dashboard, profile, applications pages
│   ├── shared/            # Shared utilities (loading spinner)
│   └── index.html         # Entry redirect to Homepage
├── backend/               # Express API server
│   ├── config/            # DB connection, Passport config
│   ├── middleware/         # Auth middleware
│   ├── models/            # Mongoose models (User, Application, Account, Session)
│   ├── routes/            # API routes (auth, applications, profile, gmail, forwarding)
│   ├── services/          # Gmail service
│   ├── helpers/           # Email helper, utilities
│   └── server.js          # Entry point
├── AI-parser/             # AI email parser microservice
│   ├── services/          # AI parser, email parser logic
│   └── server.js          # Parser server entry
└── vercel.json            # Vercel deployment config
```

## Setup

### Backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/`:

```env
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
```

```bash
npm start
```

Server runs at `http://localhost:3000`

### AI Parser

```bash
cd AI-parser
npm install
npm start
```

## API Endpoints

### Authentication

| Method | Path | Description | Status Codes |
|--------|------|-------------|-------------|
| POST | `/api/auth/signup` | Create a new account | 201, 400, 409 |
| POST | `/api/auth/login` | Log in | 200, 400, 401 |
| POST | `/api/auth/logout` | Log out (requires auth) | 204, 401 |
| GET | `/api/auth/session` | Check current session | 200, 401 |

### Applications

| Method | Path | Description | Status Codes |
|--------|------|-------------|-------------|
| GET | `/api/applications` | List all user applications | 200 |
| POST | `/api/applications` | Create a new application | 201, 400 |
| GET | `/api/applications/:id` | Get a single application | 200, 404 |
| PUT | `/api/applications/:id` | Update an application | 200, 400, 404 |
| DELETE | `/api/applications/:id` | Delete an application | 204, 404 |

### Profile

| Method | Path | Description | Status Codes |
|--------|------|-------------|-------------|
| GET | `/api/profile` | Get user profile | 200 |
| PUT | `/api/profile` | Update user profile | 200, 400 |

### Gmail Integration

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/gmail` | Gmail API integration |
| POST | `/api/forwarding` | Email forwarding |

## Frontend Pages

- **Homepage** - Landing page with login/signup forms
- **Forgot Password** - Password reset request page
- **Reset Password** - New password page
- **Dashboard** - Main job tracker dashboard with job listings
- **Applications** - Manage job applications
- **Profile** - User profile management

## Authentication

All `/api/applications` and `/api/profile` routes require an `X-Session-Id` header. Obtain a session ID via `/api/auth/login` or `/api/auth/signup`.

## Validation Rules

### Applications
- `company` - required, non-empty string
- `role` - required, non-empty string
- `location` - required, non-empty string
- `date` - required
- `status` - must be one of: `Applied`, `Interview`, `Offer`, `Rejected` (defaults to `Applied`)

### Auth (signup)
- `name` - required, non-empty
- `email` - required, valid format
- `password` - minimum 6 characters

### Profile
- `name` - required, non-empty
- `email` - required, valid format
