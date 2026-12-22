# Allabina — Freelance Marketplace API

Node.js + Express 5 + MongoDB API for a freelance marketplace platform.
Authentication with JWT access + refresh tokens (httpOnly cookie), role-based
access, and freelancer profiles. Built in the module-per-feature style:
thin controllers, services that throw `ApiError`, Joi validation, and
`{ success, data }` / `{ success: false, message }` responses.

## Setup

```bash
npm install
# create a .env file with the variables listed below
npm run dev            # nodemon, http://localhost:3000
```

Required environment variables are validated on boot in `src/config/env.js`
(Joi, fail-fast): `MONGO_URI`, `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`.
Optional: `PORT` (default 3000), `NODE_ENV`, `CLIENT_URL`,
`JWT_ACCESS_EXPIRES`, `JWT_REFRESH_EXPIRES`, `BCRYPT_SALT_ROUNDS`, `PEPPER`,
and the `CLOUDINARY_*` keys for uploads.

## Structure

```
src/
  app.js            Express app: security middleware, route mounting, error handler
  server.js         boot: connectDB() then listen
  config/           env.js (Joi-validated, grouped), db.js, cookie.js
  constants/        roles, order/payment/refund/dispute status, wallet types
  middlewares/      asyncHandler, error.middleware, protect, authorize, validate, rateLimiter
  modules/
    auth/           register, login, refresh, logout
    users/          current user + admin user management
    profiles/       freelancer profiles, avatar/portfolio uploads
  utils/            ApiError, ApiFeatures, token, hash, mapper, pagination, idempotency
```

Each module folder holds its own routes / controller / service / model /
validation files.

## API overview

| Method | Route | Access |
|---|---|---|
| POST | `/api/auth/register` | public |
| POST | `/api/auth/login` | public |
| POST | `/api/auth/refresh` | refresh cookie |
| POST | `/api/auth/logout` | refresh cookie |
| GET | `/api/users/me` | authenticated |
| PATCH | `/api/users/me` | authenticated |
| PATCH | `/api/users/me/password` | authenticated |
| DELETE | `/api/users/me` | authenticated |
| GET | `/api/users` | admin |
| GET | `/api/users/:id` | admin |
| PATCH | `/api/users/:id/status` | admin |
| GET | `/api/profiles/freelancers` | public |
| GET | `/api/profiles/me` | authenticated |
| GET | `/api/profiles/:userId` | public |
| GET | `/api/health` | public |

## Smoke test

```bash
curl http://localhost:3000/api/health
```

## Notes

- Security middleware: helmet, hpp, cors (credentials), compression,
  rate limiting on auth routes, 10kb JSON body limit.
- Passwords are hashed with bcryptjs; tokens are signed with separate
  access/refresh secrets from the environment.
- Orders, payments, wallets, and disputes constants are defined in
  `src/constants/`; those modules are the next build phase.
