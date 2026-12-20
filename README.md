# EventHive – Event Booking System

EventHive is a PostgreSQL-based event booking and ticketing system. It manages users, events, and bookings while demonstrating relational database design and essential SQL queries.

## Features
- Three relational tables: `users`, `events`, and `bookings`.
- Primary keys, foreign keys, and `CHECK` constraints.
- Attendee and organizer roles.
- Booking confirmation and cancellation.
- Ticket availability and price tracking.
- Passwords stored as hashes.
- Automatic timestamps using `TIMESTAMPTZ`.

## Database Tables

**1. Users**
- `id`, `name`, `email`, `password`, `role`
- `created_at`, `updated_at`

**2. Events**
- `id`, `title`, `description`, `category`
- `date`, `location`, `total_seats`, `available_seats`
- `price`, `organizer_id`
- `created_at`, `updated_at`

**3. Bookings**
- `id`, `event_id`, `attendee_id`
- `tickets_booked`, `total_price`, `status`
- `created_at`, `updated_at`

## Table Relationships

- Users → Events: One-to-Many
- Users → Bookings: One-to-Many
- Events → Bookings: One-to-Many

## ERD

ERD LINK : https://drawsql.app/teams/humain-islam/diagrams/assaignment-3/docs

## SQL Queries

The `queries.sql` file contains four queries:

1. **INNER JOIN:** Retrieve complete booking history, including cancelled bookings.
2. **NOT EXISTS:** Find events that have never been booked.
3. **WHERE:** Find available tech events starting from February 1, 2027.
4. **GROUP BY & HAVING:** Calculate confirmed bookings, tickets sold, and revenue for events with more than two confirmed bookings.

## Key Concepts
- Relational database design.
- Primary and foreign keys.
- Constraints and timestamps.
- INNER JOIN and NOT EXISTS.
- WHERE, GROUP BY, and HAVING.
- COUNT and SUM aggregations.

## Viva Video

- Link: https://drive.google.com/drive/folders/1g87sG2FgFiqADLjWMYt45osl4RsufA-J

## Conclusion

EventHive demonstrates PostgreSQL database design, relationship management, booking operations, and practical SQL query techniques.