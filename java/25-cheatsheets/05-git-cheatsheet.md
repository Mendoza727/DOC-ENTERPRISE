# Git Cheatsheet

## Configuracion Inicial

```bash
# Identidad
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"

# Editor
git config --global core.editor "code --wait"  # VS Code
git config --global core.editor "vim"           # Vim

# Alias utiles
git config --global alias.st "status -sb"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.unstage "reset HEAD --"

# Configuracion recomendada
git config --global pull.rebase true             # Rebase en pull
git config --global init.defaultBranch main      # Branch principal
git config --global core.autocrlf input          # Line endings (Linux/Mac)
git config --global core.autocrlf true           # Line endings (Windows)
```

## Flujo Basico

```mermaid
graph LR
    WD[Working Dir] -->|git add| SA[Staging Area]
    SA -->|git commit| LR[Local Repo]
    LR -->|git push| RR[Remote Repo]
    RR -->|git pull| WD

    style WD fill:#f44336,color:#fff
    style SA fill:#FF9800,color:#fff
    style LR fill:#4CAF50,color:#fff
    style RR fill:#2196F3,color:#fff
```

## Comandos por Categoria

### Crear / Clonar

```bash
git init                          # Inicializar repo
git clone <url>                   # Clonar repo
git clone <url> -b develop        # Clonar rama especifica
git clone <url> --depth 1         # Clonar solo ultimo commit (rapido)
```

### Estado e Informacion

```bash
git status                        # Estado actual
git status -sb                    # Estado corto
git log                           # Historial
git log --oneline --graph --all   # Historial visual
git log --author="Juan"           # Filtrar por autor
git log --since="2024-01-01"      # Filtrar por fecha
git log -p archivo.java           # Historial de un archivo
git diff                          # Cambios no staged
git diff --staged                 # Cambios staged
git diff main..feature            # Diferencia entre ramas
git blame archivo.java            # Quien cambio cada linea
git show <commit>                 # Detalles de un commit
```

### Agregar y Confirmar

```bash
git add archivo.java              # Agregar archivo
git add .                         # Agregar todo
git add -p                        # Agregar interactivo (por hunks)
git commit -m "mensaje"           # Commit
git commit -am "mensaje"          # Add + commit (solo tracked files)
git commit --amend                # Modificar ultimo commit
git commit --amend --no-edit      # Modificar sin cambiar mensaje
```

### Ramas

```bash
git branch                        # Listar ramas locales
git branch -a                     # Listar todas (incluye remotas)
git branch feature/nueva          # Crear rama
git checkout feature/nueva        # Cambiar a rama
git checkout -b feature/nueva     # Crear y cambiar
git switch feature/nueva          # Cambiar (Git 2.23+)
git switch -c feature/nueva       # Crear y cambiar (Git 2.23+)
git branch -d feature/vieja       # Eliminar rama (merged)
git branch -D feature/vieja       # Eliminar rama (forzado)
git branch -m nuevo-nombre        # Renombrar rama actual
```

### Merge y Rebase

```bash
# Merge
git merge feature/branch          # Merge en rama actual
git merge --no-ff feature/branch  # Merge con commit de merge
git merge --abort                 # Abortar merge con conflictos

# Rebase
git rebase main                   # Rebasar sobre main
git rebase -i HEAD~3              # Rebase interactivo (ultimos 3)
git rebase --abort                # Abortar rebase
git rebase --continue             # Continuar despues de resolver

# Rebase interactivo opciones:
# pick   = usar commit
# squash = combinar con anterior
# reword = cambiar mensaje
# drop   = eliminar commit
# edit   = pausar para editar
```

### Remoto

```bash
git remote -v                     # Listar remotos
git remote add origin <url>       # Agregar remoto
git fetch                         # Descargar cambios (sin merge)
git pull                          # Descargar + merge
git pull --rebase                 # Descargar + rebase
git push                          # Subir cambios
git push -u origin feature/nueva  # Subir rama nueva
git push origin --delete rama     # Eliminar rama remota
git push --force-with-lease       # Force push seguro
```

### Stash

```bash
git stash                         # Guardar cambios
git stash push -m "descripcion"   # Guardar con nombre
git stash list                    # Listar stashes
git stash pop                     # Aplicar y eliminar
git stash apply                   # Aplicar sin eliminar
git stash drop stash@{0}          # Eliminar stash
git stash clear                   # Eliminar todos
git stash show -p stash@{0}       # Ver contenido de un stash
```

### Deshacer Cambios

```bash
# Working directory
git checkout -- archivo.java      # Descartar cambios en archivo
git restore archivo.java          # Descartar cambios (Git 2.23+)
git clean -fd                     # Eliminar archivos no rastreados

# Staging area
git reset HEAD archivo.java       # Quitar del staging
git restore --staged archivo.java # Quitar del staging (Git 2.23+)

# Commits
git reset --soft HEAD~1           # Deshacer commit, mantener cambios staged
git reset --mixed HEAD~1          # Deshacer commit, mantener cambios unstaged
git reset --hard HEAD~1           # Deshacer commit Y cambios (peligroso)
git revert <commit>               # Crear commit inverso (seguro)
```

### Tags

```bash
git tag                           # Listar tags
git tag v1.0                      # Tag ligero
git tag -a v1.0 -m "Release 1.0" # Tag anotado (recomendado)
git tag -a v1.0 <commit>         # Tag en commit especifico
git push origin v1.0              # Subir tag
git push origin --tags            # Subir todos los tags
git tag -d v1.0                   # Eliminar tag local
git push origin :refs/tags/v1.0   # Eliminar tag remoto
```

### Avanzado

```bash
# Cherry-pick
git cherry-pick <commit>          # Aplicar commit especifico

# Bisect (encontrar commit con bug)
git bisect start
git bisect bad                    # Actual tiene bug
git bisect good <commit>          # Este estaba bien
git bisect reset                  # Terminar bisect

# Reflog (recuperar trabajo perdido)
git reflog                        # Historial de HEAD
git checkout HEAD@{5}             # Ir a estado anterior

# Worktree
git worktree add ../hotfix hotfix/branch  # Directorio paralelo
git worktree list                          # Listar worktrees
git worktree remove ../hotfix              # Eliminar

# Submodules
git submodule add <url> path      # Agregar submodulo
git submodule update --init       # Inicializar submodulos
git submodule update --remote     # Actualizar submodulos
```

## Conventional Commits

```bash
# Formato: <tipo>(<scope>): <descripcion>

feat(auth):     agregar login con OAuth2      # Nueva feature
fix(pedidos):   corregir calculo de IVA        # Bug fix
docs(api):      actualizar documentacion       # Documentacion
refactor(db):   extraer repositorio base       # Refactoring
test(service):  agregar tests de PedidoService # Tests
chore(deps):    actualizar Spring Boot 3.3     # Mantenimiento
perf(queries):  agregar indice en pedidos      # Performance
ci(pipeline):   agregar analisis SonarQube     # CI/CD
style:          aplicar formato Checkstyle     # Formato
```

## Resolucion de Conflictos

```bash
# 1. Ver archivos con conflicto
git status

# 2. En el archivo:
<<<<<<< HEAD
// Version actual
=======
// Version entrante
>>>>>>> feature/branch

# 3. Resolver manualmente o con herramienta
git mergetool

# 4. Marcar como resuelto y continuar
git add archivo-resuelto.java
git commit    # o git rebase --continue
```

## Tabla de Referencia Rapida

| Quiero... | Comando |
|-----------|---------|
| Ver que cambie | `git diff` |
| Ver historial bonito | `git log --oneline --graph --all` |
| Crear rama y moverme | `git switch -c feature/nueva` |
| Guardar cambios temporalmente | `git stash push -m "wip"` |
| Deshacer ultimo commit | `git reset --soft HEAD~1` |
| Descartar todos los cambios | `git checkout -- .` |
| Ver quien cambio una linea | `git blame archivo.java` |
| Encontrar commit con bug | `git bisect start` |
| Recuperar algo perdido | `git reflog` |
| Actualizar mi rama con main | `git rebase main` |

---

> **Referencia**: [Pro Git Book](https://git-scm.com/book/es/v2) | [Git Reference](https://git-scm.com/docs)
