# Local OSM Seed Vietnam

This local deployment runs the OSM Rails web/API service, its PostgreSQL API database, memcached, and a one-shot import job for:

`osm-seed/data/vietnam-latest.osm.pbf`

## Services

- OSM web/API: http://localhost:8080
- PostgreSQL API DB: `localhost:54320`
- Database name: `openstreetmap`
- Database user: `postgres`
- Database password: `osmseed-local-postgres`
- Default admin user: `admin`
- Default admin email: `admin@example.com`
- Default admin password: `osmseed-local-admin`

## Start Core Services

From the repository root:

```bash
docker compose -f local/osm-vietnam.compose.yml up -d --build db web memcache
```

Wait until migrations finish and the web container is serving:

```bash
docker compose -f local/osm-vietnam.compose.yml logs -f web
```

Then open http://localhost:8080.

## Import Vietnam Data

Run the importer once after the web service has completed database migrations:

```bash
docker compose -f local/osm-vietnam.compose.yml up --build populate-apidb
```

The import reads `osm-seed/data/vietnam-latest.osm.pbf` through the container path `/mnt/data/vietnam-latest.osm.pbf`. This can take a while.

## Check Database

```bash
docker compose -f local/osm-vietnam.compose.yml exec db psql -U postgres -d openstreetmap -c "select count(*) from current_nodes;"
docker compose -f local/osm-vietnam.compose.yml exec db psql -U postgres -d openstreetmap -c "select count(*) from current_ways;"
docker compose -f local/osm-vietnam.compose.yml exec db psql -U postgres -d openstreetmap -c "select count(*) from current_relations;"
```

Connect from a local SQL client with:

```text
host=localhost
port=54320
database=openstreetmap
user=postgres
password=osmseed-local-postgres
```

## Stop

```bash
docker compose -f local/osm-vietnam.compose.yml down
```

## Reset And Re-import

The importer is intended to run once per fresh database. To start over:

```bash
docker compose -f local/osm-vietnam.compose.yml down
sudo rm -rf osm-seed/data/db-data-pg17-vietnam
docker compose -f local/osm-vietnam.compose.yml up -d --build db web memcache
docker compose -f local/osm-vietnam.compose.yml up --build populate-apidb
```

## Optional Port Overrides

```bash
OSM_WEB_PORT=80 OSM_DB_PORT=5432 docker compose -f local/osm-vietnam.compose.yml up -d --build db web memcache
```
