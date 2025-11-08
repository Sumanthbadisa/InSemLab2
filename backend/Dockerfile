FROM openjdk:17-jdk-slim
WORKDIR /app
COPY target/event-backend.jar /app/event-backend.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "event-backend.jar"]
