# Setup and database import

This guide describes:

1. installing the required system packages,
2. creating a PostgreSQL/PostGIS database,
3. converting the BEV address dataset, and
4. optionally importing the result into the database.

The commands below are intended for Debian or Ubuntu.

## 1. Install prerequisites

Install PostgreSQL, PostGIS, GDAL, and the Python database bindings:

```bash
sudo apt update
sudo apt install postgresql postgis postgresql-postgis python3-gdal python3-psycopg2 python3-requests
```

PostGIS provides spatial database support. GDAL is used to reproject the BEV coordinates.

Verify that Python can import both required modules:

```bash
python3 -c "from osgeo import gdal, ogr, osr; import psycopg2, requests"
```

## 2. Create PostgreSQL users and database

Open the PostgreSQL administration shell:

```bash
sudo -u postgres psql
```

Create separate accounts for data import and read-only access. Replace the example passwords before running these commands:

```sql
CREATE USER bev WITH ENCRYPTED PASSWORD 'replace-with-import-password';
CREATE USER bev_read WITH ENCRYPTED PASSWORD 'replace-with-read-password';
CREATE DATABASE bev OWNER bev;
\connect bev

CREATE EXTENSION postgis;
```

Grant the import account access to the public schema:

```sql
GRANT USAGE ON SCHEMA public TO bev;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO bev;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO bev;
```

Grant read-only access:

```sql
GRANT USAGE ON SCHEMA public TO bev_read;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO bev_read;
```

To apply table and sequence privileges to objects created later, run:

```sql
ALTER DEFAULT PRIVILEGES FOR ROLE bev IN SCHEMA public
    GRANT SELECT, INSERT, UPDATE, DELETE, TRUNCATE ON TABLES TO bev;

ALTER DEFAULT PRIVILEGES FOR ROLE bev IN SCHEMA public
    GRANT USAGE, SELECT ON SEQUENCES TO bev;

ALTER DEFAULT PRIVILEGES FOR ROLE bev IN SCHEMA public
    GRANT SELECT ON TABLES TO bev_read;
```

Exit PostgreSQL:

```sql
\q
```

> **Security:** do not use the example passwords or commit database credentials to this repository.

## 3. Download and convert the BEV address data

Change to the repository directory, then start the conversion:

```bash
cd /path/to/convert-bev-address-data-python
python3 convert-addresses.py -epsg 4326
```

If the BEV archive is not already present, the script downloads it to:

```text
Adresse-Relationale_Tabellen_Stichtagsdaten.zip
```

It extracts the required CSV files beside the script and writes the converted output to:

```text
results/bev_addressesEPSG4326.csv
```

Use another EPSG code to select a different output projection:

```bash
python3 convert-addresses.py -epsg 31287
python3 convert-addresses.py -epsg 3035
```

The default projection is EPSG:3035. EPSG:4326 is WGS84 latitude/longitude.

If a downloaded archive or extracted source file is stale, refresh it by replacing or removing the appropriate local file and running the script again. Keep `*.csv` and `*.zip` files in the repository root because that is where the script looks for them.

### Optional conversion modes

Sort the output by one or more fields:

```bash
python3 convert-addresses.py -epsg 4326 -sort plz,strasse
```

Available sort fields are `gemeinde`, `plz`, `strasse`, `nummer`, `hausname`, `x`, `y`, and `gkz`.

Create an OSM-compatible output:

```bash
python3 convert-addresses.py -output_format osm
```

For the reverse-geocoder compatibility format:

```bash
python3 convert-addresses.py -epsg 4326 -compatibility_mode
```

For all available options:

```bash
python3 convert-addresses.py --help
```

## 4. Import into a database

The following commands assume that `bev-reverse-geocoder` is checked out separately and that its import scripts are available.

On a new installation, first create the tables from the `bev-reverse-geocoder/scripts` directory:

```bash
sudo -u postgres psql -v ON_ERROR_STOP=1 -f create-tables.sql
```

Enter the import account's password when prompted. The script drops and recreates `bev_date` and `bev_addresses`, so do not rerun it on a populated database unless you intend to delete their data.

Then, from the same directory, import the converted address file:

```bash
python3 import-bev-data.py \
  -H localhost \
  -d bev \
  -t bev_addresses \
  -u bev \
  -p 'replace-with-import-password' \
  -f ../../convert-bev-address-data-python/results/bev_addressesEPSG4326.csv \
  -D '202X-XX-01'
```

Replace `202X-XX-01` with the actual reference date for the imported BEV data.

Import district and municipality data with the extracted `ORTSCHAFT.csv` file:

```bash
python3 import-bezirk-gemeinde-data.py \
  -H localhost \
  -d bev \
  -u bev \
  -p 'replace-with-import-password' \
  -o ../../convert-bev-address-data-python/ORTSCHAFT.csv
```

Both import scripts use the same database and password that were configured above.

## 5. Verify the setup

Test read access:

```bash
psql "dbname=bev user=bev_read host=localhost"
```

Once connected, list available tables:

```sql
\dt
\q
```
