# GymMind

A fitness web app to plan workouts, log meals, track mood and follow your progress with photos. Built by a four-person team as the final project of the 4Geeks Academy full-stack bootcamp.

## Features

- Sign up, log in (email or Google) and password reset by email
- Workout plans and exercise logs
- Food log with nutrition search and meal suggestions
- Daily mood check-in
- Progress tracking with weight and photo gallery
- AI chat assistant

## Stack

React, Flask, PostgreSQL. Also: Vite, SQLAlchemy and Flask-Migrate, JWT auth, Cloudinary for images, Google Gemini for the assistant.

## My part

Authentication (sign up, login, protected routes), user profile and profile editing, profile photo upload with Cloudinary, account deletion, the progress endpoints, and the progress photo gallery (model, endpoints and upload). Based on my commits in the repository; the rest was built by my teammates.

## Screenshots

[CAPTURA]

## Run it locally

Requirements: Python 3.13, Pipenv, Node.js, PostgreSQL.

```bash
# 1. Environment
cp .env.example .env     # then fill in the values (see below)

# 2. Back end (http://localhost:3001)
pipenv install
pipenv run upgrade
pipenv run start

# 3. Front end (in another terminal)
npm install
npm run dev
```

### Environment variables

Back end: `DATABASE_URL`, `FLASK_APP_KEY`, `FLASK_APP`, `FLASK_DEBUG`, `FRONTEND_URL`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, `GEMINI_API_KEY`, `GOOGLE_CLIENT_ID`, `RESEND_API_KEY`, `USDA_API_KEY`, `YOUTUBE_API_KEY`.

Front end: `VITE_BACKEND_URL`, `VITE_GOOGLE_CLIENT_ID`, `VITE_BASENAME`.

Never commit your real keys.
