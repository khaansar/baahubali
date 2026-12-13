# Testing Platform backend

A Java 21, Spring Boot backend built as a Maven multi-module project.

## Prerequisites

- Docker with the Compose plugin, for running the services.
- A MySQL-compatible database reachable from the containers. The Compose file starts Redis and Kafka, but **does not start MySQL**. The configured JDBC URLs require TLS and hostname verification.
- OpenSSL to generate local JWT keys.
- Java 21 for running Maven commands outside Docker. Maven itself is supplied by the wrapper.

## Local setup

Run the following from the repository root:

1. Create a root `.env` file using [.env.production.example](.env.production.example) as a starting reference. The example is wrapped in Markdown code fences: remove the opening ` ```dotenv ` and closing ` ``` ` lines when copying it. Replace the placeholder values and review each setting before starting.

2. Configure `.env` for the Compose network:
   - Set `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_USER`, and `MYSQL_PASSWORD` for your reachable TLS-enabled database. Create the seven databases named by the `*_SERVICE_DATABASE` settings and grant the configured user access. Flyway is enabled in the example.
   - Set `REDIS_HOST=baahubali-redis`, `REDIS_PORT=6379`, and a nonempty `REDIS_PASSWORD`. Set `KAFKA_BOOTSTRAP_SERVERS=baahubali-kafka:29092`; Compose sets `SPRING_KAFKA_BOOTSTRAP_SERVERS` for the services.
   - Set the service URLs to the Compose service names and ports. Check each service's `application.yml` for its expected URL and context path.
   - Replace the gateway and service authentication secrets, and add `CACHE_REFRESH_SECRET`. Set `FRONTEND_BASE_URL`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`, which are required by service configuration but absent from the example. Configure Google OAuth, SMTP, Cloudinary and Razorpay credentials for the features you intend to use.
   - Set `JWT_PRIVATE_KEY_PATH=/run/secrets/jwt-private.pem` and `JWT_PUBLIC_KEY_PATH=/run/secrets/jwt-public.pem` to match the Compose mounts. Set the JWT issuer and audience consistently using the shared `.env` values.

3. Create an RSA key pair in `secrets/` (PKCS#8 private key and public key):

   ```bash
   mkdir -p secrets
   openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out secrets/jwt-private.pem
   openssl pkey -in secrets/jwt-private.pem -pubout -out secrets/jwt-public.pem
   ```

   Keep `.env` and private keys out of version control. Use separate secrets for each environment.

4. Build and start the containers:

   ```bash
   docker compose up -d --build
   docker compose ps
   docker compose logs -f
   ```

   The gateway is available at `http://localhost:8080`. Inspect individual services with `docker compose logs -f <service-name>`. The first build downloads Maven dependencies and may take a while.

5. To stop the stack, run `docker compose down`. Redis data is retained in a Docker volume.

## API documentation

Set `SPRINGDOC_ENABLED=true` in `.env` for local use and restart the services. The gateway's Swagger UI is at [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html).

## Build and test

With Java 21 installed, run the same Maven verification used in CI:

```bash
./mvnw -B -ntp clean verify
```

On Windows PowerShell, use `./mvnw.cmd -B -ntp clean verify`. Some integration tests require Docker.

## Further documentation

- [High-level flow diagrams](docs/hld/)
- [Architecture](docs/ARCHITECTURE.md)
- [Production security](docs/PRODUCTION_SECURITY.md)
