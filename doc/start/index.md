# Start: how to build this project yourself

## Confirm dependencies

Verify you have Cargo for Rust:

```sh
cargo --version
```

```out
1.90.0
```

Verify you have Node for JavaScript:

```sh
node --version
```

```out
v24.7.0
```

Verify you have Postgres for a databse:

```sh
psql --version
```

```out
psql (PostgreSQL) 18.0
```

## Install Loco

Install dependencies:

```sh
cargo install loco
cargo install sea-orm-cli
```

Or if you prefer to install from git:

```sh
cargo install loco --force --git https://github.com/loco-rs/loco
cargo install sea-orm-cli --force --git https://github.com/SeaQL/sea-orm
```

## Create app

Create app:

```sh
loco new --name contact --db postgres --bg async --assets serverside
```

```out
🚂 Loco app generated successfully …
```

## Run Postgres

You can run Postgres in various ways.

We prefer a username that is project-specific and role-specific:

- POSTGRES_USER=contactopensource_with_loco_owner

We prefer a password that is a secure random lowercase hexadecimal 32-character:

- POSTGRES_PASSWORD=67ae4e50b1778446468fd248c73bf73f

We prefer host authentication using the password, not using trust:

- POSTGRES_HOST_AUTH_METHOD=password

We prefer a random port number:

- POSTGRES_PORT=45851

### Run Postgres with podman

Init:

```sh
podman machine init
podman machine start
podman system connection list
podman pull docker.io/library/postgres:18
```

Run:

```sh
podman run --name contactopensource-with-loco-postgres \
-e POSTGRES_USER=contactopensource_with_loco_owner \
-e POSTGRES_PASSWORD=67ae4e50b1778446468fd248c73bf73f \
-e POSTGRES_HOST_AUTH_METHOD=password \
-p 45851:5432 \
postgres:18
```

Verify:

```sh
podman exec -it contactopensource-with-loco-postgres psql --version
```

Create:

```sh
podman exec -it contactopensource-with-loco-postgres psql -U contactopensource_with_loco_owner -d postgres -c "CREATE DATABASE contactopensource_with_loco_development;"
```

### Run Postgres with mise

Start:

```sh
"$(mise where postgres)/bin/pg_ctl" -D "$(mise where postgres)/data" -l "$(mise where postgres)/log" start
```

Connect:

```sh
"$(mise where postgres)/bin/psql" postgres postgres
```

Create:

```psql
CREATE ROLE contactopensource_with_loco_owner WITH CREATEDB LOGIN ENCRYPTED PASSWORD '67ae4e50b1778446468fd248c73bf73f';"
CREATE DATABASE contactopensource_with_loco_development with owner = contactopensource_with_loco_owner;
```

## Configure database

### Option 1: configure database via env

export DATABASE_URL="postgres://contactopensource_with_loco_owner:67ae4e50b1778446468fd248c73bf73f@localhost:45851/contactopensource_with_loco_development"

### Option 2: configure database via code

Edit file `config/development.yaml`.

Find the database section and the URI then adjust it.

From:

```rust
# Database connection URI
uri: {{ get_env(name="DATABASE_URL", default="postgres://loco:loco@localhost:5432/contact_development") }}
```

Into:

```rust
# Database Configuration
uri: {{ get_env(
    name="DATABASE_URL", default="postgres://contactopensource_with_loco_owner:67ae4e50b1778446468fd248c73bf73f@localhost:45851/contactopensource_with_loco_development") }}
```
