# Cloud_db — Donor Registry Database

The relational database for a Donor Registry project (Sprint 1): a MySQL 8 schema, seed data, and a Docker Compose file to run it locally. It models organ donors, recipients on a waitlist, donated organs, and proposed donor–recipient matches.

## Data model

| Table | What it stores |
|---|---|
| `hospitals` | Lookup of hospitals (name, city, state) |
| `organ_types` | Lookup of organ types, unique by name |
| `donors` | Donor identity, date of birth, gender, blood type, HLA type, location, hospital |
| `recipients` | Same profile fields plus the organ needed, an urgency score and waitlist date |
| `donations` | A donor's organ: donation date, health rating, and a status of `Available`, `Matched`, `Transplanted`, `Withdrawn` or `Expired` |
| `matches` | A donation paired with a recipient, with a `match_score` and a status of `Proposed`, `Accepted`, `Rejected` or `Cancelled` |

Blood type is an `ENUM` of the eight ABO/Rh groups. Blood type, donation status, match score and match status are indexed, since those are the columns a matching query filters and sorts on. All tables use InnoDB with `created_at` / `updated_at` timestamps.

## Quick start

```bash
git clone https://github.com/TanmayAgarwal123/Cloud_db.git
cd Cloud_db

# create a .env file that defines the MYSQL_ROOT_PASSWORD variable
# (docker-compose reads it through env_file)

docker compose up -d

mysql -h 127.0.0.1 -P 3306 -uroot -p < schema.sql
mysql -h 127.0.0.1 -P 3306 -uroot -p < seed.sql
```

Check it:

```sql
USE donor_registry;
SHOW TABLES;
SELECT * FROM organ_types;
SELECT * FROM donations;
```

The container is named `donor-registry-mysql`, listens on port 3306, keeps its data in the `donor_mysql_data` volume, and has a `mysqladmin ping` health check.

## Seed data

`seed.sql` inserts three organ types (Kidney, Liver, Heart), two New York hospitals, two sample donors, two sample recipients and matching donations. All people in the seed file are fictional.

## Intended API

`README_DB.md` lists the REST resources this schema is designed to back: `/donors`, `/recipients`, `/donations` and `/matches`.

## Files

```
schema.sql           tables, keys and indexes
seed.sql             sample rows
docker-compose.yml   MySQL 8.0 service
README_DB.md         original sprint notes
```

## License

See [LICENSE](LICENSE).
