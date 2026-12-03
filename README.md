# SQL CITY 🚗🌆

**Learn SQL one getaway at a time.** An animated, open-world crime-game style website where every **row is a car**, every **table is a building**, and every **query is a mission**.

Watch a query get typed out, then watch the city run it on a top-down map:

| Clause | On the map |
|---|---|
| `FROM` | Cars roll out of the **cars** garage |
| `WHERE` | Police checkpoint: failing cars get towed to the **impound** lot |
| `ORDER BY` | Sorting yard: waits for *every* car, reshuffles, releases them in order |
| `LIMIT n` | Toll gate that slams shut after *n* cars |
| `GROUP BY` | One parking lot per district; each lot sends one summary truck (`COUNT`, `MAX`) |
| `JOIN` | Crew vans leave the **crews** building and pair with matching cars; unmatched rows go to **NO MATCH** |

## Missions
1. **First Ride**: `SELECT * FROM cars;` (7 rows)
2. **Checkpoint**: `WHERE speed > 150` (5 rows)
3. **Street Race Rankings**: `ORDER BY speed DESC` (7 rows)
4. **Top 3 Getaway**: `ORDER BY speed DESC LIMIT 3` (3 rows)
5. **Turf War**: `GROUP BY district` with `COUNT(*)` and `MAX(speed)` (3 rows)
6. **Crew Connections**: `JOIN crews ON c.owner_id = cr.id` (6 rows)
7. **Free Roam**: build your own query from dropdowns

Pass a mission to earn a star and cash. Use **REPLAY** and **1x / 2x / 4x** to rewatch.

## Tech
- One self-contained `index.html`: HTML + CSS + vanilla JS + `<canvas>`. No frameworks, no build step, no backend.
- A small entity engine: every car, van and truck has a task queue (`move`, `wait`, `fade`, `call`, `until`). Invisible controller entities act as sync points (e.g. sort only after every car reaches the yard).
- The static city is pre-drawn to an offscreen canvas per mission.
- Every animated result is checked against a reference evaluator; the results were also verified against real SQLite in headless Chrome (all missions plus 45 free-roam combinations).

## Run locally
Open `index.html` in a browser. That's it.

All cars, crews and names are fictional.
