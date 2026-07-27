# 02 - Git Workflows y Estrategias de Branching

## Explicacion Teorica

**Git** es el sistema de control de versiones mas utilizado en el mundo. Mas alla de los comandos basicos, los equipos profesionales adoptan **workflows** (flujos de trabajo) que definen como se organizan las ramas, como se integran los cambios y como se gestionan los releases.

Un buen workflow de Git facilita la colaboracion, reduce conflictos, mantiene un historial limpio y se integra con pipelines de CI/CD. La eleccion del workflow depende del tamano del equipo, la frecuencia de releases y la madurez del proceso de desarrollo.

**Conventional Commits** es una especificacion para escribir mensajes de commit estandarizados que facilitan la generacion automatica de changelogs y el versionado semantico.

**Semantic Versioning (SemVer)** es un esquema de versionado que comunica el tipo de cambios en cada release: MAJOR.MINOR.PATCH.

## Comparativa de Workflows

```mermaid
graph TD
    subgraph "GitFlow"
        GF1[main] --> GF2[develop]
        GF2 --> GF3[feature/*]
        GF2 --> GF4[release/*]
        GF1 --> GF5[hotfix/*]
    end

    subgraph "GitHub Flow"
        GHF1[main] --> GHF2[feature-branch]
        GHF2 -->|PR + Review| GHF1
    end

    subgraph "Trunk-Based"
        TB1[main/trunk] --> TB2[short-lived branch]
        TB2 -->|<= 1 dia| TB1
    end

    style GF1 fill:#f44336,color:#fff
    style GHF1 fill:#4CAF50,color:#fff
    style TB1 fill:#2196F3,color:#fff
```

| Estrategia | Complejidad | Tamano Equipo | Frecuencia Deploy | Mejor Para |
|------------|:-----------:|:-------------:|:-----------------:|-----------|
| **GitFlow** | Alta | Grande (10+) | Planificado (quincenal/mensual) | Releases planificados, productos con versiones |
| **GitHub Flow** | Baja | Pequeno-Mediano | Continuo | SaaS, web apps, equipos agiles |
| **GitLab Flow** | Media | Mediano | Multi-ambiente | Multiples ambientes (staging, prod) |
| **Trunk-Based** | Baja | Experto | Continuo (varias veces al dia) | CI/CD maduros, feature flags |

## Cuando Usar / Cuando NO Usar

### Cuando Usar GitFlow

- Productos con versiones claras (v1.0, v2.0)
- Equipos grandes que trabajan en paralelo
- Necesidad de hotfixes en versiones anteriores
- Releases planificados con QA formal

### Cuando NO Usar GitFlow

- Equipos pequenos con deploy continuo
- Aplicaciones SaaS que se despliegan constantemente
- La complejidad de ramas no se justifica

### Cuando Usar Trunk-Based

- El equipo tiene alta madurez en CI/CD
- Feature flags estan implementados
- Deploys multiples veces al dia
- Code review rapido (< 24h)

## GitFlow

```mermaid
gitgraph
    commit id: "Initial"
    branch develop
    checkout develop
    commit id: "Setup proyecto"

    branch feature/login
    checkout feature/login
    commit id: "Login UI"
    commit id: "Login API"
    checkout develop
    merge feature/login id: "Merge login"

    branch release/1.0
    checkout release/1.0
    commit id: "Bump version"
    commit id: "Fix bug release"
    checkout main
    merge release/1.0 id: "v1.0" tag: "v1.0"
    checkout develop
    merge release/1.0

    checkout main
    branch hotfix/security
    commit id: "Fix CVE-2024"
    checkout main
    merge hotfix/security id: "v1.0.1" tag: "v1.0.1"
    checkout develop
    merge hotfix/security
```

## GitHub Flow (Recomendado para la mayoria)

```mermaid
gitgraph
    commit id: "main"
    branch feature/AB-123
    commit id: "Implementar feature"
    commit id: "Agregar tests"
    commit id: "Fix review comments"
    checkout main
    merge feature/AB-123 id: "PR #42 merged"
    commit id: "Deploy automatico"
```

```bash
# Flujo tipico con GitHub Flow
git checkout main
git pull origin main
git checkout -b feature/AB-123-crear-pedidos

# Trabajar en la feature
git add .
git commit -m "feat(pedidos): implementar creacion de pedidos"

# Push y crear PR
git push origin feature/AB-123-crear-pedidos

# Limpiar despues del merge
git checkout main
git pull origin main
git branch -d feature/AB-123-crear-pedidos
```

## Conventional Commits

```bash
# Formato: <tipo>(<scope>): <descripcion>

# Tipos principales
feat(auth):      agregar autenticacion JWT           # Nueva funcionalidad
fix(pedidos):    corregir calculo de total            # Correccion de bug
docs(api):       documentar endpoints REST            # Documentacion
refactor(db):    extraer repositorio generico         # Refactoring
test(service):   agregar tests unitarios              # Tests
chore(deps):     actualizar Spring Boot a 3.3         # Mantenimiento
perf(queries):   optimizar query de busqueda          # Performance
style(format):   aplicar formato Checkstyle           # Formato
ci(pipeline):    agregar stage de sonar               # CI/CD

# Breaking changes
feat(api)!:      cambiar formato de respuesta         # Breaking change
```

### Tipos de Conventional Commits

| Tipo | Descripcion | Afecta SemVer |
|------|-------------|:------------:|
| `feat` | Nueva funcionalidad | MINOR |
| `fix` | Correccion de bug | PATCH |
| `docs` | Solo documentacion | No |
| `style` | Formato, espacios, punto y coma | No |
| `refactor` | Reestructuracion sin cambiar comportamiento | No |
| `test` | Agregar o corregir tests | No |
| `chore` | Mantenimiento, dependencias | No |
| `perf` | Mejora de rendimiento | PATCH |
| `ci` | Cambios en CI/CD | No |
| `!` (sufijo) | Breaking change | MAJOR |

## Semantic Versioning (SemVer)

```
MAJOR.MINOR.PATCH
  |     |     |
  |     |     +--- Correccion de bugs (backward compatible)
  |     +--------- Nueva funcionalidad (backward compatible)
  +--------------- Cambios incompatibles (breaking changes)

Ejemplos:
  1.0.0 -> 1.0.1  (fix: corregir bug)
  1.0.1 -> 1.1.0  (feat: nueva funcionalidad)
  1.1.0 -> 2.0.0  (feat!: breaking change)
```

## Comandos Git Avanzados

### Rebase Interactivo

```bash
# Reescribir los ultimos 3 commits (antes de push)
git rebase -i HEAD~3

# Opciones: pick, squash, reword, drop, edit
# Ejemplo: combinar 3 commits en uno
# pick abc1234 feat: crear entidad Pedido
# squash def5678 feat: agregar servicio Pedido
# squash ghi9012 feat: agregar controller Pedido
```

### Cherry-Pick, Stash, Bisect

```bash
# Cherry-Pick: aplicar un commit de otra rama
git cherry-pick <commit-hash>

# Stash: guardar cambios temporalmente
git stash push -m "WIP: login"
git stash list
git stash pop

# Bisect: encontrar commit que introdujo un bug
git bisect start
git bisect bad          # Commit actual tiene el bug
git bisect good v1.0    # Este tag funcionaba
# Git hace busqueda binaria automaticamente
git bisect reset

# Reflog: recuperar trabajo perdido
git reflog
git checkout -b recovered-branch HEAD@{5}
```

## .gitignore para Proyectos Java

```gitignore
# Compilados
target/
build/
*.class
*.jar
*.war

# IDE
.idea/
*.iml
.vscode/
.settings/

# Spring Boot
application-local.yml
application-local.properties

# Logs
*.log
logs/

# Secrets (NUNCA commitear)
*.env
*.pem
*.key
secrets.yml
```

## Git Hooks para Java

```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Ejecutando verificaciones pre-commit..."

# 1. Verificar formato
mvn checkstyle:check -q
if [ $? -ne 0 ]; then
    echo "ERROR: Checkstyle encontro violaciones."
    exit 1
fi

# 2. Verificar que no hay System.out.println
FOUND=$(grep -rn "System.out.println" src/main/java/ --include="*.java")
if [ -n "$FOUND" ]; then
    echo "ERROR: Se encontraron System.out.println. Usa Logger."
    exit 1
fi

echo "Pre-commit checks pasaron exitosamente."
```

## Ventajas y Desventajas de los Workflows

| Ventajas | Desventajas |
|----------|-------------|
| Historial organizado y trazable | Curva de aprendizaje para el equipo |
| Facilita la colaboracion en equipo | GitFlow es complejo para equipos pequenos |
| Integracion natural con CI/CD | Conflictos de merge en ramas de larga vida |
| Conventional Commits permiten changelogs automaticos | Disciplina requerida para seguir convenciones |
| SemVer comunica claramente el impacto de cambios | SemVer puede ser subjetivo en la clasificacion |

## Errores Comunes

1. **Commitear secrets**: Usar .gitignore y herramientas como git-secrets
2. **Commits gigantes**: Cada commit debe ser un cambio logico atomico
3. **No hacer pull antes de push**: Causa conflictos innecesarios
4. **Force push en ramas compartidas**: Solo en ramas personales
5. **No revisar git diff antes de commit**: Evita commits accidentales
6. **Ramas de larga vida**: Las feature branches deben vivir maximo 2-3 dias
7. **Mensajes de commit sin significado**: "fix", "wip", "asdf"

## Mejores Practicas

1. Usar Conventional Commits para mensajes estandarizados
2. Commits atomicos: un cambio logico por commit
3. Branches con nombres descriptivos (feature/AB-123-descripcion)
4. Rebase antes de merge para historial limpio
5. Code review obligatorio antes de merge a main
6. Tags para cada release
7. Proteger la rama main contra push directo
8. Mantener feature branches cortas (< 3 dias)

## Tabla de Comandos Utiles

| Comando | Descripcion |
|---------|-------------|
| `git log --oneline --graph` | Historial visual |
| `git diff --stat HEAD~3` | Resumen de cambios |
| `git blame archivo.java` | Quien modifico cada linea |
| `git shortlog -sn` | Commits por autor |
| `git tag -a v1.0 -m "Release 1.0"` | Crear tag anotado |
| `git remote prune origin` | Limpiar branches remotos |
| `git log --author="Juan" --since="2024-01-01"` | Filtrar historial |
| `git worktree add ../hotfix hotfix/fix` | Trabajar en dos ramas |

## Checklist de Git

- [ ] Usar Conventional Commits en todos los commits
- [ ] Commits atomicos (un cambio logico por commit)
- [ ] Branches con nombres descriptivos
- [ ] Rebase antes de merge para historial limpio
- [ ] .gitignore configurado para Java/Spring Boot
- [ ] No commitear secrets ni archivos generados
- [ ] Code review obligatorio antes de merge a main
- [ ] Tags para cada release siguiendo SemVer
- [ ] Pre-commit hooks configurados
- [ ] Rama main protegida contra push directo

## Enlaces Oficiales

- [Pro Git Book (Espanol)](https://git-scm.com/book/es/v2)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/)
- [Trunk-Based Development](https://trunkbaseddevelopment.com/)
- [GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow)

## Errores Comunes en Entrevistas

1. **No conocer la diferencia entre merge y rebase**: Merge crea un commit de merge, rebase reescribe el historial
2. **No saber que es GitFlow**: Es el workflow mas conocido aunque no siempre el mas recomendado
3. **Confundir git reset con git revert**: Reset mueve HEAD, revert crea un commit que deshace cambios
4. **No conocer Conventional Commits**: Es el estandar de facto para mensajes de commit
5. **No saber SemVer**: MAJOR.MINOR.PATCH y cuando incrementar cada uno
6. **Decir que siempre se debe usar GitFlow**: Trunk-Based o GitHub Flow son mejores para muchos equipos
7. **No mencionar code review**: Es parte integral de cualquier workflow profesional

---

[← Anterior: Performance](../23-performance/README.md) | [Siguiente: Cheatsheets →](../25-cheatsheets/README.md)
