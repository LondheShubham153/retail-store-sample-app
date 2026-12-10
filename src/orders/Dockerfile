# syntax=docker/dockerfile:1

FROM maven:3.9.9-eclipse-temurin-21-alpine AS build

WORKDIR /workspace

COPY pom.xml ./
COPY src/ src/
RUN --mount=type=cache,target=/root/.m2 \
    mvn --batch-mode --no-transfer-progress -T 1C -Daether.syncContext.named.factory=file-lock -Daether.syncContext.named.nameMapper=file-gav -DskipTests package

FROM eclipse-temurin:21-jre-alpine

ARG APK_CACHE_BUST=1
# Patch all Alpine OS packages and create a dedicated non-root user
RUN apk upgrade --no-cache && \
    addgroup -S -g 10001 appgroup && \
    adduser -S -u 10001 -G appgroup -H -s /sbin/nologin appuser

WORKDIR /app

COPY --from=build --chown=10001:10001 /workspace/target/orders-0.0.1-SNAPSHOT.jar /app/app.jar

ENV JAVA_TOOL_OPTIONS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0" \
    SPRING_PROFILES_ACTIVE=prod

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://127.0.0.1:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
