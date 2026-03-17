# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview
This is a Spring Cloud (Netflix stack) microservices demo project (`microservicecloud2020`) — a Java 8 / Maven multi-module monorepo. There is no frontend; all services expose REST APIs only.

### System Dependencies (pre-installed in VM snapshot)
- **JDK 8** (`/usr/lib/jvm/java-8-openjdk-amd64`) — project targets Java 1.8; JDK 21 is NOT compatible
- **Maven 3.8+** — build tool
- **MySQL 8.x** — required for provider services (databases: `shine`, `boke`; user `root`/`root`)

### Key Gotchas
- **JAVA_HOME must be set to JDK 8**: `export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64`. JDK 8 is set as the default `java`/`javac` via `update-alternatives`.
- **No spring-boot-maven-plugin**: The project was designed for IDE use. To run services from CLI, use `mvn dependency:build-classpath` then `java -cp` with the main class. See the "Running Services" section.
- **Port conflict**: Both `provider-dept-8081` (port 8083) and `provider-order-8082` (port 8083) are configured on the same port — they cannot run simultaneously.
- **provider-order-8082 has a pre-existing compile error**: `TtlProducer.java` has JUnit imports (`org.junit.Test`) in `src/main/java`. Build this module with `-pl` to skip it, or build all other modules individually.
- **MySQL must be started manually** in the container: `sudo mysqld --user=mysql --datadir=/var/lib/mysql &`. Use TCP connections (`--host=127.0.0.1`) rather than socket.
- **RabbitMQ** is optional — only needed for `provider-order-8082` and `boke` modules.

### Building
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
# Build core modules (skipping provider-order-8082 which has a pre-existing compile issue):
mvn clean install -DskipTests -pl !microservicecloud2020-provider-order-8082
```

### Running Services
Each service must be started via classpath since there's no fat-jar packaging:
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

# 1. Start MySQL
sudo mysqld --user=mysql --datadir=/var/lib/mysql &

# 2. Start Eureka (port 7001)
cd /workspace/microservicecloud2020-eureka-7001
mvn dependency:build-classpath -Dmdep.outputFile=/tmp/eureka-cp.txt -q
java -cp "target/classes:$(cat /tmp/eureka-cp.txt)" www.wxxje.EurekaServer7001 &

# 3. Start Provider-dept (port 8083) — wait ~20s for Eureka first
cd /workspace/microservicecloud2020-provider-dept-8081
mvn dependency:build-classpath -Dmdep.outputFile=/tmp/provider-dept-cp.txt -q
java -cp "target/classes:$(cat /tmp/provider-dept-cp.txt)" com.wxxje.ProviderDept8081 &

# 4. Start Consumer-dept (port 8011)
cd /workspace/microservicecloud-consumer-dept-80
mvn dependency:build-classpath -Dmdep.outputFile=/tmp/consumer-dept-cp.txt -q
java -cp "target/classes:$(cat /tmp/consumer-dept-cp.txt)" com.wxxje.ConSumerDetpApp80 &
```

### Testing the API
```bash
# Direct provider call
curl -X POST http://localhost:8083/inserDept -H "Content-Type: application/json" -d '{"title":"Test","icon":"test.png"}'

# Consumer → Eureka → Provider flow
curl "http://localhost:8011/consumer/dept/add?title=Test2&icon=test2.png"

# Verify in MySQL
mysql -u root -proot --host=127.0.0.1 -e "SELECT * FROM shine.dept;"
```

### Service Ports
| Service | Port | Main Class |
|---------|------|------------|
| Eureka | 7001 | `www.wxxje.EurekaServer7001` |
| Provider-dept | 8083 | `com.wxxje.ProviderDept8081` |
| Consumer-dept | 8011 | `com.wxxje.ConSumerDetpApp80` |
| Provider-order | 8083 | (conflicts with dept provider) |
| Consumer-order | 8012 | `com.wxxje.ConsumerOrderApp8012` |
| Zuul gateway | 8050 | `com.wxxje.ZuulApp` |
| Boke | 8004 | (blog module) |
| Sidecar | 8070 | (Netflix Sidecar proxy) |
