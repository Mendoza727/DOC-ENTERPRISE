# 04 - Configuración y Secretos en Kubernetes

## Tabla de Contenidos

- [Introducción](#introducción)
- [ConfigMap](#configmap)
- [Inyectar ConfigMap en Pods](#inyectar-configmap-en-pods)
- [Secrets](#secrets)
- [Tipos de Secrets](#tipos-de-secrets)
- [Inyectar Secrets en Pods](#inyectar-secrets-en-pods)
- [Integración con Spring Boot](#integración-con-spring-boot)
- [Buenas Prácticas de Gestión de Configuración](#buenas-prácticas-de-gestión-de-configuración)
- [Sealed Secrets y Gestores Externos](#sealed-secrets-y-gestores-externos)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Kubernetes separa la configuración del código usando dos objetos: **ConfigMap** para datos no sensibles y **Secret** para datos sensibles. Esto permite que la misma imagen Docker funcione en diferentes entornos (dev, staging, prod) simplemente cambiando la configuración.

```mermaid
graph TB
    subgraph "Principio de 12 Factores"
        CODE["Código<br/>(Docker Image)<br/>Inmutable"]
        CONFIG["Configuración<br/>(ConfigMap + Secret)<br/>Variable por entorno"]
    end

    subgraph "Entornos"
        DEV["Dev<br/>ConfigMap: dev<br/>Secret: dev"]
        STG["Staging<br/>ConfigMap: staging<br/>Secret: staging"]
        PROD["Producción<br/>ConfigMap: prod<br/>Secret: prod"]
    end

    CODE --> DEV
    CODE --> STG
    CODE --> PROD

    style CODE fill:#3498db,color:#fff
    style CONFIG fill:#f39c12,color:#fff
```

---

## ConfigMap

Un ConfigMap almacena datos de configuración no sensibles en pares key-value. Se puede inyectar como variables de entorno o montar como archivos.

### Crear ConfigMap

```yaml
# configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: default
  labels:
    app: mi-app
data:
  # Pares key-value simples
  SPRING_PROFILES_ACTIVE: "kubernetes"
  SERVER_PORT: "8080"
  LOGGING_LEVEL_ROOT: "INFO"
  LOGGING_LEVEL_COM_EJEMPLO: "DEBUG"

  # Archivo completo como valor
  application.yml: |
    spring:
      jpa:
        hibernate:
          ddl-auto: update
        show-sql: false
        properties:
          hibernate:
            format_sql: true
    server:
      port: 8080
    management:
      endpoints:
        web:
          exposure:
            include: health,info,metrics,prometheus
      endpoint:
        health:
          show-details: always

  # Otro archivo como valor
  logback-spring.xml: |
    <?xml version="1.0" encoding="UTF-8"?>
    <configuration>
      <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
          <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
      </appender>
      <root level="INFO">
        <appender-ref ref="STDOUT" />
      </root>
    </configuration>
```

### Crear ConfigMap con kubectl

```bash
# Desde literales
kubectl create configmap app-config \
  --from-literal=SPRING_PROFILES_ACTIVE=kubernetes \
  --from-literal=SERVER_PORT=8080

# Desde un archivo
kubectl create configmap app-config \
  --from-file=application.yml=./src/main/resources/application-kubernetes.yml

# Desde un directorio (cada archivo = una key)
kubectl create configmap app-config --from-file=./config/

# Desde un archivo .env
kubectl create configmap app-config --from-env-file=.env

# Ver ConfigMaps
kubectl get configmaps
kubectl get cm              # Forma corta
kubectl describe configmap app-config
kubectl get configmap app-config -o yaml
```

---

## Inyectar ConfigMap en Pods

### Como Variables de Entorno

```yaml
# deployment.yaml - Inyectar ConfigMap como variables de entorno
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mi-app
  template:
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
        - name: mi-app
          image: mi-registro/mi-app:1.0
          ports:
            - containerPort: 8080

          # Opción 1: Variables individuales desde ConfigMap
          env:
            - name: SPRING_PROFILES_ACTIVE
              valueFrom:
                configMapKeyRef:
                  name: app-config         # Nombre del ConfigMap
                  key: SPRING_PROFILES_ACTIVE  # Key dentro del ConfigMap

            - name: SERVER_PORT
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: SERVER_PORT

          # Opción 2: Todas las keys del ConfigMap como variables
          envFrom:
            - configMapRef:
                name: app-config           # Todas las keys se inyectan
              prefix: ""                   # Prefijo opcional para las variables
```

### Como Archivos Montados en Volumen

```yaml
# deployment.yaml - Montar ConfigMap como archivos
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mi-app
  template:
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
        - name: mi-app
          image: mi-registro/mi-app:1.0
          volumeMounts:
            # Montar application.yml en /app/config/
            - name: app-config-volume
              mountPath: /app/config/application.yml
              subPath: application.yml     # Solo montar este archivo
              readOnly: true

            # Montar logback en /app/config/
            - name: app-config-volume
              mountPath: /app/config/logback-spring.xml
              subPath: logback-spring.xml
              readOnly: true

      volumes:
        - name: app-config-volume
          configMap:
            name: app-config               # Referencia al ConfigMap
```

---

## Secrets

Un Secret es similar a un ConfigMap pero diseñado para datos sensibles. Los valores se almacenan codificados en base64 (no cifrados por defecto).

### Crear Secrets

```yaml
# secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
  labels:
    app: mi-app
type: Opaque                          # Tipo genérico
data:
  # Valores codificados en base64
  # echo -n "admin" | base64  ->  YWRtaW4=
  # echo -n "supersecret123" | base64  ->  c3VwZXJzZWNyZXQxMjM=
  DB_USERNAME: YWRtaW4=
  DB_PASSWORD: c3VwZXJzZWNyZXQxMjM=

---
# Alternativa: stringData (valores en texto plano, Kubernetes los codifica)
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_USERNAME: admin                  # Kubernetes lo codifica automáticamente
  DB_PASSWORD: supersecret123
```

### Crear Secrets con kubectl

```bash
# Desde literales (recomendado para producción)
kubectl create secret generic db-secret \
  --from-literal=DB_USERNAME=admin \
  --from-literal=DB_PASSWORD=supersecret123

# Desde archivo
kubectl create secret generic tls-cert \
  --from-file=tls.crt=./certs/cert.pem \
  --from-file=tls.key=./certs/key.pem

# Desde archivo .env
kubectl create secret generic app-secrets \
  --from-env-file=./secrets/.env.prod

# Ver secrets (los valores están ocultos)
kubectl get secrets
kubectl describe secret db-secret

# Ver valores decodificados
kubectl get secret db-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 --decode
```

---

## Tipos de Secrets

| Tipo | Uso | Ejemplo |
|------|-----|---------|
| `Opaque` | Datos genéricos (default) | Contraseñas, tokens API |
| `kubernetes.io/tls` | Certificados TLS | TLS cert + key |
| `kubernetes.io/dockerconfigjson` | Credenciales de Docker registry | Docker login |
| `kubernetes.io/basic-auth` | Autenticación básica | Username + password |
| `kubernetes.io/ssh-auth` | Claves SSH | SSH private key |

```yaml
# Secret para Docker Registry privado
apiVersion: v1
kind: Secret
metadata:
  name: registry-secret
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: <base64-encoded-docker-config>
```

```bash
# Crear secret de Docker Registry
kubectl create secret docker-registry registry-secret \
  --docker-server=registry.ejemplo.com \
  --docker-username=usuario \
  --docker-password=contraseña \
  --docker-email=dev@ejemplo.com
```

---

## Inyectar Secrets en Pods

```yaml
# deployment.yaml - Usar Secrets
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mi-app
  template:
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
        - name: mi-app
          image: mi-registro/mi-app:1.0
          ports:
            - containerPort: 8080

          env:
            # Variables individuales desde Secret
            - name: SPRING_DATASOURCE_USERNAME
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: DB_USERNAME

            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: DB_PASSWORD

            # Variables desde ConfigMap
            - name: SPRING_DATASOURCE_URL
              valueFrom:
                configMapKeyRef:
                  name: app-config
                  key: DB_URL

          # Todas las keys del Secret como variables
          envFrom:
            - secretRef:
                name: db-secret

      # Credenciales para pull de imagen desde registry privado
      imagePullSecrets:
        - name: registry-secret
```

---

## Integración con Spring Boot

### Deployment Completo con ConfigMap y Secret

```yaml
# 1. ConfigMap con configuración no sensible
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  SPRING_PROFILES_ACTIVE: "kubernetes"
  SPRING_DATASOURCE_URL: "jdbc:postgresql://postgres-svc:5432/miapp"
  SPRING_JPA_HIBERNATE_DDL_AUTO: "update"
  SPRING_DATA_REDIS_HOST: "redis-svc"
  SPRING_DATA_REDIS_PORT: "6379"
  MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE: "health,info,metrics"

---
# 2. Secret con datos sensibles
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  SPRING_DATASOURCE_USERNAME: "admin"
  SPRING_DATASOURCE_PASSWORD: "supersecret123"
  SPRING_DATA_REDIS_PASSWORD: "redis_secret"
  JWT_SECRET: "mi-jwt-secret-muy-largo-y-seguro"

---
# 3. Deployment que los usa
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mi-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mi-app
  template:
    metadata:
      labels:
        app: mi-app
    spec:
      containers:
        - name: mi-app
          image: mi-registro/mi-app:1.0
          ports:
            - containerPort: 8080

          # Inyectar todas las variables del ConfigMap
          envFrom:
            - configMapRef:
                name: app-config

          # Inyectar todas las variables del Secret
          envFrom:
            - secretRef:
                name: app-secrets

          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
```

### Spring Boot lee las variables automáticamente

```yaml
# application-kubernetes.yml (dentro de la imagen Docker)
spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    username: ${SPRING_DATASOURCE_USERNAME}
    password: ${SPRING_DATASOURCE_PASSWORD}
  data:
    redis:
      host: ${SPRING_DATA_REDIS_HOST}
      port: ${SPRING_DATA_REDIS_PORT}
      password: ${SPRING_DATA_REDIS_PASSWORD}

# Spring Boot convierte automáticamente:
# Variable de entorno: SPRING_DATASOURCE_URL
# A propiedad: spring.datasource.url
# Por eso funciona sin application-kubernetes.yml explícito
```

---

## Buenas Prácticas de Gestión de Configuración

```mermaid
graph TB
    subgraph "Buenas Prácticas"
        BP1["Separar ConfigMap y Secret"]
        BP2["No commitear Secrets a Git"]
        BP3["Usar stringData en desarrollo"]
        BP4["Usar Sealed Secrets o Vault en producción"]
        BP5["Un ConfigMap/Secret por entorno"]
        BP6["Versionado con labels"]
    end

    style BP1 fill:#27ae60,color:#fff
    style BP2 fill:#e74c3c,color:#fff
    style BP4 fill:#3498db,color:#fff
```

| Buena Práctica | Descripción |
|---------------|-------------|
| Separar configuración de secretos | ConfigMap para no-sensible, Secret para sensible |
| Nunca commitear Secrets a Git | Usar Sealed Secrets, SOPS, o Vault |
| Usar `stringData` en desarrollo | Más legible que codificar manualmente en base64 |
| Un ConfigMap por entorno | `app-config-dev`, `app-config-staging`, `app-config-prod` |
| Inmutabilidad | `immutable: true` para evitar cambios accidentales |
| RBAC | Limitar quién puede leer Secrets |
| Rotación de secretos | Renovar contraseñas y tokens periódicamente |
| Cifrado en reposo | Habilitar encryption at rest en etcd |

---

## Sealed Secrets y Gestores Externos

### Sealed Secrets (Bitnami)

```bash
# Sealed Secrets cifra los Secrets para que puedan comitearse a Git
# Solo el controlador en el clúster puede descifrarlos

# Instalar
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/latest/download/controller.yaml

# Cifrar un Secret
kubeseal --format=yaml < secret.yaml > sealed-secret.yaml

# El sealed-secret.yaml SÍ se puede commitear a Git
# Solo el clúster con la clave privada puede descifrarlo
```

### External Secrets Operator (AWS, GCP, Azure, Vault)

```yaml
# external-secret.yaml
# Sincroniza secretos desde AWS Secrets Manager, Vault, etc.
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-secret
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: db-secret
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: production/database
        property: password
```

---

## Ejercicios

### Ejercicio 1: ConfigMap Básico
Crea un ConfigMap con la configuración de una aplicación Spring Boot. Inyéctalo como variables de entorno en un Deployment y verifica que los valores son correctos con `kubectl exec`.

### Ejercicio 2: Secret Básico
Crea un Secret con credenciales de base de datos. Inyéctalo en un Deployment de Spring Boot y verifica que la aplicación se conecta correctamente.

### Ejercicio 3: ConfigMap como Archivo
Crea un ConfigMap con un archivo `application.yml` completo. Móntalo como volumen en el Deployment para que Spring Boot lo lea automáticamente.

### Ejercicio 4: Múltiples Entornos
Crea ConfigMaps y Secrets para tres entornos (dev, staging, prod). Despliega la misma imagen en cada entorno con diferente configuración.

### Ejercicio 5: Rotación de Secrets
Actualiza un Secret en Kubernetes y verifica cómo la aplicación reacciona. Investiga si necesita reiniciar el Pod o si detecta el cambio automáticamente.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Los Secrets están cifrados?**
R: Por defecto, los Secrets se almacenan codificados en base64 en etcd (no cifrados). Se puede habilitar encryption at rest para cifrarlos. Base64 NO es cifrado, es solo codificación.

**P: ¿Cuál es la diferencia entre ConfigMap y Secret?**
R: Ambos almacenan pares key-value. ConfigMap es para datos no sensibles (URLs, flags). Secret es para datos sensibles (contraseñas, tokens). Los Secrets tienen protecciones adicionales: se almacenan en tmpfs en los nodos, se pueden limitar con RBAC, y no se muestran en `kubectl describe`.

**P: ¿Cómo actualizo la configuración sin reiniciar los Pods?**
R: Si los ConfigMaps se montan como volúmenes, Kubernetes los actualiza automáticamente (puede tardar hasta 1 minuto). Si se usan como variables de entorno, necesitas reiniciar el Pod (`kubectl rollout restart deployment/mi-app`).

**P: ¿Se pueden commitear Secrets a Git?**
R: Nunca directamente. Usa Sealed Secrets (Bitnami) o External Secrets Operator para sincronizar secretos de forma segura.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Pensar que base64 = cifrado | base64 es codificación, no cifrado |
| Commitear Secrets a Git | Usar Sealed Secrets o gestores externos |
| Hardcodear configuración en la imagen | Externalizar con ConfigMap y Secret |
| No usar RBAC para Secrets | Limitar quién puede leer/escribir Secrets |
| Confundir `data` y `stringData` | `data` requiere base64; `stringData` acepta texto plano |
| No saber que envFrom inyecta todas las keys | Puede causar conflictos de nombres |

### Checklist de Configuración y Secretos

- [ ] ConfigMap para datos no sensibles
- [ ] Secret para datos sensibles
- [ ] Variables de entorno o montaje de archivos según el caso
- [ ] Secrets NO comiteados a Git
- [ ] RBAC configurado para Secrets
- [ ] Encryption at rest habilitado en etcd
- [ ] Spring Boot lee las variables automáticamente
- [ ] Estrategia de rotación de secretos definida
- [ ] Un ConfigMap/Secret por entorno

---

> **Siguiente:** [05 - Health Checks y Scaling](./05-health-scaling.md) - Probes, HPA y gestión de recursos.
