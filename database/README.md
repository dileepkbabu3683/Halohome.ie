# Database Schema

## Overview

The Halohome.ie database is built on PostgreSQL and includes tables for managing users, professionals, services, bookings, reviews, payments, and real-time messaging.

## Key Tables

### Users
- Stores customer, professional, and admin account information
- Email-based authentication with password hashing

### Professionals
- Extended user profile for service professionals
- Includes rating, verification status, and experience level

### Services
- Available services offered on the platform
- Supports categories and base pricing

### Professional Services
- Junction table linking professionals to services they offer
- Allows custom pricing per professional

### Bookings
- Core booking records with status tracking
- Links customers to professionals for specific services

### Reviews
- Customer feedback for completed bookings
- 1-5 star rating system

### Payments
- Stripe payment integration records
- Tracks payment status and amounts

### Chat Messages
- Real-time messaging between customers and professionals
- Supports booking-specific conversations

### Professional Availability
- Weekly availability schedule for each professional
- Prevents overbooking

## Running Migrations

```bash
psql -U postgres -d halohome -f schema.sql
```

## Environment Setup

Add to `.env.local`:
```
DATABASE_URL=postgresql://postgres:password@localhost:5432/halohome
```
