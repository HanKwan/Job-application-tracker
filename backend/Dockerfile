# Stage 1: Build the application
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Stage 2: Run the application
FROM eclipse-temurin:21-jre

WORKDIR /app

# Create a dedicated non-root user
RUN useradd --system --create-home appuser

COPY --from=build /app/target/*.jar app.jar

# Give appuser ownership of the application directory
RUN chown -R appuser:appuser /app

# Run the application as appuser
USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]