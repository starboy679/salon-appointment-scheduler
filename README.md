# Salon Appointment Scheduler

A Bash script that talks to a PostgreSQL database to list services, collect customer details, and book salon appointments.

Built as part of the freeCodeCamp **Relational Database** certification.

## Tech
- Bash
- PostgreSQL

## Usage
Restore the database, then run the script:

    psql -U postgres < salon.sql
    chmod +x salon.sh
    ./salon.sh

## Files
- `salon.sh` – interactive scheduling script
- `salon.sql` – database dump (customers, services, appointments)
