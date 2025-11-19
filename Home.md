## 🎯 Objetivo de la normativa

El objetivo de esta normativa es establecer un **flujo de trabajo estandarizado de ramas (branches)**, asegurando coherencia, trazabilidad y calidad en la integración continua del proyecto.  

---

## 🌿 Tipos de ramas y su funcionalidad

| Rama | Propósito | Descripción |
|------|-----------|-------------|
| **masterServer** | Rama principal del servidor | Contiene la versión estable del backend. |
| **masterCliente1** | Rama principal del cliente | Contiene la versión estable del frontend. |
| **server-componente-\*** | Desarrollo backend por componente | Implementación modular del servidor. |
| **client-ui-\*** | Desarrollo frontend por componente | Implementación modular del cliente. |
| **develop** | Rama principal de integración | Base del desarrollo activo. Incluye el código validado. |
| **feature-for-next-release** | Funcionalidades planificadas para la próxima versión estable | Características destinadas a la siguiente release. |
| **features-for-future-versions** | Funcionalidades experimentales o a largo plazo | Desarrollos tempranos o ideas futuras. |
| **pre-release-version** | Preparación de versión candidata | Rama destinada a pruebas e integración final antes de producción. |
| **hotfixes** | Correcciones urgentes | Solución de errores críticos detectados en producción. |

---

## ⚙️ Normativa de las branches

| Rama | Uso autorizado | Tipo de integración |
|------|----------------|---------------------|
| **masterServer** | Código estable backend | 🔁 *Merge Commit* desde `release/*` o `hotfix/*` |
| **masterCliente1** | Código estable frontend | 🔁 *Merge Commit* desde `release/*` o `hotfix/*` |
| **server-componente-\*** | Desarrollo por componente del servidor | 🔄 PR → `develop` |
| **client-ui-\*** | Desarrollo por componente del cliente | 🔄 PR → `develop` |
| **develop** | Integración de cambios | 🔄 *Squash & Merge* desde `feature/*` o `fix/*` |
| **feature-for-next-release** | Nuevas funcionalidades próximas | 🔄 *Squash & Merge* → `develop` |
| **features-for-future-versions** | Funcionalidades futuras | 🔄 *Squash & Merge* → `develop` |
| **pre-release-version** | Validación de versión candidata | 🔁 *Merge Commit* → `main` |
| **hotfixes** | Correcciones urgentes | 🔄 *Squash & Merge* o 🔁 *Merge Commit* → `main` con tag |

---

## 🚫 Restricciones generales

- ❌ **Prohibido hacer push directo a `main`, `develop`, `masterServer` o `masterCliente1`**.  
- ✔️ Todos los PR deben ser validados por **Fernando de Haro** tras su revisión técnica.  
- ✔️ Los commits deben seguir el estándar **Conventional Commits**.  
- 🔍 Los conflictos deben resolverse **localmente**, nunca desde la interfaz web.  

---

## 🧩 Reglas de Pull Requests (PR)

| Requisito | Descripción |
|-----------|-------------|
| **Título** | `type(scope): resumen` → Ejemplo: `feat(auth): soporte OAuth2` |
| **Descripción obligatoria** | objetivos, alcance, riesgos, pruebas realizadas, “cómo probar”, regresiones |
| **Vincular issues** | `Closes #ID`, `Relates to #ID`, `Relacionado con #ID` |
| **Tamaño recomendado** | < 300 LOC (si >300, dividir o justificar) |
| **Evidencias** | capturas, logs o enlace a despliegue |

---

## 🚀 Flujo de Release

1. Crear rama `release/vX.Y.Z` desde `develop`.  
2. Solo se permiten commits de tipo: `fix`, `perf`, `docs`, `chore(release)`.  
3. Cada corrección va por PR hacia `release/*`.  
4. Cuando todo está validado:  
   - Merge `release/* → main` (*merge commit*, no squash)  
   - Tag anotado `vX.Y.Z`  
   - Publicar GitHub Release  
   - Back-merge `main → develop`  
   - Eliminar rama `release/*`  

---

## 🩹 Flujo de Hotfix

1. Crear rama `hotfix/<slug>` desde `main`.  
2. Incrementar el número **PATCH** o **MINOR**.  
3. Crear PR a `main` con prioridad alta.  
4. Tras fusionar:  
   - Crear tag `vX.Y.Z`  
   - Back-merge a `develop` (y a `release/*` si existe)  
   - Desplegar con **rollback documentado**  

---

## 🏷️ Reglas de etiquetado y changelog

- Cada merge a `main` genera un **tag anotado** → `vMAJOR.MINOR.PATCH`.  
- `CHANGELOG.md` se genera automáticamente a partir de los commits.  
- Pre-releases usan sufijos:  
  - `-alpha.N`  
  - `-beta.N`  
  - `-rc.N`  

---

## ❌ Criterios de rechazo automático de PR

- No cumplir **Conventional Commits**  
- No incluir `Closes #ID` cuando aplica  
- Falta de tests  
- Caída de cobertura  
- Vulnerabilidades *High/Critical*  
- Falta aprobación de **CODEOWNERS**  

---

## 🧱 Procedimiento estándar de fusión

1. Rama actualizada con `develop` o `main`  
2. CI/CD en verde  
3. PR aprobado  
4. Issues vinculados  
5. Rollback documentado si aplica  
6. Eliminar la rama tras merge  

---

## 💻 Comandos de referencia

```bash
# Actualizar y rebasar una feature con develop
git fetch origin
git checkout feature/nueva-funcion
git rebase origin/develop
git push -f origin feature/nueva-funcion

# Crear rama de release
git checkout -b release/v1.2.0 origin/develop

# Back-merge tras release
git checkout develop
git merge --no-ff main
git push origin develop

# Crear tag anotado (si no se automatiza)
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0



