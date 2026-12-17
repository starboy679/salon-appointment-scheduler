# 💈 Salon Appointment Scheduler

An interactive command-line application built with Bash and PostgreSQL that allows customers to browse salon services and book appointments.

The application stores customer information and appointment records in a relational database, helping manage salon bookings through a simple terminal interface.

This project was completed as part of the **freeCodeCamp Relational Database Certification**.

## 🛠️ Technologies

- Bash
- PostgreSQL
- SQL

## ✨ Key Features

- Displays available salon services from the database.
- Allows customers to select a service using its ID.
- Collects customer phone numbers and appointment times.
- Checks whether a customer already exists.
- Registers new customers automatically.
- Prevents duplicate customer phone numbers using a UNIQUE constraint.
- Stores appointments linked to customers and services.
- Validates service selections and handles invalid input.
- Uses SQL queries from Bash to interact with PostgreSQL.

## 🗂️ Database Structure

The database contains three relational tables:

| Table | Description |
|---|---|
| `services` | Stores available salon services |
| `customers` | Stores customer names and phone numbers |
| `appointments` | Stores bookings linked to customers and services |

### Database Relationships

- Each appointment references a customer through `customer_id`.
- Each appointment references a service through `service_id`.
- Customer phone numbers are unique.
- Primary and foreign keys maintain data integrity.

## 📁 Project Files

- `salon.sh` — Interactive Bash application for selecting services, registering customers, and booking appointments.
- `salon.sql` — PostgreSQL database dump containing the schema, constraints, and initial service records.

## 🚀 Getting Started

### Prerequisites

- PostgreSQL
- Bash
- `psql` command-line tool

### 1. Restore the Database

```bash
psql -U postgres -f salon.sql
```

The SQL dump creates the `salon` database and assigns ownership to the `freecodecamp` role. Make sure this role exists and has the required database privileges.

### 2. Make the Script Executable

```bash
chmod +x salon.sh
```

### 3. Run the Application

```bash
./salon.sh
```

The script connects using the PostgreSQL role `freecodecamp` and database `salon`.

## 🎯 Skills Demonstrated

- Bash Scripting
- PostgreSQL
- SQL Queries
- Relational Database Design
- Primary and Foreign Keys
- Data Integrity and Constraints
- Database Integration
- Command-Line Application Development
- Input Validation

## 📜 Certification

Completed as part of the [freeCodeCamp Relational Database Certification](https://freecodecamp.org/certification/starboy249/relational-database-v8).

## 👨‍💻 Author

**Abdalbagi Mokhtar**

GitHub: [@starboy679](https://github.com/starboy679)
