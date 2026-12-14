# Argument Detective — Thesis Prototype

A lightweight React-free JavaScript + Vite prototype for the Grade XI Analytical Exposition learning website.

## Run locally
1. Install Node.js (LTS).
2. Open this folder in VS Code.
3. Run `npm install`.
4. Run `npm run dev`.
5. Open the local URL shown by Vite.

## Deploy to Vercel
- Create a new GitHub repository named `argument-detective`.
- Upload the CONTENTS of this folder (not the ZIP and not the parent folder).
- Import the new repository into Vercel.
- Framework preset: Vite. Build command: `npm run build`. Output directory: `dist`.

## Important prototype limitations
This version is a front-end interactive prototype. Demo navigation, case challenges, and session scoring work in the browser. Authentication, persistent student accounts, team data, teacher reports, and saved scores are NOT connected yet. Connect Supabase and configure Row Level Security before collecting real student data. Do not place a Supabase service-role key in frontend code.
