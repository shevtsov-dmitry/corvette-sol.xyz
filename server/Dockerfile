FROM maven:3.9-eclipse-temurin-21-alpine AS build
WORKDIR /workspace

COPY pom.xml ./
COPY .mvn/ .mvn/
COPY mvnw ./mvnw
RUN chmod +x mvnw

COPY src/ ./src/
RUN ./mvnw -B -DskipTests package

FROM eclipse-temurin:21-jre-alpine AS runtime
WORKDIR /app

RUN apk add --no-cache curl && addgroup -S spring && adduser -S -G spring spring && mkdir -p /data/carmodels && chown -R spring:spring /data
COPY --from=build /workspace/target/*.jar /app/app.jar
RUN chown spring:spring /app/app.jar

USER spring
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 CMD code=$(curl -s -o /dev/null -w '%{http_code}' 'http://127.0.0.1:8080/cars/get/assets?show=model&model=0&color=0&rims=0'); echo "$code" | grep -Eq '^(200|404)$'
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
