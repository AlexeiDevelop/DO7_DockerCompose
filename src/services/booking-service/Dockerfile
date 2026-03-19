# services/booking-service/Dockerfile
FROM maven:3.8.6-openjdk-8 AS build
WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src

RUN mvn clean package -DskipTests -B --no-transfer-progress

FROM amd64/eclipse-temurin:21-jre-jammy
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
COPY wait-for-it.sh /app/wait-for-it.sh

RUN chmod +x /app/wait-for-it.sh

EXPOSE 8083
ENTRYPOINT ["/bin/sh", "-c", "/app/wait-for-it.sh postgres:5432 -- /app/wait-for-it.sh rabbitmq:5672 -- java -jar app.jar"]