# Deployment

> your code on your laptop is worth exactly $0. learn to ship.

**XP: 200** | **Time: 4-5 days** | **Vibe: 🟡 focused**

## tl;dr

2026 deployment for solo/small teams: Vercel (frontend), Railway or Render (backend), Supabase (database/auth). Don't touch raw AWS/GCP until you have a real reason. Managed platforms handle 99% of what you need at 10% of the DevOps pain.

## the move

### 1. Docker (3 hrs)
Dockerfiles, multi-stage builds, docker-compose for local dev, image optimization. Every deployment platform runs containers. Write one Dockerfile, deploy anywhere.

### 2. GitHub Actions CI/CD (1.5 hrs)
Test on every push. Lint on every push. Deploy on merge to main. This is the bare minimum for any project that isn't a toy.

### 3. environment management (45 min)
`.env` files, secrets management, staging vs production configs. Never commit secrets. Ever.

### 4. pick your platform (1.5 hrs)

| Platform | Best For | Cost |
|----------|---------|------|
| **Vercel** | Next.js frontend, edge functions | Free -> $20/mo |
| **Railway** | Python backends, containers, workers | ~$5/mo usage |
| **Render** | Backend + workers + cron jobs | Free -> $7/mo |
| **Supabase** | Postgres + Auth + Edge Functions | Free -> $25/mo |

## resources

1. **Docker "Get Started" guide** — The official one. Follow it all. Then read multi-stage builds. Skip Swarm/K8s. (2 hrs)
2. **GitHub Actions docs — Quickstart** — Set up CI that runs tests on push. Then add deploy. (45 min)
3. **Railway docs — "Deploy FastAPI"** — Your production deployment path. (30 min)

## build it (3 hrs) — [skip to here]

**Deploy your FastAPI + Celery app to the internet:**
- Dockerfile (multi-stage build, optimized image)
- `docker-compose.yml` for local dev (API + worker + Redis + Postgres)
- GitHub Actions: lint -> test -> build on every push
- Deploy to Railway: API service + worker service + Redis
- Environment variables and secrets configured properly
- Verify the whole pipeline end-to-end: push code -> tests pass -> auto-deploy -> app works

**Bonus XP (+50):** Add preview deployments (deploy every PR to a temporary URL).

## you're cooked if you can't...

- [ ] Write a Dockerfile for a Python app from scratch
- [ ] Set up docker-compose for multi-service local dev
- [ ] Have a CI/CD pipeline that runs tests on every push
- [ ] Deploy a real service to Railway or Render
- [ ] Manage environment variables without committing secrets
