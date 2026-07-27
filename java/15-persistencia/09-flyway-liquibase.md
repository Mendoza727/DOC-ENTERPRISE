# 09 - Migraciones con Flyway y Liquibase

## ¿Qué son las Migraciones de Base de Datos?

Las **migraciones** son scripts versionados que modifican el esquema de la base de datos de
forma incremental y controlada. Funcionan como un "control de versiones" para la estructura
de la base de datos.

---

## ¿Por Qué No Usar ddl-auto?

| Aspecto               | `ddl-auto: update`         | Migraciones (Flyway)          |
|-----------------------|----------------------------|-------------------------------|
| Control               | Automático (Hibernate)     | Manual y explícito            |
| Reproducibilidad      | No garantizada             | Determinista                  |
| Eliminación de columnas | No las elimina            | Controlado                    |
| Datos iniciales       | No soporta                 | Soporta INSERT                |
| Rollback              | No                         | Sí (Flyway Teams / Liquibase) |
| Producción            | **NUNCA usar**             | **Siempre usar**              |
| Equipo                | Conflictos                 | Versionado y trazable         |

---

## Flyway

### Arquitectura

```mermaid
graph LR
    A[Spring Boot<br/>al iniciar] --> B[Flyway]
    B --> C{Leer tabla<br/>flyway_schema_history}
    C -->|Versiones pendientes| D["Ejecutar scripts<br/>V2__xxx.sql, V3__xxx.sql"]
    C -->|Todo al día| E[Continuar inicio]
    D --> F[(Base de Datos)]

    style B fill:#e8f5e9
    style F fill:#e1f5fe
```

### Dependencia

```xml
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>

<!-- Para PostgreSQL 10+ -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

### Configuración

```yaml
# application.yml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration          # Carpeta de scripts
    baseline-on-migrate: true                  # Crear baseline si la BD ya existe
    baseline-version: 0                        # Versión del baseline
    validate-on-migrate: true                  # Validar checksums
    out-of-order: false                        # No permitir migraciones fuera de orden
    table: flyway_schema_history               # Nombre de la tabla de historial
    clean-disabled: true                       # Deshabilitar clean en producción

  jpa:
    hibernate:
      ddl-auto: validate                       # Flyway gestiona el esquema
```

### Convención de Nombres

```
src/main/resources/db/migration/
├── V1__crear_tabla_usuarios.sql
├── V2__crear_tabla_productos.sql
├── V3__crear_tabla_categorias.sql
├── V4__agregar_columna_email_usuarios.sql
├── V5__crear_indices.sql
├── V6__datos_iniciales.sql
├── R__vista_reporte_ventas.sql              (Repeatable)
```

| Prefijo | Tipo          | Descripción                                    |
|---------|---------------|------------------------------------------------|
| `V`     | Versioned     | Se ejecuta una sola vez, en orden               |
| `R`     | Repeatable    | Se re-ejecuta si cambia su contenido (checksum) |

**Formato:** `V{version}__{descripcion}.sql`
- `V` + número de versión (1, 2, 2.1, etc.)
- Doble guion bajo `__` como separador
- Descripción con guiones bajos

---

### Scripts de Migración de Ejemplo

```sql
-- V1__crear_tabla_usuarios.sql
-- Crear la tabla principal de usuarios

CREATE TABLE usuarios (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    activo BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    version INTEGER NOT NULL DEFAULT 0
);

-- Índice para búsquedas por email
CREATE INDEX idx_usuarios_email ON usuarios(email);

-- Tabla de roles de usuario
CREATE TABLE usuario_roles (
    usuario_id BIGINT NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
    rol VARCHAR(50) NOT NULL,
    PRIMARY KEY (usuario_id, rol)
);
```

```sql
-- V2__crear_tabla_categorias_y_productos.sql
-- Crear tablas de categorías y productos

CREATE TABLE categorias (
    id BIGSERIAL PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    descripcion TEXT,
    activo BOOLEAN NOT NULL DEFAULT true,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE productos (
    id BIGSERIAL PRIMARY KEY,
    nombre VARCHAR(200) NOT NULL,
    descripcion TEXT,
    precio DECIMAL(10, 2) NOT NULL CHECK (precio >= 0),
    stock INTEGER NOT NULL DEFAULT 0 CHECK (stock >= 0),
    sku VARCHAR(50) UNIQUE,
    activo BOOLEAN NOT NULL DEFAULT true,
    categoria_id BIGINT NOT NULL REFERENCES categorias(id),
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    version INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_productos_categoria ON productos(categoria_id);
CREATE INDEX idx_productos_sku ON productos(sku);
CREATE INDEX idx_productos_nombre ON productos(nombre);
```

```sql
-- V3__datos_iniciales.sql
-- Insertar datos semilla para desarrollo y producción

INSERT INTO categorias (nombre, descripcion) VALUES
    ('Electrónica', 'Dispositivos electrónicos y gadgets'),
    ('Libros', 'Libros físicos y digitales'),
    ('Ropa', 'Vestimenta y accesorios');

INSERT INTO usuarios (email, password, nombre) VALUES
    ('admin@miapp.com', '$2a$12$LJ3m4ys1N3kzGgTYREI78OQHPsWwjITaExrBGqchBPM0VfxWpt48K', 'Admin');

INSERT INTO usuario_roles (usuario_id, rol) VALUES
    (1, 'ROLE_ADMIN'),
    (1, 'ROLE_USER');
```

```sql
-- V4__agregar_campo_imagen_productos.sql
-- Agregar columna de imagen a productos

ALTER TABLE productos ADD COLUMN imagen_url VARCHAR(500);
```

---

### Tabla flyway_schema_history

Flyway registra cada migración ejecutada:

| installed_rank | version | description                     | type | script                              | checksum    | success |
|----------------|---------|---------------------------------|------|-------------------------------------|-------------|---------|
| 1              | 1       | crear tabla usuarios            | SQL  | V1__crear_tabla_usuarios.sql        | -1234567890 | true    |
| 2              | 2       | crear tabla categorias y productos | SQL  | V2__crear_tabla_categorias...sql | 987654321   | true    |
| 3              | 3       | datos iniciales                 | SQL  | V3__datos_iniciales.sql             | 123456789   | true    |

---

## Liquibase

### Diferencias con Flyway

| Aspecto              | Flyway                    | Liquibase                     |
|----------------------|---------------------------|-------------------------------|
| Formato de scripts   | SQL puro                  | XML, YAML, JSON o SQL         |
| Rollback             | Solo en versión de pago   | Incluido (gratuito)           |
| Generación de diff   | No                        | Sí (comparar BD)              |
| Complejidad          | Simple                    | Más complejo                  |
| Comunidad            | Muy popular               | Muy popular                   |
| Recomendado          | Proyectos nuevos          | Proyectos enterprise          |

### Dependencia

```xml
<dependency>
    <groupId>org.liquibase</groupId>
    <artifactId>liquibase-core</artifactId>
</dependency>
```

### Configuración

```yaml
spring:
  liquibase:
    enabled: true
    change-log: classpath:db/changelog/db.changelog-master.yaml
```

### Changelog con YAML

```yaml
# db/changelog/db.changelog-master.yaml
# Archivo maestro que incluye todos los changelogs

databaseChangeLog:
  - includeAll:
      path: db/changelog/changes/
```

```yaml
# db/changelog/changes/001-crear-usuarios.yaml

databaseChangeLog:
  - changeSet:
      id: 001-crear-tabla-usuarios
      author: equipo-dev
      changes:
        - createTable:
            tableName: usuarios
            columns:
              - column:
                  name: id
                  type: BIGINT
                  autoIncrement: true
                  constraints:
                    primaryKey: true
                    nullable: false
              - column:
                  name: email
                  type: VARCHAR(255)
                  constraints:
                    nullable: false
                    unique: true
              - column:
                  name: password
                  type: VARCHAR(255)
                  constraints:
                    nullable: false
              - column:
                  name: nombre
                  type: VARCHAR(100)
              - column:
                  name: activo
                  type: BOOLEAN
                  defaultValueBoolean: true
              - column:
                  name: created_at
                  type: TIMESTAMP
                  defaultValueComputed: CURRENT_TIMESTAMP

        - createIndex:
            tableName: usuarios
            indexName: idx_usuarios_email
            columns:
              - column:
                  name: email

      rollback:
        - dropTable:
            tableName: usuarios
```

---

## Flujo de Trabajo con Migraciones

```mermaid
graph TD
    A[Desarrollador] -->|1. Crear script| B[V5__nueva_feature.sql]
    B -->|2. Commit| C[Git Repository]
    C -->|3. CI/CD| D[Build & Test]
    D -->|4. Deploy| E[Spring Boot inicia]
    E -->|5. Flyway ejecuta| F[Migración V5]
    F -->|6. Actualizar| G[(Base de Datos)]

    style A fill:#e1f5fe
    style F fill:#e8f5e9
    style G fill:#fff3e0
```

### Reglas de Oro

1. **Nunca modificar** una migración ya ejecutada en producción
2. **Nunca eliminar** una migración del historial
3. **Siempre agregar** nuevas migraciones para cambios
4. **Probar migraciones** en un entorno similar a producción antes de desplegar
5. **Scripts idempotentes** cuando sea posible (IF NOT EXISTS)

---

## Migraciones Basadas en Java (Flyway)

```java
// V7__migrar_datos_legacy.java
// Migración programática para transformaciones complejas de datos

import org.flywaydb.core.api.migration.BaseJavaMigration;
import org.flywaydb.core.api.migration.Context;
import java.sql.*;

public class V7__migrar_datos_legacy extends BaseJavaMigration {

    @Override
    public void migrate(Context context) throws Exception {
        try (Statement stmt = context.getConnection().createStatement()) {
            // Transformación compleja que no es fácil en SQL puro
            ResultSet rs = stmt.executeQuery(
                    "SELECT id, nombre_completo FROM usuarios_legacy"
            );

            PreparedStatement insert = context.getConnection().prepareStatement(
                    "INSERT INTO usuarios (nombre, email, password) VALUES (?, ?, ?)"
            );

            while (rs.next()) {
                String nombreCompleto = rs.getString("nombre_completo");
                String email = generarEmail(nombreCompleto);

                insert.setString(1, nombreCompleto);
                insert.setString(2, email);
                insert.setString(3, "$2a$12$default_hash_temporal");
                insert.addBatch();
            }

            insert.executeBatch();
        }
    }

    private String generarEmail(String nombre) {
        return nombre.toLowerCase()
                .replace(" ", ".")
                .replaceAll("[^a-z.]", "") + "@miapp.com";
    }
}
```

---

## Resumen

```mermaid
graph TD
    A{¿Qué herramienta?}
    A -->|Simple, SQL puro| B[Flyway]
    A -->|Rollback gratis, enterprise| C[Liquibase]

    B --> D["V1__create.sql<br/>V2__alter.sql<br/>V3__data.sql"]
    C --> E["changelog.yaml<br/>changeSet con rollback"]

    D --> F["ddl-auto: validate"]
    E --> F

    style A fill:#fff3e0
    style B fill:#e8f5e9
    style C fill:#e1f5fe
```

| Recomendación          | Herramienta   | Razón                                    |
|-----------------------|---------------|------------------------------------------|
| Proyectos nuevos      | Flyway        | Simple, SQL puro, fácil de aprender       |
| Proyectos enterprise  | Liquibase     | Rollback, diff, formatos múltiples        |
| Desarrollo local      | H2 + create-drop | Rápido para prototipos                |
| Producción            | Flyway/Liquibase + validate | Control total del esquema      |

---

> **Siguiente:** [10 - MongoDB y Redis](./10-mongodb-redis.md)
