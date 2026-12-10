FROM amazoncorretto:8 AS build

WORKDIR /app
COPY . .
RUN chmod +x mvnw
RUN ./mvnw package

FROM amazoncorretto:8

WORKDIR /app
COPY --from=build /app/target/docker-example-1.1.3.jar app.jar

EXPOSE 8080
CMD ["java", "-jar", "app.jar"]