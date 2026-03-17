# Palette Cart (MERN)

A MERN stack shopping app for selling studio paintings. The client uses Vite + React, and the server uses Node.js + Express + MongoDB (Compass-friendly connection string).

## Setup

1. Start MongoDB locally (Compass works with the same URI).
2. Install dependencies.

```bash
cd server
npm install

cd ..\client
npm install
```

## Seed the database

```bash
cd server
npm run seed
```

## Run the app

```bash
# terminal 1
cd server
npm run dev

# terminal 2
cd client
npm run dev
```

Client: http://localhost:5173
Server: http://localhost:5000

## Notes

- Update `client/.env` if your API runs elsewhere.
- The seed data includes famous paintings from Wikimedia Commons.
