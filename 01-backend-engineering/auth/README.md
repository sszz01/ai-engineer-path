# Auth

> use a managed service. but understand the protocol so you can debug it.

**XP: 150** | **Time: 3 days** | **Vibe: 🟢 chill**

## tl;dr

In 2026 the answer is: **Supabase Auth** (or Clerk, or Auth.js). Don't build auth from scratch — that's ego, not engineering. But you need to understand OAuth2, JWTs, and API keys so you can integrate them properly and debug when things break.

## the move

### 1. OAuth2 / OpenID Connect (1.5 hrs)
How "Sign in with Google" works. Authorization code flow, tokens, scopes, refresh tokens. You'll implement this through a library but need to understand the protocol.

### 2. JWTs (45 min)
What's inside, how signing works, why you never store secrets in them, expiry patterns. Decode one at jwt.io and understand every field.

### 3. API keys (45 min)
Hash before storing, scope per key, rate limit per key, rotation strategy. The pattern for letting developers consume your API.

### 4. Row Level Security (1.5 hrs)
Supabase RLS policies. Authorization != authentication. User A can NEVER see User B's data. This is how you build multi-tenant SaaS without a custom auth layer.

## resources

1. **The Copenhagen Book** (thecopenhagenbook.com, free) — Best modern auth guide. Sessions and tokens chapters. (1 hr)
2. **Supabase Auth docs** — Email/password, OAuth providers, RLS policies, Next.js helpers. (45 min)
3. **Auth.js docs** — If using Next.js without Supabase. Session strategy + provider config. (30 min)

## build it (3 hrs) — [skip to here]

**Auth layer for your FastAPI service:**
- Email/password registration + login
- JWT generation and validation
- Protected endpoints (valid token required)
- Role-based access (admin vs user)
- API key generation endpoint for programmatic access
- Rate limiting per API key (Redis)

**Bonus XP (+30):** Add OAuth2 "Sign in with GitHub" flow.

## you're cooked if you can't...

- [ ] Explain the OAuth2 authorization code flow without notes
- [ ] Decode a JWT and name its three parts
- [ ] Explain why you hash API keys before storing them
- [ ] Set up Supabase RLS so users only see their own data
- [ ] Know when to use sessions vs JWTs vs API keys
