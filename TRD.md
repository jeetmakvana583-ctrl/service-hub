# Technical Requirements Document (TRD)

# ServiceHub — Local Service Marketplace

---

# 1. Project Overview

## Project Name

ServiceHub

## Project Type

Local Service Marketplace Web Application

## Objective

Build a scalable marketplace platform where users can book trusted local professionals such as plumbers, electricians, cleaners, painters, carpenters, and AC repair technicians.

The system must support:

* service booking
* real-time tracking
* online payments
* chat system
* provider management
* admin dashboard

---

# 2. Tech Stack

## Frontend

* Next.js
* React
* TypeScript
* Tailwind CSS
* shadcn/ui
* Framer Motion

## Backend

* Node.js
* Express.js

## Database

* MongoDB

## Authentication

* JWT
* Firebase Auth (optional)

## Realtime Features

* Socket.IO

## Maps & Tracking

* Google Maps API

## Payments

* Razorpay

## File Storage

* Cloudinary

## Deployment

* Vercel (Frontend)
* Render/Railway (Backend)

---

# 3. System Architecture

## Architecture Type

Client-Server Architecture

## Main Layers

### Frontend Layer

Handles:

* UI rendering
* state management
* routing
* API calls

### Backend Layer

Handles:

* business logic
* authentication
* booking management
* payment verification
* real-time communication

### Database Layer

Stores:

* users
* providers
* bookings
* reviews
* payments
* chat messages

---

# 4. User Roles

## Customer

Can:

* register/login
* search services
* book providers
* chat with providers
* make payments
* leave reviews

## Provider

Can:

* manage profile
* accept/reject bookings
* update booking status
* manage availability
* view earnings

## Admin

Can:

* manage users
* verify providers
* monitor bookings
* manage payments
* handle complaints

---

# 5. Functional Requirements

# Authentication Module

## Features

* email/password login
* JWT authentication
* forgot password
* role-based access
* protected routes

---

# User Management

## Customer Profile

* name
* phone
* email
* addresses
* booking history

## Provider Profile

* skills
* experience
* pricing
* availability
* ratings
* verification documents

---

# Booking System

## Booking Flow

1. Select service
2. Choose provider
3. Pick date & time
4. Confirm booking

## Booking Status

* Pending
* Accepted
* On The Way
* In Progress
* Completed
* Cancelled

---

# Search & Filter System

## Search Features

* search by service
* search nearby providers
* filter by ratings
* filter by price
* filter by availability

---

# Real-Time Tracking

## Features

* provider live location
* ETA display
* route updates
* booking status updates

---

# Chat System

## Features

* real-time messaging
* image sharing
* timestamps
* read receipts

---

# Payment System

## Features

* Razorpay integration
* payment verification
* invoice generation
* refund support

---

# Ratings & Reviews

## Features

* star ratings
* written reviews
* review moderation

---

# Notification System

## Notification Types

* booking updates
* payment updates
* provider arrival alerts
* promotional notifications

Channels:

* email
* SMS
* push notifications

---

# Admin Dashboard

## Features

* analytics
* user management
* provider verification
* booking monitoring
* payment management
* complaints handling

---

# 6. Non-Functional Requirements

## Performance

* page load under 3 seconds
* API response under 500ms
* realtime updates under 1 second

## Scalability

* support 10,000+ users
* scalable database architecture

## Security

* encrypted passwords
* JWT authentication
* HTTPS only
* secure API validation

## Availability

* 99.9% uptime

## Accessibility

* keyboard navigation
* semantic HTML
* proper color contrast

---

# 7. Database Design

# Users Collection

```json
{
  "_id": "ObjectId",
  "name": "string",
  "email": "string",
  "phone": "string",
  "password": "string",
  "role": "customer/provider/admin",
  "createdAt": "date"
}
```

---

# Providers Collection

```json
{
  "_id": "ObjectId",
  "userId": "ObjectId",
  "skills": ["string"],
  "experience": "number",
  "rating": "number",
  "availability": "boolean",
  "verified": "boolean"
}
```

---

# Bookings Collection

```json
{
  "_id": "ObjectId",
  "customerId": "ObjectId",
  "providerId": "ObjectId",
  "service": "string",
  "status": "string",
  "amount": "number",
  "bookingDate": "date"
}
```

---

# Reviews Collection

```json
{
  "_id": "ObjectId",
  "providerId": "ObjectId",
  "customerId": "ObjectId",
  "rating": "number",
  "comment": "string"
}
```

---

# Payments Collection

```json
{
  "_id": "ObjectId",
  "bookingId": "ObjectId",
  "amount": "number",
  "status": "string",
  "paymentMethod": "string"
}
```

---

# 8. API Structure

# Auth APIs

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/forgot-password
```

---

# Booking APIs

```http
GET /api/bookings
POST /api/bookings
PUT /api/bookings/:id
DELETE /api/bookings/:id
```

---

# Provider APIs

```http
GET /api/providers
GET /api/providers/:id
PUT /api/providers/:id
```

---

# Payment APIs

```http
POST /api/payments/create-order
POST /api/payments/verify
```

---

# Chat APIs

```http
GET /api/messages
POST /api/messages
```

---

# 9. Realtime Events

## Socket Events

### Customer Events

* booking-created
* booking-updated
* provider-location-update
* new-message

### Provider Events

* booking-request
* booking-cancelled
* new-message

---

# 10. Frontend Structure

```text
/app
/components
/features
/hooks
/lib
/services
/store
/types
/utils
```

---

# 11. UI Requirements

## Design Style

* minimal
* premium
* modern
* mobile-first

## Color Palette

```css
Primary: #111827
Accent: #3B82F6
Background: #F9FAFB
Success: #10B981
Warning: #F59E0B
Danger: #EF4444
```

## Fonts

* Satoshi
* Inter

---

# 12. Security Requirements

## Must Include

* bcrypt password hashing
* JWT validation
* rate limiting
* API validation
* XSS protection
* CORS configuration
* environment variables

---

# 13. Performance Optimization

## Optimization Techniques

* image optimization
* lazy loading
* code splitting
* caching
* memoization
* pagination

---

# 14. Deployment Workflow

## Frontend Deployment

* Vercel

## Backend Deployment

* Render/Railway

## Database Hosting

* MongoDB Atlas

## CI/CD

* GitHub Actions

---

# 15. Future Enhancements

## Future Features

* AI recommendations
* voice assistant
* subscription plans
* video consultations
* native mobile apps
* dynamic pricing

---

# 16. Development Phases

# Phase 1

* authentication
* UI setup
* database setup

# Phase 2

* booking system
* provider management
* search functionality

# Phase 3

* realtime chat
* live tracking
* notifications

# Phase 4

* payments
* reviews
* admin dashboard

# Phase 5

* optimization
* deployment
* testing

---

# 17. Testing Requirements

## Testing Types

* unit testing
* API testing
* integration testing
* UI testing
* responsiveness testing
* performance testing

---

# 18. Final Goal

The platform should be:

* scalable
* secure
* responsive
* production-ready
* startup-quality

Inspired by:

* Uber
* Airbnb
* Urban Company
* Swiggy
