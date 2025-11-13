# ps-spring-tx

## Spring Boot Advanced Features 

This project has been configured to support the demonstrations of the Spring Certified Professional: Advanced Spring Boot Features course.

### Build System

The project supports **dual build systems**:

#### Maven
```bash
./mvnw clean package
./mvnw spring-boot:run
```

#### Gradle
```bash
./gradlew build
./gradlew bootRun
```

### Configuration Files

The project supports both configuration formats:

- **Properties Format**: `src/main/resources/application.properties`
- **YAML Format**: `src/main/resources/application.yml`

Both formats are equivalent. Spring Boot will read both, with properties files taking precedence.

### Dependencies (Module 1 Demos)

The following Spring Boot starters have been added to support Module 1 demonstrations:

1. **spring-boot-starter-web** - Demonstrates embedded Tomcat server and Spring MVC auto-configuration
2. **spring-boot-starter-actuator** - Enables inspection of auto-configured beans via `/actuator/beans` endpoint
3. **spring-boot-starter-data-jpa** - Database access layer with Hibernate
4. **spring-boot-starter-data-rest** - REST API support for repositories

