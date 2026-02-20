# GEMINI.md

## Project Overview

This is a small internal web application intended for single-user usage.

The application will be publicly accessible on the web, but authentication access is restricted to only one user.

The main goals of the project are:

- Simplicity
- Maintainability
- Clean code
- High productivity
- Zero overengineering

Scalability, multi-tenant support, and complex abstractions are intentionally avoided.

---

## Tech Stack

### Frontend
- React 18+
- Vite 5+
- TypeScript (strict mode)
- Tailwind CSS
- shadcn/ui

### Backend / BaaS
- Supabase
  - Authentication
  - PostgreSQL Database
  - Storage
  - Row Level Security (RLS)

---

## Project Scope

- Single authenticated user only
- No need for scalability
- No performance optimizations unless needed
- No premature abstractions
- No multi-role or multi-tenant logic

---

## Package Manager

Always use:

- npm

Never use:

- pnpm
- yarn

---

## Environment Variables

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=

---

## Folder Structure

src/
  components/
  pages/
  hooks/
  services/
  lib/
  types/

---

## Folder Responsabilities

components → reusable UI components

pages → route-level components (routes)

hooks → reusable business logic

services → Supabase client and database queries

lib → utilities and helpers

types → shared TypeScript types

---

## Architecture Rules

Keep architecture flat and simple

Avoid unnecessary abstraction layers

Do not introduce new folders without explicit need

Prefer clarity over cleverness

---

## Supabase Rules

All Supabase queries must be centralized inside services/

Supabase client must live in services/supabase.ts

Prefer simple SQL and direct queries

Keep RLS policies minimal and straightforward

Never expose service_role keys in the frontend

---

## Authentication Rules

Only one real user exists

No roles, no permissions system

Authentication is only used to protect access

Simple login flow only

---

## Styling Rules

Use Tailwind CSS exclusively

Use shadcn/ui components as the base UI system

Avoid heavy UI customization

Prefer composition over custom styling logic

---

## Component Rules

Use functional components only

UI components must not contain business logic

Business logic must live inside hooks or services

Components should remain small and composable

---

## TypeScript Rules

Strict typing enabled at all times

Do not use any

Prefer type inference

Shared types must live inside src/types

---

## Code Quality Principles

Clean and readable code

Clear and meaningful naming

Small and focused functions

No premature optimization

No overengineering

---

## AI Behavior Rules

Always follow the defined architecture

Prefer the simplest possible solution

Do not introduce new libraries without explicit request

Do not refactor unrelated code

Make incremental and safe changes

Always explain design decisions clearly

---

## Development Philosophy

If a solution feels complex, it is probably wrong.

Prefer:

Simple code

Predictable patterns

Easy debugging

Straightforward data flow
