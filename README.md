# FITnow — Fitness Website

A university team project: a fitness web app where users sign up, set a daily
calorie target, log exercises, track calories burned on a dashboard, and see
their BMI.

Built by Bayan, Ealan, Lama, and Nouf (2023).

## Tech stack

- **Node.js + Express** — server and routing
- **EJS** — server-rendered pages (`views/`)
- **MongoDB + Mongoose** — users and sessions
- **express-session + connect-mongodb-session** — login sessions

## Pages

| Route | Page |
| --- | --- |
| `/` and `/main` | Home page |
| `/login` | Log in / sign up |
| `/dashboard` | Calorie tracker, progress ring, BMI (login required) |
| `/profile` | View and update account details (login required) |
| `/logout` | Log out |

## Run locally

You need Node.js and a local MongoDB running on the default port.

```bash
npm install
npm start        # http://localhost:3000
```

For auto-restart during development, install nodemon and use `npm run dev`.

## Configuration

| Environment variable | Default | Purpose |
| --- | --- | --- |
| `SESSION_SECRET` | `dev-only-change-me` | Secret used to sign session cookies. **Set a real random value outside local development.** |

The MongoDB connection string is currently `mongodb://127.0.0.1/usersDB`
(local database, no credentials) in `app.js`.

## Security notes

- Passwords are hashed with Node's built-in `scrypt`. Accounts created before
  hashing was added are upgraded automatically on their next successful login.
- This is a student project, not production-ready: there is no HTTPS, rate
  limiting, or input validation beyond the HTML forms.
