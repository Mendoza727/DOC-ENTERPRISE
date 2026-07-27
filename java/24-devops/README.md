# 24 - DevOps para Desarrolladores Java

## Contenido del Modulo

| # | Tema | Descripcion |
|---|------|-------------|
| 01 | [CI/CD](./01-ci-cd.md) | Integracion y despliegue continuo con GitHub Actions, Jenkins, GitLab CI |
| 02 | [Git](./02-git.md) | Workflows de Git, estrategias de branching, conventional commits, versionado semantico |
| 03 | [Monitoring](./03-monitoring.md) | Monitoreo con Prometheus, Grafana, Micrometer, health checks y alerting |
| 04 | [Logging y ELK](./04-logging-elk.md) | Stack ELK, logging estructurado, agregacion de logs, configuracion Logback |

## Mapa Conceptual

```mermaid
graph TD
    DEVOPS[DevOps Java] --> CICD[CI/CD]
    DEVOPS --> GIT[Git Workflows]
    DEVOPS --> MON[Monitoring]
    DEVOPS --> LOG[Logging]

    CICD --> GHA[GitHub Actions]
    CICD --> JENKINS[Jenkins]
    CICD --> GITLAB[GitLab CI]

    GIT --> FLOW[GitFlow]
    GIT --> TRUNK[Trunk-Based]
    GIT --> CONV[Conventional Commits]
    GIT --> SEMVER[Semantic Versioning]

    MON --> PROM[Prometheus]
    MON --> GRAF[Grafana]
    MON --> MICRO[Micrometer]
    MON --> ALERT[Alerting]

    LOG --> ELK[ELK Stack]
    LOG --> LOGBACK[Logback]
    LOG --> STRUCT[Structured Logging]
    LOG --> AGG[Log Aggregation]
```

## DevOps en el Ciclo de Desarrollo

```mermaid
graph TD
    subgraph "Plan"
        P1[Tickets / Issues]
    end

    subgraph "Code"
        P2[Desarrollar]
        P3[Code Review]
    end

    subgraph "Build"
        P4[Compilar]
        P5[Tests]
        P6[Quality Gate]
    end

    subgraph "Deploy"
        P7[Staging]
        P8[Produccion]
    end

    subgraph "Operate"
        P9[Monitoring]
        P10[Alertas]
    end

    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8 --> P9 --> P10
    P10 -->|Feedback| P1

    style P5 fill:#4CAF50,color:#fff
    style P8 fill:#f44336,color:#fff
    style P9 fill:#FF9800,color:#fff
```

## Herramientas del Ecosistema

| Categoria | Herramientas |
|-----------|-------------|
| **Version Control** | Git, GitHub, GitLab, Bitbucket |
| **CI/CD** | GitHub Actions, Jenkins, GitLab CI |
| **Build** | Maven, Gradle |
| **Containers** | Docker, Podman |
| **Orchestration** | Kubernetes, Docker Compose |
| **Monitoring** | Prometheus, Grafana, Datadog |
| **Logging** | ELK Stack, Loki, Fluentd |
| **Tracing** | Zipkin, Jaeger, Tempo |
| **Quality** | SonarQube, Checkstyle, SpotBugs |

## Prerequisitos

- Java 21 y Spring Boot 3.x
- Docker y Docker Compose
- Git basico
- Conocimientos de Linux/terminal

---

[← Anterior: Performance](../23-performance/README.md) | [Siguiente: Cheatsheets →](../25-cheatsheets/README.md)
