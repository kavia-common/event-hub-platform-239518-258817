# events_database (PostgreSQL)

This container currently provides the PostgreSQL schema for the Event Hub Platform.

## Schema

- `001_init_schema.sql` — initial schema (tables, constraints, indexes, triggers)

### Applying the schema

How you apply this depends on how the platform is orchestrated (Docker Compose / CI / a migration runner).
Common patterns:

```bash
psql "$DATABASE_URL" -f 001_init_schema.sql
```

or, if running inside a Postgres container with init scripts, place the SQL under an init directory that gets executed on first boot.

## Notes

- Uses `pgcrypto` for `gen_random_uuid()`.
- Latitude/longitude are stored as plain doubles (no PostGIS required).
- Moderation report targets use `(target_type, target_id)` to support multiple entity types.
"""
