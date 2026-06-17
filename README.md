# Natours - Tour Booking Application

A full-stack tour booking web application built with **Node.js**, **Express**, **MongoDB** and **Mongoose**. The application provides a complete RESTful API for tour management along with a server-side rendered website using Pug templates. It features authentication, authorization, payment processing, email notifications, file uploads, geospatial queries and more.

---

## Table of Contents

- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Architecture](#project-architecture)
- [API Reference](#api-reference)
- [Data Modeling](#data-modeling)
- [Authentication & Authorization](#authentication--authorization)
- [Security Implementations](#security-implementations)
- [Performance Optimizations](#performance-optimizations)
- [Error Handling](#error-handling)
- [Email System](#email-system)
- [Payment Integration](#payment-integration)
- [File Upload & Image Processing](#file-upload--image-processing)
- [Geospatial Features](#geospatial-features)
- [Frontend](#frontend)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
---

## Key Features

- **Tour Management** - Full CRUD operations for tours with advanced filtering, sorting, pagination and field limiting
- **User Authentication** - Signup, login, logout with JWT-based authentication stored in secure HTTP-only cookies
- **Role-Based Authorization** - Four roles (user, guide, lead-guide, admin) with granular access control
- **Tour Booking & Payments** - Stripe Checkout integration for secure payment processing
- **Review System** - Users can review tours with ratings; average ratings are calculated and updated automatically using aggregation pipelines
- **Password Management** - Forgot password / reset password flow with email-based token verification
- **User Profile** - Update name, email and profile photo with image resizing
- **Geospatial Queries** - Find tours within a given radius and calculate distances to tours from a point
- **Interactive Maps** - Mapbox GL integration to display tour locations
- **Server-Side Rendering** - Pug template engine for the website frontend
- **Email Notifications** - HTML email templates (welcome email, password reset) with Mailtrap (dev) and SendGrid (prod) transports

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB with Mongoose ODM (v5) |
| Authentication | JSON Web Tokens (JWT) |
| Template Engine | Pug |
| Payment | Stripe Checkout |
| Email | Nodemailer + Mailtrap (dev) / SendGrid (prod) |
| File Upload | Multer (memory storage) |
| Image Processing | Sharp |
| Maps | Mapbox GL JS |
| Frontend Bundler | Parcel |
| HTTP Client (Frontend) | Axios |
| Linting | ESLint (Airbnb config) + Prettier |

---

## Project Architecture

The application follows the **MVC (Model-View-Controller)** pattern with a clear separation of concerns:

```
natours/
├── server.js                 # Entry point - DB connection, server startup, global error handlers
├── app.js                    # Express app configuration - middleware stack, route mounting
├── config.env                # Environment variables (not tracked in git)
│
├── models/                   # Mongoose schemas and models
│   ├── tourModel.js          # Tour schema with virtuals, indexes, middleware
│   ├── userModel.js          # User schema with password hashing, instance methods
│   ├── reviewModel.js        # Review schema with static methods for rating calculations
│   └── bookingModel.js       # Booking schema with tour/user references
│
├── controllers/              # Route handlers (business logic)
│   ├── tourController.js     # Tour CRUD, stats, geospatial, image upload/resize
│   ├── userController.js     # User CRUD, profile update, photo upload/resize
│   ├── authController.js     # Signup, login, logout, protect, restrict, password reset
│   ├── reviewController.js   # Review CRUD with nested route support
│   ├── bookingController.js  # Stripe checkout session, booking CRUD
│   ├── viewsController.js    # Server-side rendered page handlers
│   ├── errorController.js    # Global error handler (dev vs prod responses)
│   └── handlerFactory.js     # Generic CRUD handler factory (DRY pattern)
│
├── routes/                   # Express route definitions
│   ├── tourRoutes.js         # /api/v1/tours - includes nested review routes
│   ├── userRoutes.js         # /api/v1/users - public + protected + admin routes
│   ├── reviewRoutes.js       # /api/v1/reviews - with mergeParams for nested routing
│   ├── bookingRoutes.js      # /api/v1/bookings - protected + admin routes
│   └── viewRoutes.js         # / - server-rendered pages
│
├── utils/                    # Utility classes and functions
│   ├── apiFeatures.js        # Query builder: filter, sort, field limit, paginate
│   ├── appError.js           # Custom operational error class
│   ├── catchAsync.js         # Async error wrapper (eliminates try-catch blocks)
│   └── email.js              # Email class with Pug templates and transport switching
│
├── views/                    # Pug templates
│   ├── base.pug              # Base layout (head, header, footer, scripts)
│   ├── overview.pug          # Tour cards listing page
│   ├── tour.pug              # Individual tour detail page with map and reviews
│   ├── login.pug             # Login form
│   ├── account.pug           # User account settings (profile + password)
│   ├── error.pug             # Error page
│   ├── _header.pug           # Header partial (navigation, auth state)
│   ├── _footer.pug           # Footer partial
│   ├── _reviewCard.pug       # Review card mixin
│   └── email/                # Email templates
│       ├── baseEmail.pug     # Email base layout
│       ├── _style.pug        # Email CSS styles
│       ├── welcome.pug       # Welcome email template
│       └── passwordReset.pug # Password reset email template
│
├── public/                   # Static assets
│   ├── css/style.css         # Main stylesheet
│   ├── img/                  # Images (tours, users, icons)
│   └── js/                   # Frontend JavaScript
│       ├── index.js          # Entry point - event listeners, module imports
│       ├── login.js          # Login/logout API calls
│       ├── mapbox.js         # Mapbox map initialization and markers
│       ├── stripe.js         # Stripe checkout flow
│       ├── updateSettings.js # Profile/password update API calls
│       ├── alert.js          # UI alert notifications
│       └── bundle.js         # Parcel-bundled output
│
└── dev-data/                 # Development seed data and templates
    ├── data/                 # JSON seed files (tours, users, reviews)
    └── img/                  # Sample images
```

---

## API Reference

### Tours

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/v1/tours` | Public | Get all tours (with filtering, sorting, pagination) |
| GET | `/api/v1/tours/:id` | Public | Get a single tour (with reviews populated) |
| POST | `/api/v1/tours` | Admin, Lead Guide | Create a new tour |
| PATCH | `/api/v1/tours/:id` | Admin, Lead Guide | Update a tour (supports image upload) |
| DELETE | `/api/v1/tours/:id` | Admin, Lead Guide | Delete a tour |
| GET | `/api/v1/tours/top-5-cheap` | Public | Aliased route for top 5 affordable tours |
| GET | `/api/v1/tours/tour-stats` | Public | Aggregation pipeline for tour statistics |
| GET | `/api/v1/tours/monthly-plan/:year` | Admin, Lead Guide, Guide | Monthly tour plan for a given year |
| GET | `/api/v1/tours/tours-within/:distance/center/:latlng/unit/:unit` | Public | Geospatial: tours within radius |
| GET | `/api/v1/tours/distances/:latlng/unit/:unit` | Public | Geospatial: distances to all tours |

### Users

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `/api/v1/users/signup` | Public | Register a new user |
| POST | `/api/v1/users/login` | Public | Log in |
| GET | `/api/v1/users/logout` | Public | Log out (clears JWT cookie) |
| POST | `/api/v1/users/forgotPassword` | Public | Request password reset email |
| PATCH | `/api/v1/users/resetPassword/:token` | Public | Reset password with token |
| PATCH | `/api/v1/users/updateMyPassword` | Authenticated | Update current user's password |
| GET | `/api/v1/users/me` | Authenticated | Get current user profile |
| PATCH | `/api/v1/users/updateMe` | Authenticated | Update name, email, photo |
| DELETE | `/api/v1/users/deleteMe` | Authenticated | Deactivate account (soft delete) |
| GET | `/api/v1/users` | Admin | Get all users |
| GET | `/api/v1/users/:id` | Admin | Get a user |
| PATCH | `/api/v1/users/:id` | Admin | Update a user |
| DELETE | `/api/v1/users/:id` | Admin | Delete a user |

### Reviews

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/v1/reviews` | Authenticated | Get all reviews |
| GET | `/api/v1/tours/:tourId/reviews` | Authenticated | Get reviews for a specific tour (nested route) |
| POST | `/api/v1/tours/:tourId/reviews` | User | Create a review for a tour |
| GET | `/api/v1/reviews/:id` | Authenticated | Get a single review |
| PATCH | `/api/v1/reviews/:id` | User, Admin | Update a review |
| DELETE | `/api/v1/reviews/:id` | User, Admin | Delete a review |

### Bookings

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `/api/v1/bookings/checkout-session/:tourId` | Authenticated | Create Stripe checkout session |
| GET | `/api/v1/bookings` | Admin, Lead Guide | Get all bookings |
| POST | `/api/v1/bookings` | Admin, Lead Guide | Create a booking |
| GET | `/api/v1/bookings/:id` | Admin, Lead Guide | Get a booking |
| PATCH | `/api/v1/bookings/:id` | Admin, Lead Guide | Update a booking |
| DELETE | `/api/v1/bookings/:id` | Admin, Lead Guide | Delete a booking |

### Advanced Query Features

All `GET /collection` endpoints support:

- **Filtering**: `?duration=5&difficulty=easy` or `?price[gte]=500&price[lt]=1500`
- **Sorting**: `?sort=price,-ratingsAverage` (prefix `-` for descending)
- **Field Limiting**: `?fields=name,price,ratingsAverage`
- **Pagination**: `?page=2&limit=10` (default: 100 per page)

---

## Data Modeling

### Relationships

```
Tour ──── 1:N (referencing) ──── Review
User ──── 1:N (referencing) ──── Review
Tour ──── N:N (referencing) ──── User (guides)
Tour ──── 1:N (referencing) ──── Booking
User ──── 1:N (referencing) ──── Booking
```

### Key Modeling Decisions

- **Child Referencing** for tour guides (`Tour.guides` stores User ObjectIds) - populated on every find query via query middleware
- **Parent Referencing** for reviews (Review stores `tour` and `user` ObjectIds) - avoids unbounded array growth on the Tour document
- **Virtual Populate** to access reviews from a Tour without persisting the relationship (`Tour.reviews` virtual field)
- **Compound Unique Index** on Review (`{ tour, user }`) prevents duplicate reviews per user per tour
- **GeoJSON** for tour start locations and stop locations, enabling geospatial queries
- **Soft Delete** for users - sets `active: false` instead of removing the document; query middleware filters inactive users automatically

### Mongoose Middleware Used

| Type | Model | Purpose |
|------|-------|---------|
| Document Pre-save | Tour | Auto-generate slug from tour name |
| Document Pre-save | User | Hash password with bcrypt (cost 12) |
| Document Pre-save | User | Set `passwordChangedAt` timestamp |
| Query Pre-find | Tour | Filter out secret tours |
| Query Pre-find | Tour | Populate guide references |
| Query Pre-find | User | Filter out inactive (soft-deleted) users |
| Query Pre-find | Review | Populate user references |
| Query Pre-find | Booking | Populate user and tour references |
| Document Post-save | Review | Recalculate tour average ratings |
| Query Post-findOneAnd | Review | Recalculate tour average ratings on update/delete |

---

## Authentication & Authorization

### JWT-Based Authentication

1. **Token Generation** - On signup/login, a JWT is signed with the user ID and a secret, with a configurable expiration (default: 90 days)
2. **Token Delivery** - Sent both in the JSON response body and as an HTTP-only cookie
3. **Token Verification** - The `protect` middleware extracts the token from the `Authorization: Bearer` header or cookies, verifies it, checks the user still exists, and confirms the password hasn't changed after token issuance
4. **Route Protection** - `router.use(authController.protect)` placed before protected routes acts as a middleware barrier

### Role-Based Access Control

The `restrictTo(...roles)` middleware accepts allowed roles and checks `req.user.role` set by the `protect` middleware. Four roles are defined:

- **user** - Can create reviews, book tours, manage own profile
- **guide** - Can view monthly plans
- **lead-guide** - Can create/update/delete tours, manage bookings
- **admin** - Full access to all resources

### Password Security

- Passwords hashed with **bcrypt** (salt rounds: 12)
- Password field excluded from query results by default (`select: false`)
- Password reset tokens hashed with SHA-256 before storage
- `passwordChangedAt` tracked to invalidate old JWTs after password change

---

## Security Implementations

| Threat | Mitigation | Implementation |
|--------|-----------|----------------|
| **Brute Force / DDoS** | Rate limiting | `express-rate-limit` - 100 requests per IP per hour on `/api` routes |
| **XSS (Cross-Site Scripting)** | Input sanitization | `xss-clean` middleware sanitizes user input |
| **NoSQL Injection** | Query sanitization | `express-mongo-sanitize` strips `$` and `.` from input |
| **HTTP Header Attacks** | Security headers | `helmet` sets various HTTP headers (X-Frame-Options, CSP, etc.) |
| **Parameter Pollution** | Duplicate parameter handling | `hpp` with a whitelist of allowed duplicate fields |
| **Cookie Theft** | HTTP-only cookies | JWT cookie set with `httpOnly: true`; `secure: true` in production |
| **Password Exposure** | Hashing | bcrypt with cost factor 12; password field excluded from queries |
| **Data Leakage** | Field filtering | Users can only update `name` and `email` via `updateMe` (whitelist approach) |
| **Unauthorized Escalation** | Controlled signup | Signup only allows setting `name`, `email`, `password`, `passwordConfirm` fields |
| **Stale Sessions** | JWT invalidation | Password change timestamp checked against JWT `iat` |

---

## Performance Optimizations

### Database Indexing

```javascript
// Compound index for common query patterns (price + rating sorting)
tourSchema.index({ price: 1, ratingsAverage: -1 });

// Single field index for slug-based lookups (tour detail pages)
tourSchema.index({ slug: 1 });

// 2dsphere index for geospatial queries
tourSchema.index({ startLocation: '2dsphere' });

// Compound unique index prevents duplicate reviews
reviewSchema.index({ tour: 1, user: 1 }, { unique: true });
```

### Query Optimization

- **Field Limiting** - API supports selecting only required fields via `?fields=name,price`, reducing data transfer
- **Pagination** - Results are paginated (default 100 per page) to avoid loading entire collections
- **Selective Population** - Guide population excludes unnecessary fields (`-__v -passwordChangedAt`)

### Image Processing

- **Memory Storage** - Multer stores uploads in memory buffers (no disk I/O for temporary files)
- **Sharp** for resizing - user photos resized to 500x500, tour images to 2000x1333
- **JPEG Conversion** - All uploaded images converted to JPEG at 90% quality for consistent file sizes

### Handler Factory Pattern

The `handlerFactory.js` implements **DRY (Don't Repeat Yourself)** by providing generic `getAll`, `getOne`, `createOne`, `updateOne`, and `deleteOne` factory functions. Each controller uses these instead of duplicating CRUD logic, reducing code by approximately 60%.

---

## Error Handling

### Architecture

The application uses a centralized error handling strategy:

1. **`AppError` class** - Custom error class extending `Error` with `statusCode`, `status` and `isOperational` flag
2. **`catchAsync` wrapper** - Wraps all async controller functions, catching rejected promises and forwarding to the global error handler (eliminates repetitive try-catch blocks)
3. **Global error handler** (`errorController.js`) - Differentiates between development and production environments:
   - **Development**: Returns full error details including stack trace
   - **Production**: Returns user-friendly messages for operational errors; generic message for programming errors
4. **Specific error transformers** - MongoDB CastError, duplicate key (11000), validation errors, and JWT errors are caught and converted to operational `AppError` instances
5. **Unhandled Rejection & Uncaught Exception** handlers in `server.js` for graceful shutdown

### Error Response Format

```json
// Development
{
  "status": "fail",
  "error": { ... },
  "message": "Error description",
  "stack": "Error stack trace..."
}

// Production (operational)
{
  "status": "fail",
  "message": "User-friendly error message"
}
```

The error handler also serves rendered error pages for non-API routes.

---

## Email System

The `Email` class provides a reusable email service:

- **Template-based** - Uses Pug templates rendered to HTML, with automatic plain-text conversion via `html-to-text`
- **Transport switching** - Mailtrap in development for email testing; SendGrid in production for delivery
- **Personalized** - Templates receive `firstName` and action `url` for dynamic content
- **Two email types implemented**:
  - `sendWelcome()` - Sent on user signup
  - `sendPasswordReset()` - Sent on forgot password request

---

## Payment Integration

Tour booking is processed through **Stripe Checkout**:

1. Authenticated user clicks "Book Tour" on the tour page
2. Frontend calls `GET /api/v1/bookings/checkout-session/:tourId`
3. Server creates a Stripe Checkout Session with tour details, price, and success/cancel URLs
4. User is redirected to Stripe's hosted payment page
5. On success, the user is redirected back with query parameters (`tour`, `user`, `price`)
6. The `createBookingCheckout` middleware creates the booking record

> **Note**: The current implementation uses query string parameters for the success callback, which is a temporary development approach. See [Future Improvements](#future-improvements) for the production-ready Stripe Webhooks approach.

---

## File Upload & Image Processing

### User Photo Upload

- Single file upload via Multer (`upload.single('photo')`)
- Image stored in memory buffer, then processed with Sharp
- Resized to **500x500px**, converted to JPEG at 90% quality
- Saved as `user-{userId}-{timestamp}.jpeg`

### Tour Image Upload

- Multiple file upload via Multer (`upload.fields()`)
  - 1 cover image (`imageCover`)
  - Up to 3 gallery images (`images`)
- All images resized to **2000x1333px**, converted to JPEG
- Processed in parallel using `Promise.all()` with `Array.map()`

---

## Geospatial Features

### Find Tours Within Radius

```
GET /api/v1/tours/tours-within/300/center/34.1,-118.5/unit/mi
```

Uses MongoDB's `$geoWithin` with `$centerSphere` operator and the `2dsphere` index on `startLocation`.

### Calculate Distances

```
GET /api/v1/tours/distances/34.1,-118.5/unit/mi
```

Uses the `$geoNear` aggregation pipeline stage to calculate distances from a given point to all tour start locations. Supports both miles and kilometers.

---

## Frontend

The frontend is **server-side rendered** using Pug templates with client-side JavaScript for interactive features:

- **Mapbox GL JS** - Interactive maps on tour detail pages showing all tour stop locations with popups
- **Axios** - HTTP client for API calls (login, logout, profile updates, booking)
- **Stripe.js** - Client-side Stripe integration for checkout redirect
- **Parcel Bundler** - Bundles and transpiles frontend JavaScript modules
- **Custom Alert System** - Toast-style notifications for success/error feedback

---

## Getting Started

### Prerequisites

- **Node.js** (v10+)
- **MongoDB** (local instance or MongoDB Atlas)
- **Stripe Account** (for payment features)
- **Mailtrap Account** (for development email testing)
- **Mapbox Account** (for map features)

### Installation

```bash
# Clone the repository
git clone https://github.com/princemathew/natours.git
cd natours

# Install dependencies
npm install

# Set up environment variables
# Create a config.env file in the root directory (see Environment Variables section)

# Import seed data (optional)
node dev-data/data/tour5.js --import

# Start development server
npm start
```

The application will be available at `http://localhost:3000`.

---

## Environment Variables

Create a `config.env` file in the root directory:

```env
NODE_ENV=development
PORT=3000

DATABASE=<your-mongodb-atlas-connection-string>
DATABASE_LOCAL=mongodb://localhost:27017/natours
DATABASE_PASSWORD=<your-db-password>

JWT_SECRET=<your-jwt-secret-key>
JWT_EXPIRES_IN=90d
JWT_COOKIE_EXPIRES_IN=90d

EMAIL_USERNAME=<mailtrap-username>
EMAIL_PASSWORD=<mailtrap-password>
EMAIL_HOST=sandbox.smtp.mailtrap.io
EMAIL_PORT=2525
EMAIL_FROM=hello@natours.io

SENDGRID_USERNAME=<sendgrid-username>
SENDGRID_PASSWORD=<sendgrid-api-key>

STRIPE_SECRET_KEY=<your-stripe-secret-key>
```

---

## Acknowledgments

This project was built as part of a Node.js learning journey, inspired by Jonas Schmedtmann's Node.js course. It demonstrates practical implementation of real-world backend concepts including RESTful API design, authentication, database modeling, security best practices and third-party service integrations.

---

## Author

**Prince Mathew**

---

## License

ISC
