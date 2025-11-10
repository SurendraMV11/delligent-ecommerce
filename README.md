# Ecommerce Fullstack Starter

This repository contains a starter e-commerce application (frontend + backend + Postgres DB).

## Structure
- backend/ - Node.js + Express + Sequelize (Postgres)
- frontend/ - React + Vite + Tailwind
- docker-compose.yml - Postgres service for local development

## Quick start
1. Start Postgres: `docker-compose up -d`
2. Backend:
   - `cd backend`
   - Copy `.env.example` to `.env`
   - `npm install`
   - `npm run dev`
3. Frontend:
   - `cd frontend`
   - `npm install`
   - `npm run dev`

Frontend expects backend at `http://localhost:4000/api` by default.


## GitHub

This repository is ready to be pushed to GitHub. The default branch names `main` or `master` are supported in CI. A GitHub Actions workflow is included at `.github/workflows/ci.yml` which runs simple backend and frontend checks on push and PR.

### To initialize a GitHub repo locally and push:

```bash
git init
git add .
git commit -m "Initial commit - ecommerce fullstack starter"
# create repo on GitHub, then:
# git remote add origin git@github.com:youruser/your-repo.git
git branch -M main
git push -u origin main
```

If you want, I can also create the GitHub repository for you (I will need your permission and a personal access token with `repo` scope) — I can guide you step-by-step instead.
