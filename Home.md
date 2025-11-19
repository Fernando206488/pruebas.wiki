# 🧩 Normativa de Branching y Componentes del Proyecto

## 📘 Introducción: Justificación de los Componentes

El proyecto se organiza en **cinco componentes principales**, utilizados como unidad estructural en el diseño software y en la gestión del repositorio. Esta división no es arbitraria: responde a criterios arquitectónicos y metodológicos que garantizan claridad, escalabilidad y coherencia entre el análisis, el diseño y la implementación.

### ✔️ Razones para usar 5 componentes

- **Cohesión funcional**: cada componente agrupa requisitos funcionales que pertenecen a una misma área de responsabilidad.
- **Separación de responsabilidades**: disminuye el acoplamiento y mejora la mantenibilidad.
- **Arquitectura cliente/servidor**: cada componente tiene una contraparte en servidor (lógica) y cliente (interfaz).
- **Trazabilidad completa**: un RF se vincula a un componente, un submódulo Maven y una rama Git.
- **Alineación con las directrices del profesorado**: los componentes se reflejan en:
  - Ramas `masterServer/componenteX`
  - Ramas `masterCliente1/componenteY`
  - Submódulos Maven por componente

Esta estructura facilita un control de versiones ordenado y un desarrollo modular.

---

# 🌿 Tipos de Ramas y su Funcionalidad

| Rama | Propósito | Descripción |
|------|-----------|-------------|
| **develop** | Rama principal de integración | Código validado y listo para futuras releases. |
| **feature-for-next-release** | Funcionalidades para la próxima versión | Nuevas características destinadas a la siguiente release estable. |
| **features-for-future-versions** | Funcionalidades a largo plazo | Ideas o desarrollos tempranos. |
| **pre-release-version** | Preparación de versión candidata | Testing y estabilización antes de producción. |
| **hotfixes** | Correcciones urgentes | Solución de errores críticos. |

---

# ⚙️ Normativa de Uso de Branches

| Rama | Uso autorizado | Tipo de integración |
|------|----------------|---------------------|
| **develop** | Integración principal | 🔄 _Squash & Merge_ desde `feature/*` o `fix/*` |
| **feature-for-next-release** | Nuevas funcionalidades | 🔄 _Squash & Merge_ a `develop` |
| **features-for-future-versions** | Desarrollo experimental | 🔄 _Squash & Merge_ a `develop` |
| **pre-release-version** | Validación final | 🔁 _Merge Commit_ a `main` |
| **hotfixes** | Correcciones críticas | 🔄 _Squash & Merge_ o _Merge Commit_ a `main` con tag |

---

# 🚫 Restricciones Generales

- ❌ Prohibido hacer **push directo** a `main` o `develop`.
- 🧩 Todos los PR deben ser revisados y aprobados por **Fernando de Haro**.
- ⚠️ Todos los commits deben seguir **Conventional Commits**.
- 🔍 Los conflictos deben resolverse **localmente**, nunca en GitHub Web.

---

# 🧩 Reglas de Pull Requests (PR)

| Requisito | Descripción |
|-----------|-------------|
| **Título** | `type(scope): resumen` → `feat(auth): soporte OAuth2` |
| **Descripción** | Objetivo, alcance, riesgos, pruebas, “cómo probar”, regresiones potenciales |
| **Issues vinculados** | `Closes #ID` / `Relates to #ID` |
| **Tamaño recomendado** | < 300 LOC |
| **Evidencias** | Capturas, logs o despliegues temporales |

---

# 🚀 Flujo de Release

1. Crear branch `release/vX.Y.Z` desde `develop`
2. Solo se permiten commits de tipo:  
   - `fix`  
   - `perf`  
   - `docs`  
   - `chore(release)`
3. Integración por Pull Request
4. Cuando todo está validado:
   - Merge `release/*` → `main` (🚫 no squash)
   - Crear **tag anotado** `vX.Y.Z`
   - Publicar Release
   - Back-merge `main` → `develop`
   - Eliminar rama `release/*`

---

# 🩹 Flujo de Hotfix

1. Crear rama `hotfix/<slug>` desde `main`
2. Incrementar versión **PATCH** (o MINOR si aplica)
3. PR urgente a `main`
4. Tras la fusión:
   - Tag `vX.Y.Z`
   - Back-merge a `develop`
   - Despliegue + plan de rollback documentado

---

# 🏷️ Reglas de Etiquetado y Changelog

- Cada merge a `main` crea un **tag anotado** `vMAJOR.MINOR.PATCH`.
- `CHANGELOG.md` se genera automáticamente.
- Pre-releases usan:  
  - `-alpha.N`  
  - `-beta.N`  
  - `-rc.N`

---

# ❌ Criterios de Rechazo Automático de PR

- No seguir Conventional Commits  
- No vincular issues  
- Falta de tests  
- Caída de cobertura  
- Vulnerabilidades sin mitigar  
- Falta de aprobación CODEOWNERS  

---

# 🧱 Procedimiento de Fusión

1. Rama actualizada con `develop` o `main`  
2. CI/CD en verde  
3. PR revisado y aprobado  
4. Descripción completa y issues vinculados  
5. Rollback documentado (si aplica)  
6. Eliminar la rama tras el merge  

---

# 💻 Comandos de Referencia

```bash
# Rebasar una feature con develop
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

# Crear tag anotado
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0
