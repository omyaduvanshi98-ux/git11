# git11
git11 — AI Workspace for GitHub Engineering Teams
git11 connects to your GitHub organization and automatically generates documentation for any repository, enables natural language codebase Q&A, and manages team access with enterprise-grade permissions.

## What it does

**AI Documentation Generation**
Connect your GitHub org. git11 reads your repositories with read-only access and generates structured, accurate documentation automatically. No manual writing required.

**Natural Language Codebase Q&A**
Ask your codebase anything in plain English.
- "How does the authentication flow work?"
- "Where is the payment integration?"
- "What does this service do?"

Get accurate, context-aware answers from the actual code.

**Enterprise Access Control**
- Owner, Admin, Member roles across your organization
- Granular repository-level permissions
- Real-time audit logs for every action
- API key management with SHA-256 hashing

**Repository Templates**
Define your organization's standard repository structure once. Every new project inherits it automatically. Consistent architecture across your entire org from day one.

## Security

- Read-only GitHub App permissions by default
- Source code never stored permanently
- No write permissions requested
- All data encrypted in transit and at rest
- API keys hashed before storage, shown once at creation

## Tech Stack

- Frontend: React, TypeScript, Tailwind CSS
- Backend: Supabase (PostgreSQL, Auth, Realtime)
- AI: Claude API
- Email: Resend
- Deployment: Vercel
- Integration: Official GitHub App

## Get Started

Free to try at [git11.xyz](https://git11.xyz)

Connect your GitHub organization and generate your first repository documentation in under two minutes.

## Links

- Website: [git11.xyz](https://git11.xyz)
- Documentation: [git11.xyz/docs](https://git11.xyz/docs)

---

Built for engineering teams who move fast and cannot afford documentation debt.
