# MERN E-Commerce Application

Full-stack e-commerce web application with product catalogue, cart, orders, Stripe payment integration, Cloudinary image hosting, and JWT authentication.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Redux, Axios |
| Backend | Node.js, Express |
| Database | MongoDB (Mongoose ODM) |
| Auth | JWT + HTTP-only cookies |
| Payments | Stripe |
| Images | Cloudinary |
| Email | Nodemailer (Gmail SMTP) |

## Features

- User registration, login, password reset via email
- Product listing, search, filtering, pagination
- Shopping cart and order management
- Admin dashboard (product/order/user management)
- Stripe payment processing
- Cloudinary image upload for products and user avatars

## Setup

### 1. Clone and install dependencies

```bash
# Backend
cd backend && npm install

# Frontend
cd frontend && npm install
```

### 2. Configure environment variables

```bash
cp backend/config/config.env.example backend/config/config.env
```

Edit `backend/config/config.env` with your credentials:
- MongoDB URI (local or MongoDB Atlas)
- Cloudinary credentials from [cloudinary.com](https://cloudinary.com)
- JWT secret (any long random string)
- Gmail app password for email notifications
- Stripe keys from [stripe.com/dashboard](https://dashboard.stripe.com)

### 3. Run

```bash
# Backend (port 3000)
cd backend && npm start

# Frontend (port 3001 or auto)
cd frontend && npm start
```

## Project Structure

```
backend/
  app.js              — Express app setup
  server.js           — Server entry point
  controllers/        — Route handlers (product, user, order, payment)
  models/             — Mongoose schemas
  routes/             — Express routers
  middleware/         — Auth, error handling
  utils/              — JWT token, email, API features
  config/
    config.env.example — Environment variable template (copy to config.env)

frontend/
  src/                — React components and Redux store
  public/             — Static assets
```

## Notes

Built following a structured tutorial (Anurag Singh / meAbhiSingh). Demonstrates full-stack architecture knowledge including API design, auth middleware, and third-party service integration.
