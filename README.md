# Project 48 — Capstone Sprint 2: Backend

> Status: **Done**

Complete Node.js + Express backend for DevLog AI.

## Stack
Node.js · Express · Prisma · PostgreSQL (Neon) · JWT · bcrypt · Groq API

## Key Files (in `14-express-rest-api-setup/backend/`)

| File | Purpose |
|---|---|
| `src/index.js` | Express server entry |
| `src/routes/auth.js` | Register / login / logout / me |
| `src/routes/repositories.js` | Repository CRUD |
| `src/routes/logs.js` | Log CRUD + tag assignments |
| `src/routes/tags.js` | Tag CRUD |
| `src/routes/ai.js` | Chat / generate-log / summarize / RAG |
| `src/services/aiService.js` | Groq AI service module |
| `src/controllers/aiController.js` | AI endpoint logic |
| `prisma/schema.prisma` | All 8 models incl. Conversation + Message |

## Run
```bash
cd 14-express-rest-api-setup/backend && npm install && npm start
```
