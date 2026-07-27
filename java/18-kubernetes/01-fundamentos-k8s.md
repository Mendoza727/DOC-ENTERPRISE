# 01 - Fundamentos de Kubernetes

## Tabla de Contenidos

- [Introducción](#introducción)
- [¿Por qué Kubernetes?](#por-qué-kubernetes)
- [Arquitectura de Kubernetes](#arquitectura-de-kubernetes)
- [Componentes del Control Plane](#componentes-del-control-plane)
- [Componentes del Worker Node](#componentes-del-worker-node)
- [Objetos de Kubernetes](#objetos-de-kubernetes)
- [Instalación del Entorno Local](#instalación-del-entorno-local)
- [kubectl: La Herramienta de Línea de Comandos](#kubectl-la-herramienta-de-línea-de-comandos)
- [Namespaces](#namespaces)
- [Ejercicios](#ejercicios)
- [FAQ y Errores en Entrevistas](#faq-y-errores-en-entrevistas)

---

## Introducción

Kubernetes (K8s) es una plataforma de orquestación de contenedores de código abierto, originalmente desarrollada por Google. Automatiza el despliegue, escalado y gestión de aplicaciones contenerizadas. Para desarrolladores Java, Kubernetes es el estándar de facto para ejecutar aplicaciones Spring Boot en producción a escala.

### ¿Qué problemas resuelve Kubernetes?

| Problema | Sin Kubernetes | Con Kubernetes |
|---------|---------------|----------------|
| **Escalado** | Manual, lento | Automático (HPA) |
| **Alta disponibilidad** | Configuración manual | Réplicas + self-healing |
| **Despliegue** | Downtime durante deploy | Rolling updates, zero-downtime |
| **Descubrimiento de servicios** | IPs hardcodeadas | DNS interno automático |
| **Configuración** | Archivos en el servidor | ConfigMaps y Secrets |
| **Balanceo de carga** | Nginx/HAProxy manual | Services con load balancing |
| **Recuperación ante fallos** | Reinicio manual | Auto-restart y re-scheduling |

---

## ¿Por qué Kubernetes?

```mermaid
graph TB
    subgraph "Evolución del Despliegue"
        TRAD["Tradicional<br/>Apps en servidores físicos<br/>Sin aislamiento"]
        VM["Virtualización<br/>VMs con aislamiento<br/>Desperdicio de recursos"]
        CONT["Contenedores<br/>Docker, ligeros<br/>Aislamiento a nivel de proceso"]
        K8S["Orquestación<br/>Kubernetes<br/>Gestión automática a escala"]
    end

    TRAD --> VM --> CONT --> K8S

    style TRAD fill:#95a5a6,color:#fff
    style VM fill:#f39c12,color:#fff
    style CONT fill:#3498db,color:#fff
    style K8S fill:#27ae60,color:#fff
```

---

## Arquitectura de Kubernetes

```mermaid
graph TB
    subgraph "Control Plane (Master)"
        API["API Server<br/>Punto de entrada<br/>REST API"]
        ETCD["etcd<br/>Base de datos<br/>Estado del clúster"]
        SCHED["Scheduler<br/>Decide dónde correr<br/>cada Pod"]
        CM["Controller Manager<br/>Controla el estado<br/>deseado vs actual"]
        CCM["Cloud Controller<br/>Manager<br/>(AWS, GCP, Azure)"]
    end

    subgraph "Worker Node 1"
        K1["kubelet<br/>Agente del nodo"]
        KP1["kube-proxy<br/>Networking"]
        CR1["Container Runtime<br/>(containerd)"]
        P1["Pod A"]
        P2["Pod B"]
    end

    subgraph "Worker Node 2"
        K2["kubelet"]
        KP2["kube-proxy"]
        CR2["Container Runtime"]
        P3["Pod C"]
        P4["Pod D"]
    end

    API <--> ETCD
    API <--> SCHED
    API <--> CM
    API <--> CCM

    API <--> K1
    API <--> K2

    K1 --> CR1
    CR1 --> P1
    CR1 --> P2

    K2 --> CR2
    CR2 --> P3
    CR2 --> P4

    style API fill:#3498db,color:#fff
    style ETCD fill:#27ae60,color:#fff
    style SCHED fill:#f39c12,color:#fff
    style CM fill:#e74c3c,color:#fff
```

---

## Componentes del Control Plane

| Componente | Función | Analogía |
|-----------|---------|---------|
| **API Server** | Punto de entrada para todas las operaciones. Expone la API REST de Kubernetes | Recepcionista del hotel |
| **etcd** | Base de datos distribuida key-value que almacena todo el estado del clúster | Libro de registros del hotel |
| **Scheduler** | Decide en qué nodo se ejecutará cada Pod nuevo, según recursos y restricciones | Asignador de habitaciones |
| **Controller Manager** | Ejecuta los controladores que mantienen el estado deseado (ReplicaSet, Deployment, etc.) | Supervisor que verifica que todo funcione |
| **Cloud Controller Manager** | Integración con APIs del proveedor cloud (AWS, GCP, Azure) | Conecta con servicios externos |

---

## Componentes del Worker Node

| Componente | Función | Analogía |
|-----------|---------|---------|
| **kubelet** | Agente que corre en cada nodo. Se asegura de que los contenedores estén corriendo en los Pods | Camarero que sirve las habitaciones |
| **kube-proxy** | Mantiene las reglas de red del nodo. Permite la comunicación con los Pods | Conmutador telefónico |
| **Container Runtime** | Software que ejecuta los contenedores (containerd, CRI-O) | Motor que ejecuta los contenedores |

---

## Objetos de Kubernetes

```mermaid
graph TB
    subgraph "Objetos Principales"
        POD["Pod<br/>Unidad mínima"]
        RS["ReplicaSet<br/>Mantiene N réplicas"]
        DEPLOY["Deployment<br/>Gestión declarativa"]
        SVC["Service<br/>Acceso de red estable"]
        ING["Ingress<br/>HTTP routing externo"]
        CM["ConfigMap<br/>Configuración"]
        SEC["Secret<br/>Datos sensibles"]
        PV["PersistentVolume<br/>Almacenamiento"]
        NS["Namespace<br/>Aislamiento lógico"]
        HPA["HPA<br/>Autoescalado"]
    end

    DEPLOY --> RS --> POD
    SVC --> POD
    ING --> SVC
    CM --> POD
    SEC --> POD
    PV --> POD

    style DEPLOY fill:#3498db,color:#fff
    style POD fill:#27ae60,color:#fff
    style SVC fill:#f39c12,color:#fff
```

| Objeto | Descripción | Archivo YAML |
|--------|-------------|-------------|
| **Pod** | Unidad mínima de ejecución (uno o más contenedores) | `pod.yaml` |
| **ReplicaSet** | Mantiene un número específico de réplicas de un Pod | Creado por Deployment |
| **Deployment** | Gestión declarativa de Pods: rolling updates, rollback | `deployment.yaml` |
| **Service** | Acceso de red estable a un conjunto de Pods | `service.yaml` |
| **Ingress** | Enrutamiento HTTP/HTTPS externo a Services | `ingress.yaml` |
| **ConfigMap** | Configuración en formato key-value | `configmap.yaml` |
| **Secret** | Datos sensibles (codificados en base64) | `secret.yaml` |
| **PersistentVolume** | Almacenamiento persistente | `pv.yaml` |
| **Namespace** | Aislamiento lógico dentro del clúster | `namespace.yaml` |
| **HPA** | Horizontal Pod Autoscaler | `hpa.yaml` |

---

## Instalación del Entorno Local

### Opciones de Clúster Local

| Herramienta | Ideal para | Instalación |
|------------|-----------|-------------|
| **Minikube** | Aprendizaje, desarrollo | `brew install minikube` / `choco install minikube` |
| **Docker Desktop** | Desarrollo (ya instalado) | Habilitar en Settings > Kubernetes |
| **kind** | CI/CD, testing | `brew install kind` / `go install sigs.k8s.io/kind` |
| **k3s** | Producción ligera, ARM | `curl -sfL https://get.k3s.io \| sh -` |

```bash
# ============================================
# Minikube
# ============================================
# Instalar
brew install minikube       # macOS
choco install minikube     # Windows
# Linux: descargar binario desde https://minikube.sigs.k8s.io/

# Iniciar clúster
minikube start --driver=docker --memory=4096 --cpus=2

# Verificar
minikube status
kubectl get nodes

# Dashboard web
minikube dashboard

# Detener / eliminar
minikube stop
minikube delete

# ============================================
# Docker Desktop
# ============================================
# Settings > Kubernetes > Enable Kubernetes > Apply & Restart
kubectl config use-context docker-desktop
kubectl get nodes

# ============================================
# kind (Kubernetes IN Docker)
# ============================================
kind create cluster --name mi-cluster
kubectl cluster-info --context kind-mi-cluster
kind delete cluster --name mi-cluster
```

---

## kubectl: La Herramienta de Línea de Comandos

```bash
# ============================================
# INFORMACIÓN DEL CLÚSTER
# ============================================
kubectl cluster-info                    # Información del clúster
kubectl get nodes                       # Nodos del clúster
kubectl get nodes -o wide              # Con más detalle
kubectl version                        # Versión de cliente y servidor

# ============================================
# GESTIÓN DE RECURSOS (CRUD)
# ============================================
# Crear recursos desde archivo YAML
kubectl apply -f deployment.yaml       # Crear o actualizar
kubectl create -f pod.yaml             # Solo crear (error si existe)

# Leer recursos
kubectl get pods                       # Listar pods
kubectl get pods -o wide              # Con IP y nodo
kubectl get pods -o yaml              # Formato YAML completo
kubectl get pods -o json              # Formato JSON
kubectl get pods -w                   # Watch: ver cambios en tiempo real
kubectl get all                       # Todos los recursos

# Describir (detalle y eventos)
kubectl describe pod <pod-name>
kubectl describe deployment <deployment-name>
kubectl describe service <service-name>

# Actualizar
kubectl apply -f deployment.yaml       # Aplicar cambios
kubectl edit deployment <name>         # Editar en vivo

# Eliminar
kubectl delete -f deployment.yaml      # Eliminar recurso del archivo
kubectl delete pod <pod-name>          # Eliminar pod específico
kubectl delete deployment <name>       # Eliminar deployment

# ============================================
# DEPURACIÓN
# ============================================
kubectl logs <pod-name>                # Ver logs
kubectl logs -f <pod-name>            # Seguir logs (tail -f)
kubectl logs <pod-name> -c <container> # Logs de contenedor específico
kubectl logs --previous <pod-name>     # Logs del contenedor anterior (crashed)

kubectl exec -it <pod-name> -- bash    # Shell interactivo
kubectl exec -it <pod-name> -- sh      # Si no hay bash
kubectl exec <pod-name> -- env         # Ver variables de entorno

kubectl port-forward <pod-name> 8080:8080    # Port forward local
kubectl port-forward svc/<service> 8080:80   # Port forward a servicio

kubectl top pods                       # Uso de recursos (CPU/RAM)
kubectl top nodes

# ============================================
# ATAJOS Y ALIAS ÚTILES
# ============================================
# Alias recomendados (agregar a ~/.bashrc o ~/.zshrc)
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get services'
alias kgd='kubectl get deployments'
alias kaf='kubectl apply -f'
alias kdel='kubectl delete -f'
alias klogs='kubectl logs -f'
```

---

## Namespaces

Los namespaces proporcionan aislamiento lógico dentro de un clúster de Kubernetes. Son útiles para separar entornos (dev, staging, prod) o equipos.

```bash
# Namespaces por defecto en Kubernetes
kubectl get namespaces
# NAME              STATUS   AGE
# default           Active   1d    <-- Namespace por defecto
# kube-system       Active   1d    <-- Componentes internos de K8s
# kube-public       Active   1d    <-- Recursos públicos
# kube-node-lease   Active   1d    <-- Heartbeat de nodos

# Crear namespace
kubectl create namespace desarrollo
kubectl create namespace produccion

# Usar namespace específico
kubectl get pods -n desarrollo
kubectl apply -f deployment.yaml -n desarrollo

# Cambiar namespace por defecto
kubectl config set-context --current --namespace=desarrollo
```

```yaml
# namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: mi-app
  labels:
    environment: production
    team: backend
```

---

## Ejercicios

### Ejercicio 1: Instalar y Verificar
Instala Minikube (o habilita K8s en Docker Desktop). Verifica que el clúster funciona con `kubectl get nodes` y `kubectl cluster-info`.

### Ejercicio 2: kubectl Básico
Ejecuta un pod Nginx (`kubectl run nginx --image=nginx`), verifica que está corriendo, accede a sus logs, abre un shell dentro del pod, y finalmente elimínalo.

### Ejercicio 3: Namespaces
Crea namespaces "dev" y "staging". Despliega un pod Nginx en cada uno. Verifica que los pods solo son visibles en su namespace.

### Ejercicio 4: Explorar el Clúster
Usa `kubectl get all --all-namespaces` para explorar todos los recursos del clúster. Identifica los componentes del sistema en `kube-system`.

### Ejercicio 5: YAML Básico
Crea un archivo `pod.yaml` para un pod con la imagen `eclipse-temurin:17-jre-alpine` que ejecute `java -version`. Aplícalo y verifica los logs.

---

## FAQ y Errores en Entrevistas

### Preguntas Frecuentes

**P: ¿Cuál es la diferencia entre Docker y Kubernetes?**
R: Docker es una plataforma para crear y ejecutar contenedores individuales. Kubernetes es un orquestador que gestiona múltiples contenedores a escala: despliegue, escalado, networking, alta disponibilidad y self-healing. Docker construye contenedores; Kubernetes los orquesta.

**P: ¿Qué es un Pod?**
R: Un Pod es la unidad mínima de ejecución en Kubernetes. Contiene uno o más contenedores que comparten red y almacenamiento. En la práctica, la mayoría de Pods tienen un solo contenedor (tu aplicación Spring Boot).

**P: ¿Qué es etcd?**
R: etcd es una base de datos distribuida key-value que almacena todo el estado del clúster de Kubernetes. Si etcd se pierde, se pierde toda la configuración del clúster. Es el componente más crítico.

**P: ¿Necesito saber Kubernetes como desarrollador Java?**
R: Sí. En la mayoría de empresas modernas, los desarrolladores necesitan entender Kubernetes para: escribir Dockerfiles adecuados, configurar health checks, gestionar configuración con ConfigMaps/Secrets, y depurar problemas en producción.

### Errores Comunes en Entrevistas

| Error | Corrección |
|-------|-----------|
| Confundir Docker con Kubernetes | Docker = contenedores; K8s = orquestación |
| No saber qué es un Pod | Unidad mínima de K8s, contiene 1+ contenedores |
| Pensar que K8s reemplaza a Docker | K8s usa un container runtime (containerd), Docker es una opción |
| No conocer los componentes del control plane | API Server, etcd, Scheduler, Controller Manager |
| No saber la diferencia entre Pod y contenedor | Un Pod puede tener múltiples contenedores que comparten red |
| Confundir kubectl apply con create | `apply` es declarativo (idempotente); `create` es imperativo |

### Checklist de Fundamentos K8s

- [ ] Entiendo la arquitectura de Kubernetes (Control Plane + Workers)
- [ ] Conozco los componentes: API Server, etcd, Scheduler, kubelet
- [ ] Sé usar kubectl: get, describe, apply, delete, logs, exec
- [ ] Entiendo qué es un Pod, Deployment, Service
- [ ] Puedo instalar y usar un clúster local (Minikube/kind)
- [ ] Sé crear y usar namespaces
- [ ] Entiendo la diferencia entre Docker y Kubernetes

---

> **Siguiente:** [02 - Pods y Deployments](./02-pods-deployments.md) - Aprende a crear y gestionar Pods y Deployments.
