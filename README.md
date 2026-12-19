# Airline Management System

A Python command-line project using SQLite to store and display flight schedules and delay records.

## Features

- Create the required SQLite tables when the program starts.
- Display stored flight numbers, routes, and departure times.
- Search delay records by flight number.
- Use parameterized SQL for the delay search.
- Enforce SQLite foreign-key constraints.

## Database tables

- **Airports**: airport name, city, and country.
- **Flights**: flight number, origin, destination, and scheduled departure.
- **FlightDelays**: delay reason and duration for a flight.

The schedule query joins the Flights table with Airports for both the origin and destination. The delay query joins Flights and FlightDelays.

## Requirements

- Python 3.10+
- SQLite (available through Python's built-in `sqlite3` module)

No additional Python packages are needed.

## Run

From the project directory:

```bash
python AirlineManagementSystem.py
```

Use the menu to view flights, search for a flight's delay record, or exit.

## Tests

```bash
python -m unittest discover -s tests -v
```

The tests cover database setup, repeated initialization, foreign-key enforcement, schedule display, delay lookup, and handling of an empty flight number.

## Limitations

The database contains sample records only. It does not connect to an airline service and does not provide live flight information, ticket booking, passenger management, or payment processing.
