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
```

### "No Security" Mode

For demonstration purposes, security can be disabled using the `noSecurity` profile. **This must never be used in
production.**

```yaml
SPRING_PROFILES_ACTIVE: noSecurity
```

### Activating Single and Multiple Profiles

You can activate one or more profiles by passing a comma-separated list of profile names to the `spring.profiles.active` argument. Run the application with the desired profile activated:

```bash
# Runs the app using the configuration in application-dev.properties
java -jar target/TH1-1.0-SNAPSHOT.jar --spring.profiles.active=dev,nosecurity
```
