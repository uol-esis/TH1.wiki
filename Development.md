The project is built using **Java 21** and **Maven**, following a **Contract-First** API design.

## Build and Run

1. **Prerequisites:** Ensure **JDK 21**, **Maven** and **Docker** are installed.
2. **Generate Code:** If the OpenAPI specification has changed, regenerate the server code using the Maven OpenAPI
   Generator plugin:
   ```bash
   ./mvnw clean compile
   ```
3. **Build Artifact:** Compile the code and package it into the executable JAR file.
   ```bash
   ./mvnw clean install package
   ```

4. **Run Project:** Run the project.
   ```bash
   java -jar target/TH1-1.0-SNAPSHOT.jar
   ```

## Spring Profiles and Configuration

Configuration is managed using **Spring Profiles** (`SPRING_PROFILES_ACTIVE`), which allows for environment-specific settings. You must create a file named `application-<profile-name>.properties` for each environment.

| Profile      | Purpose                                                       |
|-------------|---------------------------------------------------------------|
| **dev**      | Loads specific database and S3 settings from `application-dev.properties`. |
| **noSecurity** | Overrides standard security settings, disabling OAuth2 validation.       |

### Example `application-dev.properties`

This configuration is typically used for local development, assuming a local PostgreSQL instance and a local S3/MinIO
service are running.

```properties
# application-dev.properties (Development Profile Configuration)
# Database Configuration
spring.datasource.username=example
spring.datasource.password=example
spring.datasource.url=jdbc:postgresql://localhost:5432/example
spring.datasource.driver-class-name=org.postgresql.Driver
# Local Storage (for S3/MinIO services)
snapshot.dir=./shared-snapshots
th1.s3.url=http://localhost:3900
th1.s3.bucket.name=test-bucket
th1.s3.access-key=GK4bb1c02bd03c4ab602322132
th1.s3.secret-key=8297fdf929872e72809d7faf0a8745d07de50d28e5b60c461ad5d82405b85e0d
th1.s3.region=test
```

### Activating Single and Multiple Profiles

You can activate one or more profiles by passing a comma-separated list of profile names to the `spring.profiles.active` argument. Run the application with the desired profile activated:

```bash
# Runs the app using the configuration in application-dev.properties
java -jar target/TH1-1.0-SNAPSHOT.jar --spring.profiles.active=dev,nosecurity
```

### "No Security" Mode

For demonstration purposes, security can be disabled using the `noSecurity` profile. **This must never be used in
production.**

```yaml
SPRING_PROFILES_ACTIVE: noSecurity
```