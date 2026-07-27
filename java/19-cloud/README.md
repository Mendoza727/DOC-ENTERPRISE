# 19 - Cloud Computing con Java

## Contenido del Modulo

Este modulo cubre los conceptos fundamentales y herramientas para desarrollar, desplegar y operar aplicaciones Java en la nube.

| # | Tema | Descripcion |
|---|------|-------------|
| 01 | [Cloud Native y 12 Factor App](./01-cloud-native.md) | Principios cloud-native, 12 factores, contenedores |
| 02 | [Spring Cloud](./02-spring-cloud.md) | Config Server, Gateway, Eureka, Resilience4j |
| 03 | [Mensajeria](./03-mensajeria.md) | RabbitMQ, Apache Kafka con Spring Boot |
| 04 | [AWS, Azure y GCP](./04-aws-azure-gcp.md) | Despliegue en los principales proveedores cloud |

## Mapa Conceptual

```mermaid
graph TD
    A[Aplicacion Java] --> B[Cloud Native]
    B --> C[12 Factor App]
    B --> D[Contenedores]
    D --> E[Docker]
    D --> F[Kubernetes]

    A --> G[Spring Cloud]
    G --> H[Config Server]
    G --> I[API Gateway]
    G --> J[Service Discovery]
    G --> K[Circuit Breaker]

    A --> L[Mensajeria]
    L --> M[RabbitMQ]
    L --> N[Apache Kafka]

    A --> O[Proveedores Cloud]
    O --> P[AWS]
    O --> Q[Azure]
    O --> R[GCP]
```

## Prerequisitos

- Java 21 y Spring Boot 3.x
- Docker y Docker Compose
- Conocimientos basicos de redes y HTTP
- Maven o Gradle

## Recursos Externos

- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [12factor.net](https://12factor.net/es/)
- [CNCF - Cloud Native Computing Foundation](https://www.cncf.io/)
- [AWS SDK for Java](https://aws.amazon.com/sdk-for-java/)
