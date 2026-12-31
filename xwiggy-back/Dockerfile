FROM maven:3.8-eclipse-temurin-8 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -q -Dmaven.test.skip=true package

FROM eclipse-temurin:8-jre
WORKDIR /app
COPY --from=build /app/target/xwiggy-0.0.1-SNAPSHOT.jar app.jar
RUN mkdir -p /srv/assets && chown -R 1001 /srv/assets
USER 1001
ENV FILESTORAGE=/srv/assets SPRING_RESOURCES_STATIC_LOCATIONS=file:/srv/
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
