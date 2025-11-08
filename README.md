# XShop (MERN) - Minimal E‑commerce Starter

A MERN starter for an e‑commerce UI similar in design spirit to `xshop` with basic features: login/register, product browsing, add/remove cart, and checkout (fake payment). Frontend is React + Vite (JavaScript). Backend is Express + MongoDB + JWT.

## Monorepo Layout

- `backend/` Express API + MongoDB models
- `frontend/` React app (Vite)

## Prerequisites

- Node.js 18+
- MongoDB running locally or a MongoDB Atlas URI

## Setup

1) Backend

```bash
cd backend
npm install
copy .env.example .env   # then edit
# .env
# PORT=4000
# MONGODB_URI=mongodb://127.0.0.1:27017/xshop
# JWT_SECRET=replace-with-a-long-random-secret
# CLIENT_ORIGIN=http://localhost:5173
npm run dev
```

2) Frontend

```bash
cd ../frontend
npm install
# create .env if needed
# VITE_API_BASE=http://localhost:4000/api
npm run dev
```

Open http://localhost:5173

## API Overview

- `POST /api/auth/register` { name, email, password }
- `POST /api/auth/login` { email, password }
- `GET /api/auth/me` Bearer token
- `GET /api/products?q=shirt`
- `GET /api/products/:id`
- `POST /api/products` (auth required) create
- `PUT /api/products/:id` (auth required)
- `DELETE /api/products/:id` (auth required)
- `GET /api/cart` (auth required)
- `POST /api/cart/add` { productId, quantity }
- `POST /api/cart/remove` { productId }
- `POST /api/cart/update` { productId, quantity }
- `POST /api/orders/checkout` { address } (auth required)

## Notes

- Cart is stored on the User document for simplicity.
- Checkout marks order as paid without real payment; plug in a provider later.
- Minimal admin: product create/update/delete requires authentication (treat first user as admin in development).

## Deploy

- Backend: Render, Railway, or any Node host. Set env vars.
- Frontend: Vercel/Netlify. Set `VITE_API_BASE` to your backend URL.

## Attribution

Design inspiration referenced from `xshop` demo: https://x-shop-eight.vercel.app/

