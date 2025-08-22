1. Project Title
# Tour & Travel Website Database

2. Introduction

Briefly explain the purpose: a structured database to manage users, destinations, tour packages, bookings, reviews, and contact inquiries.

State that it supports frontend features like filtering, booking management, and reviews.

3. Database Choice

Example: “I chose PostgreSQL because it is relational, supports strong constraints, and is well-suited for handling normalized schemas with multiple relationships. This makes it easier to enforce data integrity compared to NoSQL.”

4. Schema Design

List entities: Users, Destinations, Tour Packages, Bookings, Reviews, Contact Inquiries.

Mention normalization (3NF).

Note relationships:

Users ↔ Bookings (1:M)

Users ↔ Reviews (1:M)

Destinations ↔ Tour Packages (1:M)

Tour Packages ↔ Bookings (1:M)

Destinations ↔ Reviews (1:M)



Name : Abhijeet KOKARE
Email : abhijeetkokare03@gmail.com