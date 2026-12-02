# syntax=docker/dockerfile:1.7
FROM eclipse-temurin:21-jdk-alpine AS build
WORKDIR /workspace
COPY gradle gradle
COPY gradlew settings.gradle.kts build.gradle.kts ./
RUN ./gradlew --no-daemon dependencies 2>/dev/null || true
COPY src src
RUN ./gradlew --no-daemon clean bootJar -x test

FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S whenly && adduser -S whenly -G whenly
WORKDIR /app
COPY --from=build /workspace/build/libs/*.jar app.jar
RUN chown -R whenly:whenly /app
USER whenly
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health | grep -q '"status":"UP"' || exit 1
# Heap = 50 % des Container-Limits (Prod: mem_limit 512m -> 256 MB Heap, Rest für Metaspace und Threads)
ENV JAVA_OPTS="-XX:+UseG1GC -XX:MaxRAMPercentage=50.0 -XX:-UseBASE64Intrinsics"
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar app.jar"]
