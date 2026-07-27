# 01 - CI/CD para Proyectos Java

## Explicacion Teorica

**CI/CD** es un conjunto de practicas que automatizan la integracion, pruebas y despliegue de software:

- **CI (Continuous Integration)**: Los desarrolladores integran codigo frecuentemente en un repositorio compartido. Cada integracion se verifica con builds y tests automaticos para detectar errores temprano.
- **CD (Continuous Delivery)**: El codigo esta siempre en un estado desplegable a produccion. El deploy requiere aprobacion manual.
- **CD (Continuous Deployment)**: Cada cambio que pasa todos los tests se despliega automaticamente a produccion sin intervencion humana.

El objetivo es reducir el tiempo entre escribir codigo y tenerlo en produccion, manteniendo alta calidad y minimizando riesgos.

## Pipeline CI/CD

```mermaid
graph LR
    A[Push / PR] --> B[Build]
    B --> C[Unit Tests]
    C --> D[Integration Tests]
    D --> E[Code Quality]
    E --> F[Security Scan]
    F --> G[Build Docker]
    G --> H[Deploy Staging]
    H --> I[E2E Tests]
    I --> J[Deploy Produccion]

    style A fill:#2196F3,color:#fff
    style C fill:#4CAF50,color:#fff
    style E fill:#FF9800,color:#fff
    style J fill:#f44336,color:#fff
```

## Cuando Usar / Cuando NO Usar

### Cuando Usar CI/CD

- Equipos con multiples desarrolladores trabajando en paralelo
- Proyectos que requieren despliegues frecuentes
- Aplicaciones con requisitos de calidad altos
- Microservicios que se despliegan independientemente
- Cualquier proyecto profesional serio

### Cuando NO Usar CI/CD

- Prototipos de un solo uso que no iran a produccion
- Proyectos de aprendizaje personal (aunque es buena practica)
- No es un caso de "no usar", sino de adaptar la complejidad del pipeline

## Comparativa de Herramientas CI/CD

| Herramienta | Tipo | Costo | Curva de Aprendizaje | Ecosistema | Mejor Para |
|-------------|------|-------|---------------------|-----------|-----------|
| **GitHub Actions** | SaaS | Gratis (limites) | Baja | GitHub Marketplace | Proyectos en GitHub |
| **Jenkins** | Self-hosted | Gratis (OSS) | Alta | Miles de plugins | Empresas grandes, personalizable |
| **GitLab CI** | SaaS/Self-hosted | Gratis (limites) | Media | GitLab integrado | Equipos que usan GitLab |
| **CircleCI** | SaaS | Gratis (limites) | Baja | Orbs reutilizables | Startups, proyectos OSS |
| **Azure DevOps** | SaaS | Gratis (5 usuarios) | Media | Ecosistema Microsoft | Empresas Microsoft |

## GitHub Actions para Spring Boot

### Pipeline Completo

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

permissions:
  contents: read
  packages: write

env:
  JAVA_VERSION: '21'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # Job 1: Build y Tests
  build:
    name: Build & Test
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - name: Checkout codigo
        uses: actions/checkout@v4

      - name: Configurar JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'
          cache: 'maven'

      - name: Build con Maven
        run: mvn clean compile -B

      - name: Ejecutar Unit Tests
        run: mvn test -B

      - name: Ejecutar Integration Tests
        run: mvn verify -B -Pintegration-tests
        env:
          SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/testdb
          SPRING_DATASOURCE_USERNAME: test
          SPRING_DATASOURCE_PASSWORD: test

      - name: Generar reporte de coverage
        run: mvn jacoco:report -B

      - name: Subir reporte de coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: target/site/jacoco/

  # Job 2: Calidad de Codigo
  quality:
    name: Code Quality
    runs-on: ubuntu-latest
    needs: build

    steps:
      - name: Checkout codigo
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Configurar JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'
          cache: 'maven'

      - name: Analisis SonarQube
        run: |
          mvn sonar:sonar -B \
            -Dsonar.projectKey=${{ github.repository_owner }}_${{ github.event.repository.name }} \
            -Dsonar.host.url=${{ secrets.SONAR_HOST_URL }} \
            -Dsonar.token=${{ secrets.SONAR_TOKEN }}

  # Job 3: Build Docker & Push
  docker:
    name: Docker Build & Push
    runs-on: ubuntu-latest
    needs: [build, quality]
    if: github.ref == 'refs/heads/main'

    steps:
      - name: Checkout codigo
        uses: actions/checkout@v4

      - name: Configurar JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'
          cache: 'maven'

      - name: Build JAR
        run: mvn package -B -DskipTests

      - name: Login a GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build y Push imagen Docker
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

  # Job 4: Deploy
  deploy:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: docker
    environment: production

    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            docker pull ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
            docker compose up -d --no-deps app
```

## Jenkins Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        APP_NAME = 'mi-app'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean compile -B'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test -B'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                    jacoco execPattern: 'target/jacoco.exec'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar -B'
                }
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            when { branch 'main' }
            steps {
                sh "docker build -t ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER} ."
                sh "docker push ${DOCKER_REGISTRY}/${APP_NAME}:${BUILD_NUMBER}"
            }
        }

        stage('Deploy') {
            when { branch 'main' }
            steps {
                input message: 'Aprobar deploy a produccion?'
                sh "./deploy.sh ${BUILD_NUMBER}"
            }
        }
    }

    post {
        failure {
            slackSend channel: '#deploys', color: 'danger',
                message: "Pipeline FALLO: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
    }
}
```

## GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - quality
  - docker
  - deploy

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository"
  JAVA_VERSION: "21"

cache:
  paths:
    - .m2/repository

build:
  stage: build
  image: eclipse-temurin:21-jdk
  script:
    - mvn clean compile -B
  artifacts:
    paths:
      - target/

test:
  stage: test
  image: eclipse-temurin:21-jdk
  services:
    - postgres:16
  variables:
    POSTGRES_DB: testdb
    POSTGRES_USER: test
    POSTGRES_PASSWORD: test
    SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/testdb
  script:
    - mvn verify -B
  artifacts:
    reports:
      junit: target/surefire-reports/*.xml

sonarqube:
  stage: quality
  image: eclipse-temurin:21-jdk
  script:
    - mvn sonar:sonar -B
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.token=$SONAR_TOKEN

docker:
  stage: docker
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only:
    - main

deploy_production:
  stage: deploy
  script:
    - ./deploy.sh $CI_COMMIT_SHA
  environment:
    name: production
  when: manual
  only:
    - main
```

## Dockerfile Optimizado para Spring Boot

```dockerfile
# Multi-stage build
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B
COPY src ./src
RUN mvn package -DskipTests -B
RUN java -Djarmode=layertools -jar target/*.jar extract

# Runtime
FROM eclipse-temurin:21-jre-alpine
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
WORKDIR /app
COPY --from=builder /app/dependencies/ ./
COPY --from=builder /app/spring-boot-loader/ ./
COPY --from=builder /app/snapshot-dependencies/ ./
COPY --from=builder /app/application/ ./

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

ENV JAVA_OPTS="-XX:+UseG1GC -XX:MaxRAMPercentage=75.0"
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS org.springframework.boot.loader.launch.JarLauncher"]
```

## Ventajas y Desventajas

| Ventajas | Desventajas |
|----------|-------------|
| Deteccion temprana de errores | Configuracion inicial compleja |
| Despliegues rapidos y confiables | Costo de infraestructura (Jenkins, runners) |
| Feedback rapido para desarrolladores | Curva de aprendizaje del equipo |
| Reduccion de errores humanos en deploys | Tests lentos bloquean el pipeline |
| Historial auditable de despliegues | Dependencia de la herramienta CI/CD |
| Estandarizacion del proceso | Mantenimiento continuo del pipeline |

## Errores Comunes

1. **Tests que dependen del orden**: Cada test debe ser independiente
2. **No cachear dependencias**: Maven/Gradle cache en CI acelera builds significativamente
3. **Secrets en el codigo**: Usar GitHub Secrets, GitLab CI Variables o Vault
4. **Imagen Docker muy grande**: Usar multi-stage build y JRE en lugar de JDK
5. **No tener health checks**: Kubernetes necesita saber si el pod esta sano
6. **Pipeline sin notificaciones**: Nadie se entera cuando falla
7. **Skip tests en el pipeline**: Anula el proposito de CI

## Mejores Practicas

1. Ejecutar el pipeline completo en cada PR antes de merge
2. Cachear dependencias Maven/Gradle para acelerar builds
3. Usar multi-stage Docker builds para imagenes pequenas
4. Separar unit tests de integration tests en stages diferentes
5. Configurar quality gates con cobertura minima
6. Implementar rollback automatico si health check falla
7. Usar secretos encriptados, nunca en texto plano
8. Mantener el pipeline rapido (menos de 10 minutos idealmente)
9. Notificar al equipo en fallos via Slack/Teams/email
10. Versionar la configuracion del pipeline junto con el codigo

## Checklist de CI/CD

- [ ] Build automatico en cada push/PR
- [ ] Unit tests ejecutados en CI
- [ ] Integration tests con base de datos real
- [ ] Coverage minimo configurado (80%+)
- [ ] Analisis de calidad de codigo (SonarQube)
- [ ] Escaneo de seguridad de dependencias
- [ ] Build de imagen Docker optimizada
- [ ] Deploy automatizado a staging
- [ ] Aprobacion manual para produccion
- [ ] Notificaciones de fallos configuradas
- [ ] Rollback automatico si health check falla
- [ ] Secretos gestionados de forma segura

## Enlaces Oficiales

- [GitHub Actions for Java](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-java-with-maven)
- [Jenkins Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
- [Spring Boot Docker Guide](https://spring.io/guides/topicals/spring-boot-docker)
- [SonarQube](https://docs.sonarqube.org/latest/)

## Errores Comunes en Entrevistas

1. **Confundir Continuous Delivery con Continuous Deployment**: Delivery requiere aprobacion manual, Deployment es automatico
2. **No saber que es un Quality Gate**: Es un umbral minimo de calidad que debe pasar el codigo
3. **No conocer multi-stage Docker builds**: Esencial para imagenes de produccion pequenas
4. **Ignorar la seguridad en CI/CD**: Secrets, escaneo de dependencias, SAST/DAST
5. **No mencionar rollback**: Un pipeline completo incluye estrategia de rollback
6. **Decir que CI/CD es solo ejecutar tests**: Incluye build, tests, quality, security, deploy y monitoring
7. **No saber la diferencia entre GitHub Actions y Jenkins**: Actions es SaaS declarativo, Jenkins es self-hosted programable

---

[← Anterior: Performance](../23-performance/README.md) | [Siguiente: Cheatsheets →](../25-cheatsheets/README.md)
