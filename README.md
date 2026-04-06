# MeroKirana 🌿 — Full-Stack Grocery E-Commerce

A premium, production-ready e-commerce platform for Nepal with **React + Tailwind CSS** frontend, **Node.js/Express** backend, **PostgreSQL** database, and **Khalti** payment integration.

---

## 📁 Project Structure

```
project2/
├── client/          # React + Vite + Tailwind CSS frontend
│   └── src/
│       ├── api/     # Axios API client
│       ├── components/  # Navbar, Footer, ProductCard, ProtectedRoute
│       ├── context/     # AuthContext, CartContext
│       └── pages/       # All 10 pages
└── server/          # Node.js + Express backend
    ├── routes/      # auth, products, cart, orders, recipes, admin
    ├── middleware/  # JWT auth guard
    ├── db.js        # PostgreSQL connection
    ├── schema.sql   # Database schema + seed data
    └── index.js     # Express entry point
```

---

## 🚀 Setup Instructions

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- A Khalti merchant account (sandbox or production)

### 1. Database Setup

```bash
# Create the PostgreSQL database
psql -U postgres -c "CREATE DATABASE merokirana;"

# Run the schema and seed data
psql -U postgres -d merokirana -f server/schema.sql
```

### 2. Server Setup

```bash
cd server

# Copy and edit environment variables
cp .env .env.local   # then edit with your actual values

# Edit .env
# DB_PASSWORD=your_postgres_password
# KHALTI_SECRET_KEY=your_khalti_secret_key

# Start dev server
npm run dev
# Server runs on http://localhost:5000
```

### 3. Client Setup

```bash
cd client

# Start dev server
npm run dev
# App runs on http://localhost:5173
```

---

## 🔑 Default Admin Login

| Email | Password |
|-------|----------|
| admin@merokirana.com | password |

> ⚠️ Change this in production! The seed SQL uses bcrypt hash for `password`.

---

## 💳 Khalti Payment

This app uses **Khalti v2 API** (ePay).

1. Sign up at [khalti.com](https://khalti.com) → Get a test secret key
2. Add to `server/.env`: `KHALTI_SECRET_KEY=your_test_key`
3. Use Khalti test credentials for sandbox payment

**Flow:**
1. User clicks "Pay with Khalti" → backend creates order → gets `payment_url` from Khalti
2. User pays on Khalti's hosted page
3. Khalti redirects to `/payment/verify?pidx=...`
4. Backend verifies, marks order as `paid`, clears cart

---

## 📦 Pages

| Route | Page | Auth |
|-------|------|------|
| `/` | Home / Shop | Public |
| `/product/:id` | Product Detail | Public |
| `/recipes` | Seasonal Recipes | Public |
| `/login` | Login | — |
| `/register` | Sign Up | — |
| `/reset-password` | Reset Password | — |
| `/cart` | Shopping Cart | ✅ Required |
| `/checkout` | Checkout + Khalti | ✅ Required |
| `/payment/verify` | Payment Result | ✅ Required |
| `/orders` | My Orders | ✅ Required |
| `/admin` | Admin Dashboard | 🔐 Admin only |

---

## 🎨 Design System

**Editorial Freshness** — "The Digital Greenhouse"
- Primary: Forest Green `#006b1b`
- Secondary: Earthy Orange `#874e00`
- Surface: Mint `#ddffe2`
- Typography: Plus Jakarta Sans + Inter
- Style: Glassmorphism, Organic Asymmetry, No-Line Rule

---

## 🛠️ API Endpoints

| Method | Endpoint | Auth |
|--------|----------|------|
| POST | `/api/auth/register` | — |
| POST | `/api/auth/login` | — |
| GET | `/api/products` | — |
| GET | `/api/products/:id` | — |
| GET | `/api/cart` | JWT |
| POST | `/api/cart` | JWT |
| DELETE | `/api/cart/:id` | JWT |
| POST | `/api/orders/initiate-payment` | JWT |
| POST | `/api/orders/verify-payment` | JWT |
| GET | `/api/admin/stats` | Admin JWT |
| GET | `/api/admin/orders` | Admin JWT |

---

## 📝 Environment Variables

```env
# server/.env
PORT=5000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=merokirana
DB_USER=postgres
DB_PASSWORD=your_password
JWT_SECRET=your_jwt_secret_here
KHALTI_SECRET_KEY=your_khalti_secret
KHALTI_BASE_URL=https://dev.khalti.com/api/v2
CLIENT_URL=http://localhost:5173
```
