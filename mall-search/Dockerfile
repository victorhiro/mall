# ── Stage 1: 编译 ──────────────────────────────────────────
FROM maven:3.9-eclipse-temurin-17 AS builder
WORKDIR /build

COPY pom.xml .
COPY mall-common/pom.xml    mall-common/pom.xml
COPY mall-mbg/pom.xml       mall-mbg/pom.xml
COPY mall-security/pom.xml  mall-security/pom.xml
COPY mall-admin/pom.xml     mall-admin/pom.xml
COPY mall-portal/pom.xml    mall-portal/pom.xml
COPY mall-search/pom.xml    mall-search/pom.xml
COPY mall-demo/pom.xml      mall-demo/pom.xml
RUN mvn dependency:go-offline -pl mall-search -am -q

COPY mall-common/   mall-common/
COPY mall-mbg/      mall-mbg/
COPY mall-search/   mall-search/
RUN mvn clean package -DskipTests -Ddocker.skip=true -pl mall-search -am

# ── Stage 2: 运行 ──────────────────────────────────────────
FROM eclipse-temurin:17-jdk-jammy
COPY --from=builder /build/mall-search/target/mall-search-1.0-SNAPSHOT.jar /app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "-Dspring.profiles.active=prod", "/app.jar"]
