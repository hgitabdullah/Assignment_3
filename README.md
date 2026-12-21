EventHive Event Booking System.

Project Overview
EventHive is a PostgreSQL database project for event booking. It stores users, events and bookings, and reports booking history, events never booked, available tech events, and ticket sales with revenue.

Design Considerations
The database has three tables: users, events and bookings.
Roles and booking statuses have a fixed set of allowed values.
A booking keeps the total price from the time of booking. Later price changes do not change it.
Available seats always stay between zero and total seats.
A cancelled booking restores its seats, stays in the history, and is not counted in sales or revenue.
An organizer can book only events run by someone else.
Passwords are stored as hashes.
Every table has "created_at" and "updated_at" timestamps.

Database Tables
Users Table
- id (Primary Key)
- name (required)
- email (unique, required)
- password (required, hashed)
- role (attendee or organizer, default attendee)
- created_at, updated_at

Events Table
id (Primary Key)
title (required, not unique)
description, category, date, location (required)
total_seats (greater than 0)
available_seats (between 0 and total_seats, starts equal to total_seats)
price (0 or more, two decimal places)
organizer_id (Foreign Key referencing Users)
created_at, updated_at

Bookings Table
id (Primary Key)
event_id (Foreign Key referencing Events)
attendee_id (Foreign Key referencing Users)
tickets_booked (at least 1)
total_price (fixed at booking time)
status (confirmed or cancelled, default confirmed)
created_at, updated_at

