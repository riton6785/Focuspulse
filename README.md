# 🌟 FocusPulse

**FocusPulse** is a **full-stack productivity and project management app** that helps users organize projects, tasks, and personal activities while collaborating seamlessly with teammates.  
Never miss a deadline with **automated reminder emails** for tasks, projects, and personal activities.

---

## ✨ Features

### 📁 Project Management
- Create and manage **projects** and **tasks**
- Invite **collaborators** to projects
- Only collaborators can be **assigned tasks**
- Add **task-specific activities** to track detailed progress

### 🧘 Personal Activities
- Manage personal activities in **My Activities** section
- Track, update, and monitor progress independently from projects

### 🤝 Collaboration
- Invite other users as project collaborators
- Assign tasks only to **project collaborators**

### ⏰ Reminders & Notifications
- Automatic email reminders for:
  - Tasks due **today or tomorrow**
  - Projects nearing deadlines
  - Personal activities with upcoming due dates
- Scheduler runs **every 8 hours** to ensure timely notifications

### 🏗️ Clean Architecture
- **Backend:** FastAPI with REST API, database models, CRUD operations, migrations, and schedulers  
- **Frontend:** Next.js with modular UI components and state management  
- Clear separation of concerns for **maintainability** and **scalability**

---

## 📂 Repository Structure

focuspulse/
├─ frontend/ # Next.js app
└─ backend/ # FastAPI app

## 🛠 Environment Variables

### Backend Environment Variables

These variables are used to configure your backend application, database connection, authentication, and email service.

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string for your database. Format: `postgresql://<username>:<password>@<host>/<database>?sslmode=require&channel_binding=require`. Required for the backend to connect to your Neon database. |
| `SECRET_KEY` | Secret key used to sign JWT tokens for authentication. Keep this secure. |
| `ALGORITHM` | Algorithm used for JWT token encoding (e.g., `HS256`). |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Expiration time in minutes for access tokens. Controls how long a user stays logged in. |
| `SMTP_HOST` | Hostname of the SMTP server used to send emails (e.g., `smtp.gmail.com`). |
| `SMTP_PORT` | Port number for the SMTP server (e.g., `587`). |
| `SMTP_USERNAME` | Email address used to send emails. |
| `SMTP_PASSWORD` | App-specific password or real password for the email account. **Do not share publicly.** |
| `FROM_EMAIL` | The email address that will appear as the sender in outgoing emails. |
| `INVITE_BASE_URL` | Base URL used in invitation links sent via email (e.g., `http://localhost:3000`). |

> ⚠ Note: Never commit your `.env` file with real credentials to a public repository.

---

### Frontend Environment Variables

These variables are used to configure your frontend application to communicate with your backend and manage authentication.

| Variable | Description |
|----------|-------------|
| `NEXTAUTH_SECRET` | Secret key used by NextAuth for encrypting session data. Should match backend secret for JWT verification if using JWTs. |
| `NEXT_PUBLIC_BASE_URL_BACKEND` | The base URL of the backend API. Used for API calls from the frontend. Must start with `NEXT_PUBLIC_` to be exposed to the browser. |
| `BACKEND_URL` | Another reference to your backend URL (optional, used in server-side code). |


## 🤝 Contributing

Pull requests are welcome!
For major changes, please open an issue first to discuss what you’d like to change.

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone --recurse-submodules https://github.com/riton6785/focuspulse.git
cd focuspulse

---

cd backend

# Create & activate virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
# Run database migrations
alembic upgrade head
# Start Backend server
uvicorn main:app --reload --host 0.0.0.0 --port 8000

cd frontend

# Install dependencies
npm install

# Start the frontend server
npm run dev
---
