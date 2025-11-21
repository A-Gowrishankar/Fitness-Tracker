# Fitness Trainer

A modern MERN-stack web app for video-based workouts and AI-powered repetition detection. No authentication, payments, or messaging. Built for personal fitness tracking with pose detection and rep counting.

## Features
- Responsive React + Tailwind UI
- Exercise library with YouTube/local videos
- AI Workout: webcam/upload, pose detection, live rep counter
- Real-time overlay HUD, accuracy indicator
- Save results locally and to backend
- REST API for exercises and analytics
- MongoDB Atlas integration
- Seed data for 5 exercises
- Basic CI (lint, test)

## Folder Structure
```
/
  README.md
  package.json
  /frontend
    ...
  /backend
    ...
  .eslintrc
  .prettierrc
  .github/workflows/ci.yml
```

## Local Development
1. Clone repo & install dependencies:
   ```sh
   npm install
   ```
2. Set MongoDB Atlas URI in `backend/.env`:
   ```env
   MONGODB_URI=your_mongodb_atlas_connection_string
   ```
3. Seed exercises:
   ```sh
   cd backend && node src/seed/seedScript.js
   ```
4. Start both apps:
   ```sh
   npm run dev:all
   ```
   - Frontend: http://localhost:5173
   - Backend: http://localhost:5000

## Frontend
- `cd frontend && npm install && npm run dev`
- Vite + React + TailwindCSS
- Webcam/upload support, pose detection, rep counter
- Pages: Home, Library, ExerciseDetail, AIWorkout, Results

## Backend
- `cd backend && npm install && npm run dev`
- Node.js + Express + Mongoose
- REST API: `/api/exercises`, `/api/sessions`

## MongoDB Setup
- Use [MongoDB Atlas](https://www.mongodb.com/atlas)
- Set `MONGODB_URI` in backend `.env`

## Deployment
- Frontend: Vercel
- Backend: Render/Heroku/Railway
- MongoDB: Atlas

## Adding Exercises
- Edit `frontend/src/data/seedExercises.json` or use backend API
- Run seed script to populate DB

## Rep Counting Algorithm
- See `frontend/src/utils/poseUtils.js`
- Finite-state counter, angle thresholds, hysteresis
- Tune sensitivity in AI Workout UI

## Manual Test Plan
- Upload MP4 of 10 sit-ups: expect ~10 reps
- Webcam: perform 15 squats, expect >=12 reps
- Occluded joints: accuracy lowers

## Limitations
- MoveNet model download may be large (~5MB)
- Pose detection accuracy depends on lighting/camera
- No authentication or payments

## Credits
- TensorFlow.js, MediaPipe, TailwindCSS, React

---
See `/frontend` and `/backend` for full code and docs.
