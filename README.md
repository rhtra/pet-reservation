# PawPal — Pet Reservation System

A responsive React + TypeScript + Tailwind CSS MVP for pet-care reservations.

## Features
- Pet parent registration and sign-in demo flow
- Pet profile creation, listing, and removal
- Service catalog (grooming, vet consultation, boarding)
- Reservation creation and upcoming reservation list
- Dashboard overview and profile page
- Browser `localStorage` persistence
- Responsive sidebar and mobile navigation

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Build

```bash
npm run build
npm run preview
```

## Demo limitations / production checklist

This is a frontend-only prototype. Registration, sign-in, pet records, and reservations are stored in the current browser's `localStorage`. Passwords are **not secure** in this demo. Do not use real credentials or sensitive information.

Before production, add:
1. An API and database for users, pets, services, and reservations.
2. Server-side password hashing and authentication (secure, HTTP-only cookies or a vetted auth provider).
3. Server-side validation, authorization, rate limiting, and email/phone verification.
4. Real service availability, booking conflict checks, cancellation rules, and payment integration if needed.
5. Privacy policy, terms, and appropriate handling of pet/owner data.

The registration demo creates a local account and signs the user in immediately. Sign out, then use the same email/password to test sign-in.
