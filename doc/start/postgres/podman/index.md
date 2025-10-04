# Start Postgres via Podman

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
