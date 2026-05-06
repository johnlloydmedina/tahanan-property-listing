# Agent Instructions

This repository is a production-minded MVP for Tahanan, a Philippine property listing platform.

## Working Style

- Understand the existing Laravel code before editing.
- Prefer small, reviewable changes.
- Do not rewrite large areas without approval.
- Follow existing Laravel, Livewire, Blade, Tailwind, and database patterns.
- Do not invent product requirements, user roles, database columns, or business rules.
- Ask when a business rule is unclear.

## Tech Stack

- Laravel 12
- PHP 8.3
- Livewire
- Alpine.js
- Tailwind CSS
- MySQL
- Laravel Sail / Docker

## Product Direction

Tahanan is a local, Filipino, approachable property listing platform.

The MVP focuses on:

1. Public property browsing
2. Search and filters
3. Property details pages
4. User registration and login
5. Owners, agents, and brokers posting listings
6. Logged-in users viewing poster contact details
7. Listing expiration after 90 days
8. Admin controls for removing suspicious or invalid listings

## Before Coding

Check:

- PROJECT_CONTEXT.md
- database migrations
- Eloquent models
- Livewire components
- Blade views
- routes/web.php
- existing tests

## During Coding

- Use Laravel conventions.
- Keep business logic out of Blade when possible.
- Prefer Form Requests or Livewire validation for user input.
- Use Eloquent relationships clearly.
- Protect routes with middleware.
- Never expose hidden contact information to guests.
- Never hardcode secrets.
- Keep UI simple and mobile-friendly.

## After Coding

Report:

1. Files changed
2. What changed
3. How to verify
4. Risks or follow-up work