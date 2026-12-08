# Authentication System

A secure, session-based **authentication and authorization REST API** built with Node.js, Express.js and MongoDB. It covers the full account lifecycle: registration with **email OTP verification**, login with **short-lived JWT access tokens** and **rotating refresh tokens**, multi-device session management, and a **password reset flow** with OTPs, all protected by rate limiting on OTP requests.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [API Reference](#api-reference)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Testing the API](#testing-the-api)
- [Security Design](#security-design)
- [Possible Improvements](#possible-improvements)
- [Author](#author)

---

## Features

- **User registration** with duplicate username/email checks
- **Email verification** using a 6-digit OTP sent through Gmail (Nodemailer + OAuth2)
- **Login** allowed only for verified users, using username or email
- **JWT authentication** with a 5-minute access token and a 7-day refresh token
- **Refresh-token rotation:** every refresh issues a new refresh token, stored as a hash
- **Session management:** each login creates a database session (IP, user agent, expiry) that can be revoked
- **Logout** from the current device, or **logout from all devices**
- **Protected routes** through authorization middleware that validates both the token and the session
- **Forgot / reset password** flow using OTPs; all sessions are cleared after a reset
- **OTP rate limiting:** 60-second cooldown, maximum 5 sends per hour, maximum 5 wrong attempts per OTP
- **Auto-cleanup:** MongoDB TTL indexes delete expired OTPs and sessions automatically
- **Consistent API responses** and centralized error handling

## Tech Stack

| Area | Technology |
| --- | --- |
| Runtime | Node.js (ES Modules) |
| Framework | Express.js 5 |
| Database | MongoDB with Mongoose |
| Authentication | JSON Web Tokens (`jsonwebtoken`) |
| Password / OTP hashing | `bcrypt` |
| Cookies | `cookie-parser` (httpOnly refresh-token cookie) |
| Email | Nodemailer with Gmail OAuth2 |
| Logging | Morgan |
| Configuration | dotenv |
| Dev tooling | nodemon |

## Project Structure

```
Authentication-System/
├── index.js                          # Entry point: connects to MongoDB, then starts the server
├── package.json
└── src/
    ├── app.js                        # Express app: middleware, routes, error handler
    ├── config/
    │   ├── config.js                 # Reads environment variables in one place
    │   ├── db.js                     # MongoDB connection
    │   └── otp.constants.js          # OTP cooldown, window, max sends, expiry
    ├── routes/
    │   └── user.routes.js            # Public and protected route definitions
    ├── controllers/
    │   └── user.controller.js        # Business logic for every endpoint
    ├── middleware/
    │   ├── auth.middleware.js        # verifyjwt: protects private routes
    │   └── errorHandler.middleware.js# Sends all errors in one JSON format
    ├── models/
    │   ├── user.model.js             # User schema, password hashing, token generation
    │   ├── session.model.js          # One document per login session
    │   └── otp.model.js              # Hashed OTPs for email verification / password reset
    ├── services/
    │   └── email.service.js          # Nodemailer transporter and sendEmail()
    └── utils/
        ├── ApiError.js               # Custom error class with status code
        ├── ApiResponse.js            # Standard success response format
        ├── asyncHandler.js           # Forwards async errors to the error handler
        ├── emailVerificaionOtpTemplate.js  # OTP generator + verification email HTML
        └── passwordResetOtpTempelate.js    # Password reset email HTML
```

**Request flow:** `index.js` → `app.js` → `routes` → (`auth.middleware` for private routes) → `controller` → `models` / `services` → `ApiResponse` or `ApiError` → `errorHandler`.

## How It Works

### 1. Registration and email verification

1. `POST /register` creates the user (`verified: false`) and the password is hashed with bcrypt before saving.
2. A 6-digit OTP is generated, **hashed with bcrypt**, stored in the `OTP` collection with a 5-minute expiry, and emailed to the user.
3. `POST /verify-email` checks the OTP (expiry, attempt limit, bcrypt comparison). The OTP is consumed atomically, so it can only be used once, and the user becomes `verified`.
4. `POST /resend-otp` issues a new OTP, with the cooldown and hourly limit enforced by an atomic database update.

### 2. Login, sessions and tokens

1. `POST /login` checks the credentials and that the email is verified.
2. A **session** document is created (hashed refresh token, IP, user agent, 7-day expiry).
3. The server returns a **5-minute access token** in the response body and sets the **7-day refresh token** as an `httpOnly`, `Secure`, `SameSite=Strict` cookie.
4. Clients send the access token as `Authorization: Bearer <token>`.
5. When it expires, `POST /refresh-token` reads the cookie, validates the session, and returns a new access token plus a new rotated refresh token.

### 3. Authorization middleware (`verifyjwt`)

For every protected route the middleware:
1. Reads the Bearer token and verifies its signature and expiry
2. Confirms `tokenType` is `access`
3. Looks up the matching session and checks it is **not revoked and not expired**
4. Loads the user (without the password) and attaches `req.user` and `req.session`

Because the session is checked on every request, logging out takes effect immediately even if the access token has not yet expired.

### 4. Password reset

1. `POST /forgot-password` sends a password-reset OTP to a verified email (with its own cooldown and hourly limit).
2. `POST /reset-password` verifies the OTP, enforces a minimum password length of 8, saves the new hashed password, and **deletes all of the user's sessions**, forcing re-login everywhere.

## API Reference

Base URL: `/api/v1/users`

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| POST | `/register` | Public | Register a new user and send a verification OTP |
| POST | `/verify-email` | Public | Verify email with the OTP |
| POST | `/resend-otp` | Public | Resend the verification OTP |
| POST | `/login` | Public | Log in and receive tokens |
| POST | `/refresh-token` | Public (needs cookie) | Get a new access token and rotate the refresh token |
| POST | `/forgot-password` | Public | Send a password-reset OTP |
| POST | `/reset-password` | Public | Reset the password using the OTP |
| GET | `/getuser` | Private | Get the logged-in user's profile |
| POST | `/logout` | Private | Revoke the current session |
| POST | `/logout-all-device` | Private | Revoke all of the user's sessions |

### Request bodies

```jsonc
// POST /register
{ "username": "vaibhav", "email": "user@example.com", "password": "StrongPass123" }

// POST /verify-email
{ "email": "user@example.com", "otp": "123456" }

// POST /resend-otp   and   POST /forgot-password
{ "email": "user@example.com" }

// POST /login  (username OR email, plus password)
{ "email": "user@example.com", "password": "StrongPass123" }

// POST /reset-password
{ "email": "user@example.com", "otp": "123456", "newPassword": "NewStrongPass123" }
```

### Response format

Success:
```json
{
  "status": 200,
  "message": "User LoggedIn Successfully!!",
  "data": { "username": "vaibhav", "email": "user@example.com", "accessToken": "<jwt>" },
  "success": true
}
```

Error:
```json
{
  "success": false,
  "message": "Incorrect Password",
  "data": null,
  "errors": []
}
```

### Common status codes

| Code | Meaning |
| --- | --- |
| 400 | Missing or invalid input |
| 401 | Invalid credentials, invalid/expired token, or revoked session |
| 404 | User or OTP not found |
| 409 | User already exists, or OTP already used |
| 410 | OTP expired |
| 429 | OTP cooldown, hourly limit, or maximum attempts reached |
| 502 | Email could not be sent |

## Getting Started

### Prerequisites

- Node.js 18 or later
- A MongoDB instance (local or MongoDB Atlas)
- A Google Cloud project with Gmail OAuth2 credentials (for sending OTP emails)

### Installation

```bash
git clone https://github.com/Vaibhav-Soni-9505/Authentication-System.git
cd Authentication-System
npm install
```

Create a `.env` file in the project root (see below), then start the dev server:

```bash
npm run dev
```

The server connects to MongoDB first and then starts listening on `PORT` (default `3000`).

## Environment Variables

```env
PORT=3000

# Base MongoDB URI WITHOUT a database name or trailing slash.
# The app appends "/auth" automatically.
MONGODB_URI=mongodb://127.0.0.1:27017

ACCESSTOKEN_SECRET=your_long_random_access_secret
REFRESHTOKEN_SECRET=your_long_random_refresh_secret

# Gmail OAuth2 (used by Nodemailer)
GOOGLE_USER=your_gmail_address@gmail.com
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REFRESH_TOKEN=your_google_refresh_token
```

Use two **different** long random strings for the access and refresh secrets. Never commit your `.env` file; it is already listed in `.gitignore`.

## Testing the API

Use Postman or any API client.

1. `POST /api/v1/users/register`, then check your inbox for the OTP.
2. `POST /api/v1/users/verify-email` with the OTP.
3. `POST /api/v1/users/login` and copy the `accessToken` from the response.
4. Call `GET /api/v1/users/getuser` with the header `Authorization: Bearer <accessToken>`.
5. Try `POST /api/v1/users/refresh-token` (the refresh-token cookie is sent automatically by Postman's cookie jar).
6. Try `POST /api/v1/users/logout`, then call `/getuser` again to see the revoked session return `401`.

> The refresh-token cookie is `Secure` and `SameSite=Strict`, so it is intended for HTTPS (browsers also accept it on `localhost`).

## Security Design

- Passwords and OTPs are stored **only as bcrypt hashes**
- OTPs are **short-lived (5 minutes)**, **single-use**, and **attempt-limited**
- OTP sending is **rate-limited** per user using atomic MongoDB updates, which avoids race conditions
- The refresh token lives in an **httpOnly cookie**, so it is not readable by JavaScript
- **Server-side sessions** allow immediate revocation (single device or all devices)
- Password reset **invalidates all existing sessions**
- Secrets are read from environment variables and kept out of Git
- A centralized error handler returns consistent errors without leaking stack traces

## Possible Improvements

- Rate limiting on the login and register endpoints (for example with `express-rate-limit`)
- Use `crypto.randomInt` instead of `Math.random` for OTP generation
- Request validation with a schema library such as Joi or Zod
- Automated tests (Jest and Supertest)
- Role-based access control (admin / user)
- Swagger / OpenAPI documentation

## Author

**Vaibhav Soni**
[GitHub](https://github.com/Vaibhav-Soni-9505) | [LinkedIn](https://linkedin.com/in/vaibhavsoni9505)
