# ---------- Этап 1: сборка ----------
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app

# Сначала только файлы Gradle: слой с зависимостями кэшируется
COPY gradlew settings.gradle.kts build.gradle.kts gradle.properties ./
COPY gradle ./gradle
RUN ./gradlew --no-daemon dependencies > /dev/null

# Потом исходники и сборка fat JAR
COPY src ./src
RUN ./gradlew --no-daemon buildFatJar

# ---------- Этап 2: запуск ----------
FROM eclipse-temurin:21-jre
WORKDIR /app

RUN groupadd --system app && useradd --system --gid app app
COPY --from=build /app/build/libs/*-all.jar app.jar
USER app

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]