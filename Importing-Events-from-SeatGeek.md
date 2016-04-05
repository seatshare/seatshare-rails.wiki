## Getting Started

Before you begin, ensure that your seed data has been created properly by logging into the `/admin` route.

SeatGeek import is available on any `Entity` that has a correctly formatted `import_key`. For example:

```
https://api.seatgeek.com/2/events?performers.slug=nashville-predators&venue.id=2195
```

Any other string for the `import_key` would be ignored in the import process.

## Update Seed Data

The seed data will not contain the correct import key for the majority of entities. Instead, run this to update the records:

```bash
$ bundle exec rake seatgeek:update_entities
```
## Batch Import

This command will update events for any active group. It is run nightly in production.

```bash
$ bundle exec rake seatgeek:update_events
```

## Manual Import

Browse to a particular `Entity` record in ActiveAdmin and click one of the two buttons available:

1. `SeatGeek Import` -- Creates a new event or updates the `start_time`, `date_tba` and `time_dba` fields.
1. `SeatGeek Import (Overwrite Data)` -- Overwrites all fields, including the ``event_name` and `description` fields.