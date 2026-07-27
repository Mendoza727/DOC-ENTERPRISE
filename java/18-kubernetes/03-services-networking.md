# 03 - Services y Networking en Kubernetes

## Tabla de Contenidos

- [Introducción](#introducción)
- [¿Por qué necesitamos Services?](#por-qué-necesitamos-services)
- [Tipos de Services](#tipos-de-services)
- [ClusterIP](#clusterip)
- [NodePort](#nodeport)
- [LoadBalancer](#loadbalancer)
- [Ingress](#ingress)
- [DNS Interno de Kubernetes](#dns-interno-de-kubernetes)
- [Networking entre Pods](#networking-entre-pods)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Los Services proporcionan una forma estable de acceder a un conjunto de Pods. Como los Pods son efímeros (se crean y destruyen frecuentemente), sus IPs cambian constantemente. Un Service proporciona una IP y un nombre DNS estables que redirigen el tráfico a los Pods correctos.

```mermaid
graph TB
    subgraph "Sin Service"
        CLIENT1["Cliente"] -->|"IP: 10.0.0.5?"| POD_A["Pod A<br/>IP: 10.0.0.5<br/>(puede morir)"]
        CLIENT1 -.->|"Pod murió, nueva IP?"| POD_A2["Pod A'<br/>IP: 10.0.0.9<br/>(nuevo)"]
    end

    subgraph "Con Service"
        CLIENT2["Cliente"] -->|"mi-app-svc:8080<br/>(siempre estable)"| SVC["Service<br/>mi-app-svc<br/>IP: 10.96.0.100"]
        SVC --> POD_B1["Pod 1"]
        SVC --> POD_B2["Pod 2"]
        SVC --> POD_B3["Pod 3"]
    end

    style SVC fill:#3498db,color:#fff
    style POD_A fill:#e74c3c,color:#fff
```

---

## ¿Por qué necesitamos Services?

| Problema | Solución del Service |
|---------|---------------------|
| Los Pods tienen IPs dinámicas | Service tiene IP y DNS estables |
| Múltiples réplicas del mismo Pod | Load balancing automático entre réplicas |
| Descubrimiento de servicios | DNS interno: `mi-app-svc.default.svc.cluster.local` |
| Exposición externa | NodePort, LoadBalancer, Ingress |
| Desacoplamiento | Otros servicios apuntan al Service, no a Pods individuales |

---

## Tipos de Services

```mermaid
graph TB
    subgraph "Tipos de Service"
        CIP["ClusterIP<br/>Solo accesible<br/>dentro del clúster"]
        NP["NodePort<br/>Accesible desde<br/>fuera del clúster<br/>Puerto 30000-32767"]
        LB["LoadBalancer<br/>IP externa<br/>proporcionada por<br/>el cloud provider"]
        EXT["ExternalName<br/>Alias DNS<br/>a servicio externo"]
    end

    INT["Tráfico Interno"] --> CIP
    EXT_T["Tráfico Externo"] --> NP
    EXT_T --> LB

    style CIP fill:#3498db,color:#fff
    style NP fill:#f39c12,color:#fff
    style LB fill:#27ae60,color:#fff
    style EXT fill:#95a5a6,color:#fff
```

| Tipo | Acceso | Uso | Ejemplo |
|------|--------|-----|---------|
| **ClusterIP** | Solo interno | Comunicación entre servicios | BD, Redis, servicios internos |
| **NodePort** | IP del nodo + puerto | Desarrollo, testing | `nodo-ip:30080` |
| **LoadBalancer** | IP pública externa | Producción en cloud | `35.200.100.50:80` |
| **ExternalName** | Alias DNS | Servicios externos | `mi-api.external.com` |

---

## ClusterIP

ClusterIP es el tipo por defecto. Crea una IP virtual interna accesible solo desde dentro del clúster.

```yaml
# service-clusterip.yaml
apiVersion: v1
kind: Service
metadata:
  name: mi-app-svc
  labels:
    app: mi-app
spec:
  type: ClusterIP                # Tipo por defecto (puede omitirse)
  selector:
    app: mi-app                  # Selecciona Pods con label app=mi-app
  ports:
    - name: http
      port: 80                   # Puerto del Service
      targetPort: 8080           # Puerto del Pod/Container
      protocol: TCP

---
# Service para PostgreSQL (solo accesible internamente)
apiVersion: v1
kind: Service
metadata:
  name: postgres-svc
spec:
  type: ClusterIP
  selector:
    app: postgres
  ports:
    - port: 5432
      targetPort: 5432
```

```mermaid
graph TB
    subgraph "Clúster Kubernetes"
        SVC["Service: mi-app-svc<br/>ClusterIP: 10.96.0.100<br/>Port: 80"]
        POD1["Pod 1<br/>IP: 10.0.0.5<br/>Port: 8080"]
        POD2["Pod 2<br/>IP: 10.0.0.6<br/>Port: 8080"]
        POD3["Pod 3<br/>IP: 10.0.0.7<br/>Port: 8080"]

        OTHER["Otro Pod<br/>(cliente)"]
    end

    OTHER -->|"mi-app-svc:80"| SVC
    SVC -->|"Round Robin"| POD1
    SVC -->|"Round Robin"| POD2
    SVC -->|"Round Robin"| POD3

    EXTERNAL["Tráfico externo"] -.->|"No accesible"| SVC

    style SVC fill:#3498db,color:#fff
    style EXTERNAL fill:#e74c3c,color:#fff
```

```bash
# Dentro de otro Pod en el clúster, se puede acceder con:
# curl http://mi-app-svc:80
# curl http://mi-app-svc.default.svc.cluster.local:80
# La conexión de Spring Boot a PostgreSQL sería:
# spring.datasource.url=jdbc:postgresql://postgres-svc:5432/miapp
```

---

## NodePort

NodePort expone el Service en un puerto estático en todos los nodos del clúster (rango 30000-32767).

```yaml
# service-nodeport.yaml
apiVersion: v1
kind: Service
metadata:
  name: mi-app-nodeport
spec:
  type: NodePort
  selector:
    app: mi-app
  ports:
    - name: http
      port: 80                   # Puerto del Service (interno)
      targetPort: 8080           # Puerto del contenedor
      nodePort: 30080            # Puerto en el nodo (30000-32767)
```

```mermaid
graph TB
    EXT["Tráfico externo<br/>http://nodo-ip:30080"]

    subgraph "Nodo 1 (IP: 192.168.1.10)"
        NP1["NodePort: 30080"]
        SVC1["Service"]
        P1["Pod"]
    end

    subgraph "Nodo 2 (IP: 192.168.1.11)"
        NP2["NodePort: 30080"]
        SVC2["Service"]
        P2["Pod"]
    end

    EXT --> NP1
    EXT --> NP2
    NP1 --> SVC1 --> P1
    NP2 --> SVC2 --> P2

    style EXT fill:#e74c3c,color:#fff
    style NP1 fill:#f39c12,color:#fff
    style NP2 fill:#f39c12,color:#fff
```

```bash
# Acceder desde fuera del clúster
curl http://192.168.1.10:30080

# Con Minikube
minikube service mi-app-nodeport --url
# http://192.168.49.2:30080
```

---

## LoadBalancer

LoadBalancer solicita un balanceador de carga externo al proveedor cloud (AWS ELB, GCP LB, Azure LB).

```yaml
# service-loadbalancer.yaml
apiVersion: v1
kind: Service
metadata:
  name: mi-app-lb
  annotations:
    # Anotaciones específicas del cloud provider
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
spec:
  type: LoadBalancer
  selector:
    app: mi-app
  ports:
    - name: http
      port: 80                   # Puerto público
      targetPort: 8080           # Puerto del contenedor
```

```bash
# Ver la IP externa asignada
kubectl get svc mi-app-lb
# NAME        TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)        AGE
# mi-app-lb   LoadBalancer   10.96.0.100    35.200.100.50    80:31234/TCP   5m

# Acceder desde internet
curl http://35.200.100.50:80
```

---

## Ingress

Ingress es un objeto que gestiona el acceso HTTP/HTTPS externo a los Services del clúster. Funciona como un reverse proxy / load balancer de capa 7 (HTTP).

```mermaid
graph TB
    INTERNET["Internet<br/>usuario.ejemplo.com"]
    INGRESS["Ingress Controller<br/>(Nginx, Traefik, etc.)"]

    subgraph "Clúster Kubernetes"
        SVC_API["Service: api-svc<br/>ClusterIP"]
        SVC_WEB["Service: web-svc<br/>ClusterIP"]
        SVC_ADMIN["Service: admin-svc<br/>ClusterIP"]

        API_PODS["Pods API"]
        WEB_PODS["Pods Web"]
        ADMIN_PODS["Pods Admin"]
    end

    INTERNET -->|"HTTPS"| INGRESS
    INGRESS -->|"/api/*"| SVC_API
    INGRESS -->|"/"| SVC_WEB
    INGRESS -->|"/admin/*"| SVC_ADMIN

    SVC_API --> API_PODS
    SVC_WEB --> WEB_PODS
    SVC_ADMIN --> ADMIN_PODS

    style INGRESS fill:#3498db,color:#fff
    style INTERNET fill:#e74c3c,color:#fff
```

### Instalar Ingress Controller (Nginx)

```bash
# Con Minikube
minikube addons enable ingress

# Con kubectl (cualquier clúster)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

### Definición de Ingress

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mi-app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.miempresa.com
      secretName: api-tls-secret
  rules:
    # Regla basada en host
    - host: api.miempresa.com
      http:
        paths:
          # Ruta /api/* -> servicio api
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
          # Ruta / -> servicio web
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-svc
                port:
                  number: 80

    # Segundo host
    - host: admin.miempresa.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: admin-svc
                port:
                  number: 80
```

---

## DNS Interno de Kubernetes

Kubernetes tiene un servicio DNS interno que permite resolver nombres de Services a sus IPs.

```
Formato completo: <service-name>.<namespace>.svc.cluster.local
Formato corto (mismo namespace): <service-name>
```

| Desde | URL de conexión | Ejemplo |
|-------|----------------|---------|
| Mismo namespace | `mi-app-svc` | `jdbc:postgresql://postgres-svc:5432/miapp` |
| Otro namespace | `mi-app-svc.otro-ns` | `http://api-svc.produccion:80` |
| FQDN completo | `mi-app-svc.default.svc.cluster.local` | Para scripts y debug |

```yaml
# application-kubernetes.yml para Spring Boot
spring:
  datasource:
    # Usar nombre del Service de Kubernetes como host
    url: jdbc:postgresql://postgres-svc:5432/miapp
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  data:
    redis:
      host: redis-svc          # Nombre del Service de Redis
      port: 6379
```

---

## Networking entre Pods

```mermaid
graph TB
    subgraph "Namespace: produccion"
        API["Pod: API<br/>Spring Boot"]
        DB["Pod: PostgreSQL"]
        CACHE["Pod: Redis"]
        API_SVC["Svc: api-svc"]
        DB_SVC["Svc: postgres-svc"]
        CACHE_SVC["Svc: redis-svc"]
    end

    API -->|"postgres-svc:5432"| DB_SVC
    DB_SVC --> DB
    API -->|"redis-svc:6379"| CACHE_SVC
    CACHE_SVC --> CACHE

    ING["Ingress"] -->|"api.ejemplo.com"| API_SVC
    API_SVC --> API

    style API fill:#27ae60,color:#fff
    style DB fill:#3498db,color:#fff
    style CACHE fill:#e74c3c,color:#fff
    style ING fill:#f39c12,color:#fff
```

---

## Ejercicios

### Ejercicio 1: ClusterIP Service
Crea un Deployment con 3 réplicas de Nginx y un Service ClusterIP. Desde otro Pod, verifica que puedes acceder al Service por nombre DNS.

### Ejercicio 2: NodePort Service
Expón el Deployment anterior con un Service NodePort. Accede desde tu máquina local al puerto del nodo.

### Ejercicio 3: Ingress
Instala un Ingress Controller (Nginx) y crea un Ingress que enrute `/api` a un servicio y `/web` a otro servicio.

### Ejercicio 4: Comunicación entre Servicios
Despliega Spring Boot + PostgreSQL. Configura la URL de conexión usando el nombre del Service de Kubernetes.

### Ejercicio 5: Múltiples Hosts
Crea un Ingress con dos hosts diferentes (`api.local` y `admin.local`) que enruten a Services diferentes.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre ClusterIP, NodePort y LoadBalancer?**
R: ClusterIP es solo interno (comunicación entre servicios). NodePort expone un puerto en todos los nodos (30000-32767). LoadBalancer pide al cloud provider una IP pública con balanceo de carga. ClusterIP es el tipo por defecto.

**P: ¿Qué es un Ingress y por qué usarlo?**
R: Un Ingress es un proxy HTTP/HTTPS que enruta tráfico externo a Services internos basándose en reglas de host y path. Es más eficiente que crear un LoadBalancer por cada Service. Permite TLS, virtual hosting y routing basado en URL.

**P: ¿Cómo se comunican los Pods entre sí?**
R: A través de Services y el DNS interno de Kubernetes. Un Pod accede a otro Service usando `<service-name>:<port>` dentro del mismo namespace, o `<service-name>.<namespace>:<port>` entre namespaces.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Hardcodear IPs de Pods | Usar nombres de Service (DNS interno) |
| Confundir Service con Ingress | Service opera en capa 4 (TCP); Ingress en capa 7 (HTTP) |
| No saber los rangos de NodePort | 30000-32767 |
| Pensar que LoadBalancer funciona sin cloud provider | En Minikube necesitas MetalLB o `minikube tunnel` |
| No entender el selector del Service | El Service enruta tráfico a Pods cuyas labels coinciden con el selector |

### Checklist de Services y Networking

- [ ] Entiendo los 4 tipos de Services
- [ ] Uso ClusterIP para comunicación interna
- [ ] Sé configurar NodePort y LoadBalancer
- [ ] Puedo crear y configurar un Ingress con TLS
- [ ] Uso nombres DNS internos para la comunicación entre servicios
- [ ] Entiendo el concepto de selector en Services
- [ ] Sé instalar un Ingress Controller

---

> **Siguiente:** [04 - Configuración y Secretos](./04-configuracion-secretos.md) - Gestiona configuración con ConfigMaps y Secrets.
