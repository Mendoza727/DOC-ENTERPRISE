# Módulo 18: Kubernetes para Desarrolladores Java

## Descripción General

Este módulo cubre Kubernetes (K8s) desde la perspectiva de un desarrollador Java/Spring Boot. Aprenderás la arquitectura de Kubernetes, cómo desplegar aplicaciones, configurar servicios, gestionar configuración y secretos, implementar health checks, autoescalado, y realizar un deploy completo de Spring Boot con Helm.

## Contenido del Módulo

| # | Archivo | Tema Principal | Nivel |
|---|---------|---------------|-------|
| 01 | `01-fundamentos-k8s.md` | Arquitectura K8s, componentes, kubectl | Fundamental |
| 02 | `02-pods-deployments.md` | Pod, Deployment, ReplicaSet, scaling, YAML | Fundamental |
| 03 | `03-services-networking.md` | Service (ClusterIP, NodePort, LoadBalancer), Ingress | Intermedio |
| 04 | `04-configuracion-secretos.md` | ConfigMap, Secret, gestión de configuración | Intermedio |
| 05 | `05-health-scaling.md` | Probes (liveness, readiness, startup), HPA, resources | Avanzado |
| 06 | `06-deploy-springboot.md` | Deploy completo de Spring Boot en K8s, Helm | Avanzado |

## Arquitectura de Kubernetes

```mermaid
graph TB
    subgraph "Control Plane"
        API["API Server"]
        ETCD["etcd<br/>(Base de datos)"]
        SCHED["Scheduler"]
        CM["Controller Manager"]
    end

    subgraph "Worker Node 1"
        KUBELET1["kubelet"]
        PROXY1["kube-proxy"]
        POD1["Pod: Spring Boot"]
        POD2["Pod: Spring Boot"]
    end

    subgraph "Worker Node 2"
        KUBELET2["kubelet"]
        PROXY2["kube-proxy"]
        POD3["Pod: PostgreSQL"]
        POD4["Pod: Redis"]
    end

    API --> ETCD
    API --> SCHED
    API --> CM
    API --> KUBELET1
    API --> KUBELET2
    KUBELET1 --> POD1
    KUBELET1 --> POD2
    KUBELET2 --> POD3
    KUBELET2 --> POD4

    style API fill:#3498db,color:#fff
    style ETCD fill:#27ae60,color:#fff
    style POD1 fill:#f39c12,color:#fff
    style POD2 fill:#f39c12,color:#fff
```

## Prerrequisitos

- [x] Docker instalado y conocimientos del Módulo 17
- [x] kubectl instalado
- [x] Minikube, kind, o Docker Desktop con Kubernetes habilitado
- [x] Conocimientos de Spring Boot
- [x] Conocimientos básicos de YAML

## Comandos Rápidos de Referencia

```bash
# Información del clúster
kubectl cluster-info
kubectl get nodes

# Desplegar aplicación
kubectl apply -f deployment.yaml
kubectl get pods
kubectl get services

# Escalar
kubectl scale deployment mi-app --replicas=3

# Logs y debug
kubectl logs -f <pod-name>
kubectl exec -it <pod-name> -- bash
kubectl describe pod <pod-name>

# Helm
helm install mi-app ./helm-chart
helm upgrade mi-app ./helm-chart
helm list
```

## Flujo de Aprendizaje

```mermaid
graph LR
    A["01 Fundamentos"] --> B["02 Pods &<br/>Deployments"]
    B --> C["03 Services &<br/>Networking"]
    C --> D["04 ConfigMaps &<br/>Secrets"]
    D --> E["05 Health &<br/>Scaling"]
    E --> F["06 Deploy<br/>Spring Boot"]

    style A fill:#3498db,color:#fff
    style F fill:#e74c3c,color:#fff
```

## Recursos Externos

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Helm Documentation](https://helm.sh/docs/)
- [Spring Cloud Kubernetes](https://spring.io/projects/spring-cloud-kubernetes)
- [Minikube](https://minikube.sigs.k8s.io/)

---

> **Nota:** Se recomienda completar el Módulo 17 (Docker) antes de este módulo.
