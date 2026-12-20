# EventHive — Event & Ticket Booking Database

## Project Overview
EventHive is a PostgreSQL relational database project for an event and ticket booking platform.
It models users (organizers and attendees), events with seat-capacity tracking, and ticket bookings, and answers practical reporting questions such as full booking history, events with zero booking history, upcoming available tech events, and confirmed ticket sales and revenue.

The project demonstrates normalized relational database design (primary keys, foreign keys, `CHECK`, `UNIQUE`, and `NOT NULL` constraints) along with four core PostgreSQL query patterns: `INNER JOIN`, `NOT EXISTS`, `WHERE` filtering with timezone-aware timestamps, and `GROUP BY` + `HAVING` aggregations.

---

## Design Considerations
- The database consists of three tables: `users`, `events`, and `bookings`.
- A user can organize zero or more events (`organizer_id`), and both `attendee` and `organizer` roles can book tickets (an organizer can only book events organized by someone else).
- `role` (`attendee`, `organizer`) and `status` (`confirmed`, `cancelled`) use `CHECK` constraints instead of `ENUM` types so allowed values are easy to evolve.
- Event `title` is not unique because separate events (for example, in different cities or dates) can share the same title.
- `total_seats` must be strictly positive (`> 0`), and `available_seats` is constrained between `0` and `total_seats` inclusive.
- `price` and `total_price` use `NUMERIC(10, 2)` (`>= 0`) so monetary values are stored accurately to two decimal places; `total_price` captures the price snapshot at booking time so later event price updates do not alter past bookings.
- Passwords are stored as hashes, never in plain text.
- Every table includes `created_at` and `updated_at` (`TIMESTAMPTZ`) timestamps populated automatically, with `updated_at` refreshed on updates.

---

## Database Tables

### `users` Table
Stores registered platform accounts (both attendees and organizers).

Attributes:
- `id` (`INTEGER` / `SERIAL`, Primary Key, auto-generated)
- `name` (`VARCHAR(255)`, required / `NOT NULL`)
- `email` (`VARCHAR(255)`, `UNIQUE`, required / `NOT NULL`)
- `password` (`VARCHAR(255)`, required / `NOT NULL`, hashed)
- `role` (`VARCHAR(20)`, `CHECK (role IN ('attendee', 'organizer'))`, default `'attendee'`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, default `NOW()`, required)

---

### `events` Table
Stores events created by organizers along with seat capacity and ticket pricing.

Attributes:
- `id` (`INTEGER` / `SERIAL`, Primary Key, auto-generated)
- `title` (`VARCHAR(255)`, required / `NOT NULL`)
- `description` (`TEXT`, required / `NOT NULL`)
- `category` (`VARCHAR(100)`, required / `NOT NULL`)
- `date` (`TIMESTAMPTZ`, required / `NOT NULL`)
- `location` (`VARCHAR(255)`, required / `NOT NULL`)
- `total_seats` (`INTEGER`, `CHECK (total_seats > 0)`, required)
- `available_seats` (`INTEGER`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)`, required)
- `price` (`NUMERIC(10, 2)`, `CHECK (price >= 0)`, required)
- `organizer_id` (`INTEGER`, Foreign Key referencing `users(id)`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, default `NOW()`, required)

---

### `bookings` Table
Stores ticket reservations linking attendees to events.

Attributes:
- `id` (`INTEGER` / `SERIAL`, Primary Key, auto-generated)
- `event_id` (`INTEGER`, Foreign Key referencing `events(id)`, required)
- `attendee_id` (`INTEGER`, Foreign Key referencing `users(id)`, required)
- `tickets_booked` (`INTEGER`, `CHECK (tickets_booked > 0)`, required)
- `total_price` (`NUMERIC(10, 2)`, `CHECK (total_price >= 0)`, required, snapshot at booking time)
- `status` (`VARCHAR(20)`, `CHECK (status IN ('confirmed', 'cancelled'))`, default `'confirmed'`, required)
- `created_at`, `updated_at` (`TIMESTAMPTZ`, default `NOW()`, required)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| `users` → `events` (`organizer_id`) | 1:N | N:1 | One organizer can organize zero or more events. Each event belongs to one organizer. |
| `users` → `bookings` (`attendee_id`) | 1:N | N:1 | One user can make zero or more bookings. Each booking belongs to one attendee. |
| `events` → `bookings` (`event_id`) | 1:N | N:1 | One event can receive zero or more bookings. Each booking is for one event. |
| `users` ↔ `events` (via `bookings`) | M:N | M:N | Attendance is many-to-many: a user can attend many events, and an event can have many attendees, resolved through the `bookings` junction table. |

---

## ERD
[EventHive Database ERD (drawSQL)](https://drawsql.app/teams/abdul-mannan-mannan/diagrams/eventhive-erd)

---

## `queries.sql` Explanation

All four PostgreSQL queries are written in `queries.sql` in order, each labeled with `-- Query 1` through `-- Query 4`.

---

### Query 1: `INNER JOIN` (Booking History)
Requirement:  
Return `booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, and `status` for every booking (including cancelled ones), ordered by booking ID ascending.

Explanation:  
`bookings` is joined to `users` (`u.id = b.attendee_id`) and `events` (`e.id = b.event_id`) using `INNER JOIN`. Because of the foreign key constraints, every booking has a valid attendee and event. No status filter is applied so both `confirmed` and `cancelled` bookings appear, sorted by `b.id ASC`.

---

### Query 2: `NOT EXISTS` (Events with No Booking History)
Requirement:  
Find events that have never received a booking (events whose bookings were all cancelled still have booking history). Return `event_id`, `title`, and `category` ordered by event ID ascending.

Explanation:  
For each row in `events`, the correlated subquery checks whether any row in `bookings` references `e.id`. `NOT EXISTS` keeps an event only when zero booking rows exist for it, so even an event with only `cancelled` bookings is excluded.

---

### Query 3: `WHERE`, `AND`, and `ORDER BY` (Available Tech Events)
Requirement:  
Find events in the `tech` category that have at least one available seat and start on or after `2027-02-01 09:00:00+06`, returning `event_id`, `title`, `available_seats`, and `price` sorted by start time ascending, then event ID ascending.

Explanation:  
Three conditions are combined with `AND`: `e.category = 'tech'`, `e.available_seats > 0`, and `e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'` (inclusive of the exact cutoff). Results are ordered by `e.date ASC, e.id ASC`.

---

### Query 4: `GROUP BY` and `HAVING` (Ticket Sales and Revenue)
Requirement:  
For events with more than two confirmed bookings, return `event_id`, `title`, `confirmed_bookings`, `tickets_sold`, and `revenue` (from confirmed bookings only), ordered by highest revenue first and smaller event ID first on ties.

Explanation:  
`WHERE b.status = 'confirmed'` filters out cancelled bookings **before** grouping. `GROUP BY e.id, e.title` groups rows per event ID so separate events with the same title stay distinct. `HAVING COUNT(b.id) > 2` then filters out events with two or fewer confirmed bookings **after** `COUNT` and `SUM` are computed. Results are ordered by `revenue DESC, e.id ASC`.

---

## Key Features
- Three-table normalized PostgreSQL schema with `PK`, `FK`, `CHECK`, `UNIQUE`, and `NOT NULL` constraints
- Historical `total_price` snapshot preserved on bookings
- Four reporting queries covering `INNER JOIN`, `NOT EXISTS`, timezone-aware `WHERE` filtering, and `GROUP BY`/`HAVING` aggregations
- Verified against the official `QUERY.md` sample dataset (5 users, 7 events, 15 bookings)

---

## Viva Video
[EventHive Viva Video (Google Drive Folder — Q1 to Q4)](https://drive.google.com/drive/folders/1QbQ_fvHMEODobAP1pf-RQzc5_26o-2Ul?usp=sharing)

---

## Conclusion
EventHive demonstrates how an event and ticket booking platform can be cleanly modeled in PostgreSQL with three related tables and queried using joins, existence checks, parameterized filters, and grouped revenue reports.
