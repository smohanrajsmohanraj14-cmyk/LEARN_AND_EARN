# LEARN AND EARN

A complete BCA final-year project: a gamified learning and reward platform with
a **Flask + SQLite API**, a **responsive student web app**, a **Flutter student
app**, a **dark admin dashboard**, and a **MySQL/XAMPP schema** for the project
report and database lab work.

Students register with email OTP verification, practise subjects through timed
1, 2, 5 and 10-mark quizzes, earn points for every correct answer, redeem demo
rewards, refer classmates, review their history and climb a leaderboard. Admins
manage students, subjects, questions, rewards, redemptions, reports, settings and
audit logs.

> **Legal / demo notice:** all reward points are non-cash demo units with no
> monetary value. There are no withdrawals, cash payouts, money games or
> guaranteed earnings. The project is an educational demonstration only.

---

## 1. What is included

| Component | Technology | Location |
| --- | --- | --- |
| Flask REST API | Python 3, Flask, PyJWT, stdlib `sqlite3` | `backend/` |
| Student web app | Vanilla HTML, CSS, JavaScript SPA | `backend/static/app/` |
| Admin dashboard | Vanilla HTML, CSS, JavaScript SPA | `backend/static/admin/` |
| Flutter student app | Flutter, `http`, `shared_preferences`, `intl` | `mobile_app/` |
| Runtime database | SQLite (auto-created and seeded) | `backend/instance/` |
| MySQL/XAMPP schema | MySQL 5.7+ / MariaDB 10.3+ | `database/schema.sql` |
| Project documentation | Markdown, Mermaid diagrams | `docs/` |
| Regression tests | Python smoke test (39 checks) | `backend/tests/` |

### Feature highlights

- Email/password registration with 6-digit OTP verification and resend.
- JWT authentication with separate student and administrator roles.
- 8 seeded subjects, each with 1, 2, 5 and 10-mark question categories.
- 160 seeded multiple-choice questions with explanations, difficulty and source
  references. The engine supports up to 50 questions per attempt.
- Random question selection, per-category timer, instant grading and immediate
  point credit, completion bonus and full answer review.
- Exact question set stored per attempt (`quiz_attempt_questions`) so reviews
  remain accurate even if the question bank later changes.
- Points wallet with a double-entry-style transaction log, source breakdown,
  reward catalogue and redemption workflow.
- Redemptions debit the wallet on request and automatically refund it on
  rejection or cancellation.
- Referral codes, email-verification-gated bonuses, self-referral and duplicate
  account protection.
- Lifetime-points leaderboard that is unaffected by reward redemptions.
- Quiz history, result review, in-app notifications and profile/password
  management.
- Admin modules for dashboard, students, subjects, categories, questions,
  rewards, reward settings, referral codes, referrals, redemptions,
  transactions, reports, app settings and audit logs.
- Responsive layouts for desktop, tablet and phone.

---

## 2. Quick start (Windows, zero database setup)

Open PowerShell in the project root (`E:\project\LEARN_AND_EARN`):

```powershell
# 1. Create and activate a virtual environment (one time)
py -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Install dependencies (one time)
pip install -r backend\requirements.txt

# 3. Run the Flask server
python backend\app.py
```

Open:

| URL | Purpose |
| --- | --- |
| `http://127.0.0.1:5000/` | Redirects to the student web app |
| `http://127.0.0.1:5000/app/` | Student web app |
| `http://127.0.0.1:5000/admin/` | Admin dashboard |
| `http://127.0.0.1:5000/api/health` | API health check |

On first run the server creates `backend/instance/learn_and_earn.db` from
`database/schema_sqlite.sql` and seeds demo data automatically.

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.txt
python backend/app.py
```

### Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Student | `arjun@demo.com` | `Student@123` |
| Student | `priya@demo.com` | `Student@123` |
| Student | `rahul@demo.com` | `Student@123` |
| Student | `sneha@demo.com` | `Student@123` |
| Student | `vignesh@demo.com` | `Student@123` |
| Student | `divya@demo.com` | `Student@123` |
| Administrator | `admin@learnandearn.local` | `Admin@123` |

In demo mode the API returns the OTP in the response and the UI displays it, so
registration can be tested without an email provider.

### Reset the demo data

Stop the server, delete the database file, and restart:

```powershell
Remove-Item backend\instance\learn_and_earn.db
python backend\app.py
```

The schema and seed data are recreated on startup.

---

## 3. Flutter app

See [`mobile_app/README.md`](mobile_app/README.md) for full instructions. In
short:

```bash
cd mobile_app
flutter create .      # generates Android/iOS/web/desktop runners
flutter pub get
flutter run           # Android emulator uses http://10.0.2.2:5000 automatically
```

For a physical device or a different backend:

```bash
flutter run --dart-define=API_BASE_URL=http://192.168.1.10:5000
```

The Flutter client contains the same student features as the web app: auth and
OTP, dashboard, subjects, quizzes, results, wallet, rewards, referrals,
leaderboard, history, notifications and profile settings.

---

## 4. MySQL / XAMPP schema

The Flask demo intentionally runs on SQLite so the project starts with no
database server. `database/schema.sql` is the equivalent **MySQL/MariaDB**
schema for XAMPP, DB lab submissions and the report. It includes InnoDB tables,
foreign keys, indexes, lookup seeds and a default administrator.

Import it with phpMyAdmin or the XAMPP shell:

```bash
mysql -u root -p < database/schema.sql
```

It creates the `learn_and_earn` database and uses `utf8mb4`.

> The Python data-access layer in this demo uses SQLite (`?` placeholders and
> `sqlite3`). Running the API directly on MySQL would require a MySQL adapter;
> the MySQL file is the deployment/reference schema, not the demo runtime.

---

## 5. Configuration

Copy `.env.example` to `.env` to override defaults. `backend/config.py` loads it
automatically when `python-dotenv` is installed.

| Variable | Default | Purpose |
| --- | --- | --- |
| `SECRET_KEY` | development value | JWT signing key — change in production |
| `JWT_EXPIRY_HOURS` | `72` | Student token lifetime |
| `ADMIN_JWT_EXPIRY_HOURS` | `12` | Admin token lifetime |
| `LEARN_DB_PATH` | `backend/instance/learn_and_earn.db` | SQLite file |
| `AUTO_SEED` | `true` | Seed an empty database at startup |
| `DEMO_MODE` | `true` | Return the OTP in API responses |
| `OTP_EXPIRY_MINUTES` | `10` | OTP validity window |
| `DAILY_QUIZ_QUESTIONS` | `10` | Questions per daily quiz |
| `HOST` / `PORT` | `127.0.0.1` / `5000` | Flask bind address |
| `FLASK_DEBUG` | `1` | Development reloader/debug mode |

If the backend runs on another machine or port, pass the base URL to Flutter with
`--dart-define=API_BASE_URL=...`.

---

## 6. API overview

All API responses use a small envelope:

```json
{ "data": { } }
```

Errors use:

```json
{ "error": "Human readable message", "code": "OPTIONAL_CODE" }
```

Authenticated requests send `Authorization: Bearer <token>`.

| Group | Representative endpoints |
| --- | --- |
| Auth | `POST /api/auth/register`, `/verify-otp`, `/login`, `GET /api/auth/me`, `PATCH /api/auth/profile`, `GET /api/auth/notifications` |
| Subjects | `GET /api/subjects`, `/subjects/:id`, `/categories`, `/leaderboard`, `/home`, `/meta` |
| Quiz | `POST /api/quiz/start`, `POST /api/quiz/:id/answer`, `POST /api/quiz/:id/submit`, `GET /api/quiz/result/:id`, `GET /api/quiz/history` |
| Wallet | `GET /api/wallet`, `/wallet/transactions`, `/rewards`, `/redemptions`; `POST /api/rewards/:id/redeem`, `/redemptions/:id/cancel` |
| Referral | `GET /api/referral` |
| Admin | `POST /api/admin/login`, `GET /api/admin/dashboard`, student/subject/question/reward/redemption/report/settings routes under `/api/admin/*` |

The complete route list is in `backend/routes/`.

---

## 7. Project structure

```text
LEARN_AND_EARN/
├─ backend/
│  ├─ app.py                 Flask entry point and static app serving
│  ├─ config.py              Environment configuration
│  ├─ database.py            sqlite3 helpers, schema setup and seed hook
│  ├─ seed.py                Demo users, wallets, rewards, settings
│  ├─ seed_questions.py      8 subjects × 4 categories × 5 questions
│  ├─ routes/                Auth, subjects, quiz, wallet, referral, admin APIs
│  ├─ services/              Scoring, OTP, referrals, audit helpers
│  ├─ utils/                 Security, validation, response helpers
│  ├─ static/app/            Student web SPA
│  ├─ static/admin/          Admin dashboard SPA
│  └─ tests/smoke_test.py    End-to-end API regression test
├─ database/
│  ├─ schema_sqlite.sql      Runtime SQLite schema
│  └─ schema.sql             MySQL/XAMPP schema and seed lookups
├─ mobile_app/               Flutter student client
├─ docs/                     Abstract, design, dictionary, manual, testing report
├─ .env.example
├─ .gitignore
└─ README.md
```

---

## 8. Tests

Run the full API smoke test from the project root:

```powershell
.\.venv\Scripts\python.exe backend\tests\smoke_test.py
```

The test uses a throw-away SQLite database, so demo data is untouched. It covers
health, registration, OTP, referrals, login, dashboards, quiz start/answer/submit,
result review, history, wallet, rewards, leaderboard, admin login and moderation,
reports, audit logs and question management.

Expected result:

```text
PASSED: 39   FAILED: 0
All smoke tests passed.
```

Flutter checks (after installing the Flutter SDK):

```bash
cd mobile_app
flutter analyze
flutter test
```

---

## 9. Security and integrity notes

- Passwords are hashed with PBKDF2-SHA256 via Werkzeug; plaintext is never stored.
- JWTs carry `sub`, `role`, `iat` and `exp`; student and admin guards are separate.
- Every SQL statement is parameterized. No string interpolation of user input.
- Quiz answers are hidden until an answer is submitted or the result is reviewed.
- Duplicate answers to the same question are rejected.
- Redemption debits, approvals and refunds are transactional ledger operations.
- Referral rewards are credited only after the referee verifies their email;
  self-referrals and duplicate accounts are blocked.
- Admin actions are written to an audit log.
- CORS is enabled for `/api/*` to support the Flutter and browser clients.

For a real deployment: change `SECRET_KEY`, set `DEMO_MODE=false`, add a real
email provider, use HTTPS, restrict CORS origins, run behind a production WSGI
server, and disable debug mode.

---

## 10. Documentation

- [`docs/01_abstract.md`](docs/01_abstract.md) — abstract, objectives, scope
- [`docs/02_system_design.md`](docs/02_system_design.md) — architecture, ER,
  DFD, quiz/redemption flows
- [`docs/03_database_dictionary.md`](docs/03_database_dictionary.md) — tables and
  columns
- [`docs/04_user_manual.md`](docs/04_user_manual.md) — student and admin steps
- [`docs/05_testing_report.md`](docs/05_testing_report.md) — test cases and
  results

---

## 11. Limitations

- The demo runs on SQLite; MySQL is provided as a schema/reference deployment.
- Email OTP delivery is simulated in demo mode; no SMTP provider is bundled.
- Reward fulfilment is a manual admin approval process; there are no cash
  payouts by design.
- The Flutter platform folders are generated with `flutter create .` because the
  repository ships the Dart source and configuration only.

# LEARN AND EARN

## About the Project
Learn and Earn is a web-based application
that helps users learn and earn rewards.

## Technologies Used
- Python Flask
- HTML
- CSS
- JavaScript
- MySQL

## Features
- User Registration and Login
- Learning Modules
- User Dashboard
- Rewards System

## Installation
1. Download the project.
2. Install Python requirements.
3. Configure the database.
4. Run the Flask application.

## Project Type
BCA Final Year Project
