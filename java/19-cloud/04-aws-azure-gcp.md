# Deploy en AWS, Azure y GCP

## Tabla de Contenidos

- [Estrategias de Despliegue](#estrategias-de-despliegue)
- [Amazon Web Services (AWS)](#amazon-web-services-aws)
- [Microsoft Azure](#microsoft-azure)
- [Google Cloud Platform (GCP)](#google-cloud-platform-gcp)
- [Comparativa de Servicios](#comparativa-de-servicios)
- [Multi-Cloud y Cloud Agnostic](#multi-cloud-y-cloud-agnostic)
- [Ejercicios](#ejercicios)
- [FAQ](#faq)

---

## Estrategias de Despliegue

```mermaid
graph TD
    APP[Aplicacion Java] --> IaaS[IaaS: VMs]
    APP --> PaaS[PaaS: App Services]
    APP --> CaaS[CaaS: Contenedores]
    APP --> FaaS[FaaS: Serverless]

    IaaS --> EC2[AWS EC2]
    IaaS --> AVM[Azure VM]
    IaaS --> GCE[GCP Compute Engine]

    PaaS --> EB[AWS Elastic Beanstalk]
    PaaS --> AAS[Azure App Service]
    PaaS --> GAE[GCP App Engine]

    CaaS --> ECS[AWS ECS/EKS]
    CaaS --> ACA[Azure Container Apps]
    CaaS --> GKE[GCP GKE/Cloud Run]

    FaaS --> LAM[AWS Lambda]
    FaaS --> AF[Azure Functions]
    FaaS --> GCF[GCP Cloud Functions]
```

| Modelo | Control | Complejidad | Escalabilidad | Costo |
|--------|---------|-------------|---------------|-------|
| **IaaS** (VMs) | Total | Alta | Manual/Auto-scaling | Medio |
| **PaaS** | Medio | Baja | Automatica | Medio-Alto |
| **CaaS** (Contenedores) | Alto | Media | Automatica | Variable |
| **FaaS** (Serverless) | Bajo | Baja | Automatica, pago por uso | Bajo (poco trafico) |

---

## Amazon Web Services (AWS)

### AWS SDK para Java

```xml
<!-- pom.xml: BOM de AWS SDK v2 -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>bom</artifactId>
            <version>2.25.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- S3 -->
    <dependency>
        <groupId>software.amazon.awssdk</groupId>
        <artifactId>s3</artifactId>
    </dependency>
    <!-- DynamoDB -->
    <dependency>
        <groupId>software.amazon.awssdk</groupId>
        <artifactId>dynamodb-enhanced</artifactId>
    </dependency>
    <!-- SQS -->
    <dependency>
        <groupId>software.amazon.awssdk</groupId>
        <artifactId>sqs</artifactId>
    </dependency>
    <!-- Secrets Manager -->
    <dependency>
        <groupId>software.amazon.awssdk</groupId>
        <artifactId>secretsmanager</artifactId>
    </dependency>
</dependencies>
```

### S3 - Almacenamiento de Objetos

```java
@Service
public class S3Service {

    private final S3Client s3Client;
    private final String bucketName;

    public S3Service(
            @Value("${aws.s3.bucket}") String bucketName,
            @Value("${aws.region}") String region) {
        this.bucketName = bucketName;
        this.s3Client = S3Client.builder()
            .region(Region.of(region))
            .build();
    }

    // Subir archivo
    public String upload(String key, byte[] data, String contentType) {
        PutObjectRequest request = PutObjectRequest.builder()
            .bucket(bucketName)
            .key(key)
            .contentType(contentType)
            .build();

        s3Client.putObject(request, RequestBody.fromBytes(data));
        return "https://" + bucketName + ".s3.amazonaws.com/" + key;
    }

    // Subir archivo multipart grande (>100MB)
    public String uploadMultipart(String key, Path filePath) {
        S3TransferManager transferManager = S3TransferManager.builder()
            .s3Client(S3AsyncClient.builder().region(Region.US_EAST_1).build())
            .build();

        Upload upload = transferManager.upload(UploadRequest.builder()
            .putObjectRequest(PutObjectRequest.builder()
                .bucket(bucketName)
                .key(key)
                .build())
            .source(filePath)
            .build());

        upload.completionFuture().join();
        return key;
    }

    // Descargar archivo
    public byte[] download(String key) {
        GetObjectRequest request = GetObjectRequest.builder()
            .bucket(bucketName)
            .key(key)
            .build();

        return s3Client.getObjectAsBytes(request).asByteArray();
    }

    // Generar URL firmada (acceso temporal)
    public String generarUrlFirmada(String key, Duration duracion) {
        S3Presigner presigner = S3Presigner.builder()
            .region(Region.US_EAST_1)
            .build();

        GetObjectPresignRequest presignRequest = GetObjectPresignRequest.builder()
            .signatureDuration(duracion)
            .getObjectRequest(GetObjectRequest.builder()
                .bucket(bucketName)
                .key(key)
                .build())
            .build();

        return presigner.presignGetObject(presignRequest).url().toString();
    }

    // Listar objetos con prefijo
    public List<String> listar(String prefix) {
        ListObjectsV2Request request = ListObjectsV2Request.builder()
            .bucket(bucketName)
            .prefix(prefix)
            .build();

        return s3Client.listObjectsV2(request).contents().stream()
            .map(S3Object::key)
            .toList();
    }

    // Eliminar archivo
    public void delete(String key) {
        s3Client.deleteObject(DeleteObjectRequest.builder()
            .bucket(bucketName)
            .key(key)
            .build());
    }
}
```

### SQS - Colas de Mensajes

```java
@Service
public class SqsService {

    private final SqsClient sqsClient;
    private final String queueUrl;

    public SqsService(@Value("${aws.sqs.queue-url}") String queueUrl) {
        this.queueUrl = queueUrl;
        this.sqsClient = SqsClient.builder()
            .region(Region.US_EAST_1)
            .build();
    }

    // Enviar mensaje
    public String enviar(String mensaje) {
        SendMessageRequest request = SendMessageRequest.builder()
            .queueUrl(queueUrl)
            .messageBody(mensaje)
            .delaySeconds(0)
            .messageAttributes(Map.of(
                "TipoEvento", MessageAttributeValue.builder()
                    .dataType("String")
                    .stringValue("PEDIDO_CREADO")
                    .build()
            ))
            .build();

        return sqsClient.sendMessage(request).messageId();
    }

    // Recibir mensajes
    public List<Message> recibir(int maxMensajes) {
        ReceiveMessageRequest request = ReceiveMessageRequest.builder()
            .queueUrl(queueUrl)
            .maxNumberOfMessages(maxMensajes)
            .waitTimeSeconds(20)  // Long polling
            .messageAttributeNames("All")
            .build();

        return sqsClient.receiveMessage(request).messages();
    }

    // Eliminar mensaje (despues de procesarlo)
    public void eliminar(String receiptHandle) {
        sqsClient.deleteMessage(DeleteMessageRequest.builder()
            .queueUrl(queueUrl)
            .receiptHandle(receiptHandle)
            .build());
    }
}
```

### AWS Lambda con Spring Cloud Function

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-function-adapter-aws</artifactId>
</dependency>
```

```java
// Funcion Lambda como bean de Spring
@SpringBootApplication
public class LambdaApplication {

    public static void main(String[] args) {
        SpringApplication.run(LambdaApplication.class, args);
    }

    // Funcion que procesa eventos de API Gateway
    @Bean
    public Function<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent> procesarPeticion() {
        return request -> {
            String body = request.getBody();
            String path = request.getPath();

            APIGatewayProxyResponseEvent response = new APIGatewayProxyResponseEvent();
            response.setStatusCode(200);
            response.setHeaders(Map.of("Content-Type", "application/json"));
            response.setBody("{\"mensaje\": \"Procesado desde Lambda\", \"path\": \"" + path + "\"}");

            return response;
        };
    }

    // Funcion que procesa eventos de SQS
    @Bean
    public Consumer<SQSEvent> procesarMensajeSqs() {
        return sqsEvent -> {
            for (SQSEvent.SQSMessage message : sqsEvent.getRecords()) {
                System.out.println("Procesando mensaje SQS: " + message.getBody());
                // Logica de negocio
            }
        };
    }
}
```

### Deploy con Elastic Beanstalk

```yaml
# .elasticbeanstalk/config.yml
branch-defaults:
  main:
    environment: mi-app-prod
    group_suffix: null
global:
  application_name: mi-aplicacion-java
  default_platform: Corretto 21
  default_region: us-east-1
  workspace_type: Application
```

```bash
# Comandos de despliegue
eb init mi-aplicacion-java --platform "Corretto 21" --region us-east-1
eb create mi-app-prod --instance_type t3.medium
eb deploy
eb status
eb logs
```

### Deploy con ECS (Elastic Container Service)

```json
// task-definition.json
{
  "family": "mi-servicio",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "mi-servicio",
      "image": "123456789.dkr.ecr.us-east-1.amazonaws.com/mi-servicio:latest",
      "portMappings": [
        {
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ],
      "environment": [
        {"name": "SPRING_PROFILES_ACTIVE", "value": "prod"},
        {"name": "SERVER_PORT", "value": "8080"}
      ],
      "secrets": [
        {
          "name": "DATABASE_URL",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789:secret:db-url"
        }
      ],
      "healthCheck": {
        "command": ["CMD-SHELL", "curl -f http://localhost:8080/actuator/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      },
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/mi-servicio",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

### Terraform para AWS

```hcl
# main.tf - Infraestructura como codigo
provider "aws" {
  region = "us-east-1"
}

# Base de datos RDS PostgreSQL
resource "aws_db_instance" "postgres" {
  identifier           = "mi-servicio-db"
  engine               = "postgres"
  engine_version       = "16.1"
  instance_class       = "db.t3.medium"
  allocated_storage    = 20
  db_name              = "midb"
  username             = "admin"
  password             = var.db_password
  skip_final_snapshot  = true

  vpc_security_group_ids = [aws_security_group.db_sg.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name

  tags = {
    Environment = "production"
    Application = "mi-servicio"
  }
}

# Cluster ECS
resource "aws_ecs_cluster" "main" {
  name = "mi-cluster"

  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

# Servicio ECS
resource "aws_ecs_service" "mi_servicio" {
  name            = "mi-servicio"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.mi_servicio.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets         = aws_subnet.private[*].id
    security_groups = [aws_security_group.ecs_sg.id]
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.mi_servicio.arn
    container_name   = "mi-servicio"
    container_port   = 8080
  }
}
```

---

## Microsoft Azure

### Azure SDK para Java

```xml
<!-- pom.xml: BOM de Azure SDK -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.azure</groupId>
            <artifactId>azure-sdk-bom</artifactId>
            <version>1.2.20</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>com.azure</groupId>
        <artifactId>azure-storage-blob</artifactId>
    </dependency>
    <dependency>
        <groupId>com.azure</groupId>
        <artifactId>azure-identity</artifactId>
    </dependency>
    <dependency>
        <groupId>com.azure.spring</groupId>
        <artifactId>spring-cloud-azure-starter</artifactId>
        <version>5.10.0</version>
    </dependency>
</dependencies>
```

### Azure Blob Storage

```java
@Service
public class AzureBlobService {

    private final BlobServiceClient blobServiceClient;
    private final String containerName;

    public AzureBlobService(
            @Value("${azure.storage.connection-string}") String connectionString,
            @Value("${azure.storage.container}") String containerName) {
        this.containerName = containerName;
        this.blobServiceClient = new BlobServiceClientBuilder()
            .connectionString(connectionString)
            .buildClient();
    }

    public String upload(String blobName, byte[] data, String contentType) {
        BlobContainerClient container = blobServiceClient.getBlobContainerClient(containerName);

        if (!container.exists()) {
            container.create();
        }

        BlobClient blobClient = container.getBlobClient(blobName);
        blobClient.upload(BinaryData.fromBytes(data), true);

        BlobHttpHeaders headers = new BlobHttpHeaders().setContentType(contentType);
        blobClient.setHttpHeaders(headers);

        return blobClient.getBlobUrl();
    }

    public byte[] download(String blobName) {
        BlobContainerClient container = blobServiceClient.getBlobContainerClient(containerName);
        BlobClient blobClient = container.getBlobClient(blobName);
        return blobClient.downloadContent().toBytes();
    }
}
```

### Deploy en Azure App Service

```bash
# Usando Azure CLI
az login

# Crear grupo de recursos
az group create --name mi-rg --location eastus

# Crear App Service Plan
az appservice plan create \
  --name mi-plan \
  --resource-group mi-rg \
  --sku B1 \
  --is-linux

# Crear Web App
az webapp create \
  --name mi-servicio-java \
  --resource-group mi-rg \
  --plan mi-plan \
  --runtime "JAVA:21-java21"

# Configurar variables de entorno
az webapp config appsettings set \
  --name mi-servicio-java \
  --resource-group mi-rg \
  --settings \
    SPRING_PROFILES_ACTIVE=prod \
    DATABASE_URL="jdbc:postgresql://mi-db.postgres.database.azure.com:5432/mydb"

# Deploy del JAR
az webapp deploy \
  --name mi-servicio-java \
  --resource-group mi-rg \
  --src-path target/app.jar \
  --type jar
```

### Azure Container Apps

```bash
# Crear Container App
az containerapp create \
  --name mi-servicio \
  --resource-group mi-rg \
  --environment mi-entorno \
  --image miregistro.azurecr.io/mi-servicio:latest \
  --target-port 8080 \
  --ingress external \
  --min-replicas 1 \
  --max-replicas 10 \
  --cpu 0.5 \
  --memory 1.0Gi \
  --env-vars \
    SPRING_PROFILES_ACTIVE=prod \
    DATABASE_URL=secretref:db-url

# Configurar auto-scaling
az containerapp update \
  --name mi-servicio \
  --resource-group mi-rg \
  --scale-rule-name http-rule \
  --scale-rule-type http \
  --scale-rule-http-concurrency 50
```

### Plugin Maven para Azure

```xml
<!-- pom.xml -->
<plugin>
    <groupId>com.microsoft.azure</groupId>
    <artifactId>azure-webapp-maven-plugin</artifactId>
    <version>2.13.0</version>
    <configuration>
        <subscriptionId>${AZURE_SUBSCRIPTION_ID}</subscriptionId>
        <resourceGroup>mi-rg</resourceGroup>
        <appName>mi-servicio-java</appName>
        <region>eastus</region>
        <pricingTier>B1</pricingTier>
        <runtime>
            <os>Linux</os>
            <javaVersion>Java 21</javaVersion>
            <webContainer>Java SE</webContainer>
        </runtime>
        <deployment>
            <resources>
                <resource>
                    <directory>${project.basedir}/target</directory>
                    <includes>
                        <include>*.jar</include>
                    </includes>
                </resource>
            </resources>
        </deployment>
    </configuration>
</plugin>
```

```bash
mvn azure-webapp:deploy
```

---

## Google Cloud Platform (GCP)

### Google Cloud SDK para Java

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.google.cloud</groupId>
            <artifactId>libraries-bom</artifactId>
            <version>26.32.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>google-cloud-storage</artifactId>
    </dependency>
    <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>google-cloud-pubsub</artifactId>
    </dependency>
</dependencies>
```

### Google Cloud Storage

```java
@Service
public class GcsService {

    private final Storage storage;
    private final String bucketName;

    public GcsService(@Value("${gcp.storage.bucket}") String bucketName) {
        this.bucketName = bucketName;
        this.storage = StorageOptions.getDefaultInstance().getService();
    }

    public String upload(String objectName, byte[] data, String contentType) {
        BlobId blobId = BlobId.of(bucketName, objectName);
        BlobInfo blobInfo = BlobInfo.newBuilder(blobId)
            .setContentType(contentType)
            .build();

        storage.create(blobInfo, data);
        return String.format("gs://%s/%s", bucketName, objectName);
    }

    public byte[] download(String objectName) {
        return storage.readAllBytes(bucketName, objectName);
    }

    public URL generarUrlFirmada(String objectName, long duracionMinutos) {
        BlobInfo blobInfo = BlobInfo.newBuilder(BlobId.of(bucketName, objectName)).build();
        return storage.signUrl(
            blobInfo,
            duracionMinutos, TimeUnit.MINUTES,
            Storage.SignUrlOption.withV4Signature()
        );
    }
}
```

### Deploy en Cloud Run

Cloud Run ejecuta contenedores Docker sin gestionar infraestructura.

```bash
# Construir y subir imagen a Google Container Registry
gcloud builds submit --tag gcr.io/mi-proyecto/mi-servicio:latest

# Desplegar en Cloud Run
gcloud run deploy mi-servicio \
  --image gcr.io/mi-proyecto/mi-servicio:latest \
  --platform managed \
  --region us-central1 \
  --port 8080 \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 0 \
  --max-instances 10 \
  --set-env-vars "SPRING_PROFILES_ACTIVE=prod" \
  --set-secrets "DATABASE_URL=db-url:latest" \
  --allow-unauthenticated

# Ver logs
gcloud run services logs read mi-servicio --region us-central1
```

### Deploy en GKE (Google Kubernetes Engine)

```bash
# Crear cluster GKE
gcloud container clusters create mi-cluster \
  --zone us-central1-a \
  --num-nodes 3 \
  --machine-type e2-medium \
  --enable-autoscaling \
  --min-nodes 1 \
  --max-nodes 10

# Obtener credenciales
gcloud container clusters get-credentials mi-cluster --zone us-central1-a

# Aplicar manifiestos de Kubernetes
kubectl apply -f k8s/
```

### App Engine

```yaml
# app.yaml
runtime: java21
instance_class: F2

env_variables:
  SPRING_PROFILES_ACTIVE: "prod"

automatic_scaling:
  min_instances: 1
  max_instances: 10
  target_cpu_utilization: 0.7
  target_throughput_utilization: 0.6

resources:
  cpu: 1
  memory_gb: 1.0
  disk_size_gb: 10
```

```bash
# Deploy en App Engine
gcloud app deploy
gcloud app browse
gcloud app logs tail
```

---

## Comparativa de Servicios

### Servicios Equivalentes

| Categoria | AWS | Azure | GCP |
|-----------|-----|-------|-----|
| **VMs** | EC2 | Virtual Machines | Compute Engine |
| **Contenedores** | ECS, EKS | AKS, Container Apps | GKE, Cloud Run |
| **Serverless** | Lambda | Functions | Cloud Functions |
| **PaaS** | Elastic Beanstalk | App Service | App Engine |
| **BD Relacional** | RDS | Azure SQL, PostgreSQL | Cloud SQL |
| **BD NoSQL** | DynamoDB | Cosmos DB | Firestore, Bigtable |
| **Cache** | ElastiCache | Azure Cache for Redis | Memorystore |
| **Object Storage** | S3 | Blob Storage | Cloud Storage |
| **Mensajeria** | SQS, SNS | Service Bus | Pub/Sub |
| **Streaming** | Kinesis, MSK | Event Hubs | Dataflow |
| **Secrets** | Secrets Manager | Key Vault | Secret Manager |
| **CDN** | CloudFront | Azure CDN | Cloud CDN |
| **DNS** | Route 53 | Azure DNS | Cloud DNS |
| **Monitoring** | CloudWatch | Azure Monitor | Cloud Monitoring |
| **CI/CD** | CodePipeline | Azure DevOps | Cloud Build |
| **Container Registry** | ECR | ACR | GCR / Artifact Registry |

### Comparativa de Costos (Orientativa)

| Servicio | AWS | Azure | GCP |
|----------|-----|-------|-----|
| VM pequena (2vCPU, 4GB) | ~$30/mes | ~$30/mes | ~$25/mes |
| Kubernetes (3 nodos) | ~$200/mes | ~$200/mes | ~$180/mes |
| BD PostgreSQL (basica) | ~$15/mes | ~$15/mes | ~$12/mes |
| Serverless (1M invocaciones) | ~$0.20 | ~$0.20 | ~$0.40 |

---

## Multi-Cloud y Cloud Agnostic

### Abstraccion con Interfaces

```java
// Interfaz cloud-agnostic para almacenamiento
public interface CloudStorageService {
    String upload(String key, byte[] data, String contentType);
    byte[] download(String key);
    void delete(String key);
    String generarUrlTemporal(String key, Duration duracion);
}

// Implementaciones por proveedor
@Service
@ConditionalOnProperty(name = "cloud.provider", havingValue = "aws")
public class AwsStorageService implements CloudStorageService { /* ... */ }

@Service
@ConditionalOnProperty(name = "cloud.provider", havingValue = "azure")
public class AzureStorageService implements CloudStorageService { /* ... */ }

@Service
@ConditionalOnProperty(name = "cloud.provider", havingValue = "gcp")
public class GcpStorageService implements CloudStorageService { /* ... */ }
```

```yaml
# application.yml
cloud:
  provider: ${CLOUD_PROVIDER:aws}  # Cambiar por variable de entorno
```

### Herramientas Multi-Cloud

| Herramienta | Proposito |
|-------------|-----------|
| **Terraform** | IaC para cualquier proveedor |
| **Pulumi** | IaC con lenguajes de programacion (Java incluido) |
| **Docker + K8s** | Portabilidad de contenedores entre nubes |
| **Spring Cloud** | Abstraccion de servicios cloud |
| **Testcontainers** | Tests identicos independientes del proveedor |

---

## Ejercicios

### Ejercicio 1: Deploy en AWS
1. Crear una aplicacion Spring Boot con endpoint REST.
2. Dockerizar la aplicacion.
3. Crear un repositorio ECR y subir la imagen.
4. Desplegar en ECS Fargate con un ALB.
5. Configurar secrets con AWS Secrets Manager.

### Ejercicio 2: Deploy en Azure
1. Tomar la misma aplicacion del Ejercicio 1.
2. Desplegar en Azure App Service usando el plugin Maven.
3. Configurar una base de datos Azure PostgreSQL.
4. Configurar CI/CD con Azure DevOps o GitHub Actions.

### Ejercicio 3: Arquitectura Multi-Cloud
1. Crear interfaces de abstraccion para storage y mensajeria.
2. Implementar las interfaces para AWS y GCP.
3. Usar `@ConditionalOnProperty` para seleccionar la implementacion.
4. Verificar que la aplicacion funciona en ambos proveedores sin cambiar codigo.

---

## FAQ

### Que proveedor cloud elegir?
- **AWS**: Mayor cuota de mercado, mas servicios, mayor comunidad. Ideal si no tienes preferencia.
- **Azure**: Si ya usas Microsoft (Active Directory, .NET, Office 365). Buena integracion con ecosistema Microsoft.
- **GCP**: Si necesitas Big Data, ML/AI, o prefieres Kubernetes nativo (GKE es el mejor managed K8s). Mejor experiencia de usuario.

### Serverless o contenedores?
- **Serverless** (Lambda/Functions): Poco trafico, eventos esporadicos, funciones simples. Cuidado con cold starts en Java (usar GraalVM Native).
- **Contenedores** (ECS/Cloud Run/ACA): Trafico constante, aplicaciones complejas, control sobre recursos.

### Como manejar secrets en la nube?
Nunca usar variables de entorno en texto plano para secrets. Usar:
1. **AWS Secrets Manager** / **Azure Key Vault** / **GCP Secret Manager**
2. Inyectar en runtime via el SDK del proveedor o integraciones nativas de Kubernetes
3. Spring Cloud Azure / AWS tiene auto-configuracion para leer secrets

### Cuanto cuesta desplegar una aplicacion Java en la nube?
Para una aplicacion pequena (1 servicio + BD + storage):
- **Minimo viable**: $15-30/mes (VM pequena o contenedor + BD basica)
- **Produccion basica**: $100-300/mes (multi-AZ, auto-scaling, monitoring)
- **Produccion enterprise**: $500+/mes (HA, DR, WAF, multi-region)
- **Free tier**: AWS, Azure y GCP ofrecen capa gratuita para experimentar
