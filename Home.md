# 🧩 Normativa de Branching y Componentes del Proyecto

## 📘 Introducción: Justificación de los Componentes

El sistema se divide en **cinco componentes principales**, reflejados tanto en el diseño como en el repositorio.  
Esta elección garantiza:

- ✔️ **Cohesión funcional**: cada componente agrupa RF relacionados.  
- ✔️ **Separación de responsabilidades**: menos acoplamiento, más mantenibilidad.  
- ✔️ **Arquitectura cliente-servidor clara**: cada componente tiene una parte servidor (lógica) y una parte cliente (UI).  
- ✔️ **Integración directa con la estructura requerida por los profesores**:  
  - `masterServer` para el backend  
  - `masterCliente1` para el frontend  
  - ramas independientes por componente  
  - submódulos Maven  
- ✔️ **Trazabilidad total** RF → componente → submódulo → rama Git.

---

# 🌳 Estructura Global de Ramas
📦 Repositorio
├── masterServer
│ ├── server-componente-usuarios
│ ├── server-componente-catalogo
│ ├── server-componente-prestamos
│ ├── server-componente-grupos
│ ├── server-componente-informes
│ └── feature/* (por componente)
│
├── masterCliente1
│ ├── client-ui-usuarios
│ ├── client-ui-catalogo
│ ├── client-ui-prestamos
│ ├── client-ui-grupos
│ ├── client-ui-informes
│ └── feature/* (por componente UI)
│
├── develop
├── feature-for-next-release
├── features-for-future-versions
├── pre-release-version
├── hotfixes
└── release/*


---

# 🌿 Tipos de Ramas y su Funcionalidad

| Rama | Propósito | Descripción |
|------|-----------|-------------|
| **masterServer** | Producción del servidor | Rama estable del backend |
| **masterCliente1** | Producción del cliente | Rama estable del frontend |
| **server-componente-\*** | Código del backend por componente | Desarrollo modular del servidor |
| **client-ui-\*** | Código del frontend por componente | Desarrollo modular del cliente |
| **develop** | Integración general | Reúne todos los componentes |
| **feature-for-next-release** | Siguiente versión | Nuevas funcionalidades próximas |
| **features-for-future-versions** | Largo plazo | Ideas o prototipos |
| **pre-release-version** | Testing final | Validación previa a release |
| **hotfixes** | Errores críticos | Correcciones urgentes |
| **release/*** | Publicación | estabilización final |

---

# ⚙️ Normativa de Branches

| Rama | Uso autorizado | Integración |
|------|----------------|-------------|
| **masterServer** | Producción backend | Merge commit desde release/hotfix |
| **masterCliente1** | Producción frontend | Merge commit desde release/hotfix |
| **server-componente-\*** | Desarrollo backend | PR → `develop` |
| **client-ui-\*** | Desarrollo frontend | PR → `develop` |
| **develop** | Integración | Squash & Merge |
| **pre-release-version** | Versión candidata | Merge commit → main |
| **hotfixes** | Urgencias | Squash/Merge commit |
| **release/*** | Publicación | Merge commit → main |

---

# 🚫 Restricciones Generales

- ❌ Prohibido **push directo** a `masterServer`, `masterCliente1`, `main` o `develop`.
- ✔️ Todos los PR deben ser aprobados por **Fernando de Haro**.
- ✔️ Los commits deben seguir **Conventional Commits**.
- ❗ Los conflictos deben resolverse **en local**.

---

# 🧩 Reglas de Pull Requests

| Requisito | Descripción |
|-----------|-------------|
| **Título** | `type(scope): resumen` |
| **Descripción** | objetivo, alcance, riesgos, pruebas, regresiones |
| **Issues vinculados** | `Closes #ID` / `Relates to #ID` |
| **Tamaño recomendado** | < 300 LOC |
| **Evidencias** | capturas, logs, enlaces |

---

# 🚀 Flujo de Release

1. Crear `release/vX.Y.Z` desde `develop`  
2. Solo tipos: `fix`, `perf`, `docs`, `chore(release)`  
3. PR a release  
4. Al finalizar:
   - Merge commit → `main`
   - tag `vX.Y.Z`
   - Push del tag
   - Back-merge `main → develop`
   - Borrar rama release

---

# 🩹 Flujo de Hotfix

1. Crear `hotfix/<slug>` desde `main`
2. Incrementar versión apropiada
3. PR urgente
4. Tras el merge:
   - Tag nuevo
   - Back-merge a `develop`
   - Despliegue con rollback documentado

---

# 🏷️ Etiquetado y Changelog

- Cada merge a `main` produce **tag anotado**  
- `CHANGELOG.md` se genera automáticamente  
- Pre-releases:  
  - `alpha.N`  
  - `beta.N`  
  - `rc.N`

---

# 🧱 Procedimiento de Fusión

1. Rama actualizada con `develop`/`main`
2. CI/CD en verde
3. PR aprobado
4. Issues vinculados
5. Rollback documentado
6. Eliminar la rama tras el merge

---

# 💻 Comandos de Referencia

```bash
# Rebase con develop
git fetch origin
git checkout feature/nueva-funcion
git rebase origin/develop
git push -f origin feature/nueva-funcion

# Crear rama de release
git checkout -b release/v1.2.0 origin/develop

# Back-merge de main a develop
git checkout develop
git merge --no-ff main
git push origin develop

# Tag anotado
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0


