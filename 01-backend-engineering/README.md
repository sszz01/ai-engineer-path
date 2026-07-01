# Phase 1: Backend Engineering

> every AI system is a backend system with an LLM call somewhere in the middle

**Total XP: 1,200** | **Time: 4-5 weeks** | **Vibe: this is the foundation, don't skip**

| Topic | XP | Time | The Point |
|-------|-----|------|-----------|
| [API Design](./api-design/) | 200 | 5-6 days | FastAPI, REST, streaming — the interface to your AI |
| [Databases](./databases/) | 250 | 6-7 days | Postgres, Redis, pgvector — where everything lives |
| [Auth](./auth/) | 150 | 3 days | OAuth2, JWT, API keys — use managed services, understand the protocol |
| [Queues & Workers](./queues-workers/) | 200 | 3-4 days | Background jobs — because LLM calls take 5-30 seconds |
| [Deployment](./deployment/) | 200 | 4-5 days | Docker, CI/CD, Railway — ship your code to the internet |
| [Projects](./projects/) | 200 | ongoing | Build 2-3 backends that handle real traffic |

Most "AI engineers" who can't build a proper API, handle auth, or deploy a service are just prompt engineers with extra steps. Don't be that person.
