# Start Postgres

You can run Postgres in various ways.

We prefer a username that is project-specific and role-specific:

- POSTGRES_USER=contactopensource_with_loco_owner

We prefer a password that is a secure random lowercase hexadecimal 32-character:

- POSTGRES_PASSWORD=67ae4e50b1778446468fd248c73bf73f

We prefer host authentication using the password, not using trust:

- POSTGRES_HOST_AUTH_METHOD=password

We prefer a random port number:

- POSTGRES_PORT=45851

Start Postgres any way you like such as via podman, via mise, etc.:

- [Start Postgres via podman](podman/)

- [Start Postgres via mise](mise/)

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
