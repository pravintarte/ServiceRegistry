# Service Registry

Spring Cloud Netflix Eureka server for service discovery.

The service starts on port `8761` by default and exposes the Eureka dashboard at:

```text
http://localhost:8761
```

## Prerequisites

- Java 17, when running locally without Docker
- Maven 3.9+, when running locally without Docker
- Docker, when building or running the container image
- Docker Compose, when using `docker-compose.yml`

## Configuration

The application supports these environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERVER_PORT` | `8761` | HTTP port used by the Eureka server. |
| `EUREKA_INSTANCE_HOSTNAME` | `localhost` | Hostname advertised by this Eureka instance. |
| `EUREKA_DEFAULT_ZONE` | `http://${eureka.instance.hostname}:${server.port}/eureka/` | Eureka server URL used by the registry itself. |

## Run Locally

```powershell
mvn spring-boot:run
```

Open:

```text
http://localhost:8761
```

## Build The Jar

```powershell
mvn clean package
```

Run the packaged application:

```powershell
java -jar target/service-registry-0.0.1-SNAPSHOT.jar
```

## Build The Docker Image

```powershell
docker build -t service-registry:latest .
```

## Run With Docker

```powershell
docker run --rm --name service-registry -p 8761:8761 service-registry:latest
```

Open:

```text
http://localhost:8761
```

To override the advertised Eureka hostname:

```powershell
docker run --rm --name service-registry -p 8761:8761 -e EUREKA_INSTANCE_HOSTNAME=service-registry service-registry:latest
```

If port `8761` is already in use on the host, map a different host port:

```powershell
docker run --rm --name service-registry -p 8762:8761 service-registry:latest
```

Then open:

```text
http://localhost:8762
```

## Run With Docker Compose

```powershell
docker compose up --build
```

Stop the service:

```powershell
docker compose down
```

Services running in the same Compose network should register with:

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://service-registry:8761/eureka/
```

Services running directly on the host should register with:

```yaml
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```

## Register A Spring Boot Service

Add the Eureka client dependency to another Spring Boot service:

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

Configure that service with a unique application name:

```yaml
spring:
  application:
    name: your-service-name

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
```
