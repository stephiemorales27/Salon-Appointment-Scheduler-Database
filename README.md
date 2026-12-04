# Salon Appointment Scheduler Database

A command-line booking system for a hair salon, built with **Bash** and **PostgreSQL**.

## The business problem

Small salons often manage appointments on paper or in chat messages. That leads to three recurring problems:

- **Lost or duplicated customer records**: the same client is re-entered every visit, with typos in their name or phone number.
- **No single source of truth**: appointments live in notebooks or phones, so nobody can check what was booked and when.
- **Manual, error-prone booking**: staff must remember which services exist and who the customer is.

## The solution

A script that guides the user through a booking and keeps the data consistent in a relational database:

1. Shows the list of available services (Cut, Color, Perm) and validates the choice.
2. Looks up the customer by phone number. If they are new, it asks for their name and creates the record, so each client is stored **once**.
3. Asks for the appointment time and saves it linked to the right customer and service.
4. Confirms the booking, e.g. `I have put you down for a cut at 10:30, Fabio.`

## Database design

Three related tables with foreign keys:

| Table | Purpose |
|---|---|
| `customers` | One row per client (`customer_id`, `phone`, `name`) |
| `services` | Services offered (`service_id`, `name`) |
| `appointments` | Bookings, linking a customer and a service to a time |

## Repository contents

- `salon.sh`: the booking script
- `salon.sql`: database dump to rebuild everything

## How to run

```bash
# Rebuild the database
psql -U postgres < salon.sql

# Run the scheduler
chmod +x salon.sh
./salon.sh
```

## Skills practiced

- Bash scripting: functions, loops, conditionals, user input
- PostgreSQL queries from the shell (`SELECT`, `INSERT`)
- Relational modeling with primary and foreign keys
- Input validation and reusing existing records

## Possible improvements

- Prevent double-booking the same time slot
- Validate phone and time formats
- Add cancellation and rescheduling
- Replace the CLI with a web or WhatsApp interface

## Credits

Built as part of the freeCodeCamp Relational Databases certification.
