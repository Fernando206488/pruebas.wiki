# 🧩 Introducción: Justificación de los Componentes

El sistema está estructurado en **cinco componentes principales**, definidos para garantizar una arquitectura modular, mantenible y alineada con la organización cliente–servidor requerida en el proyecto.  
Cada componente representa un área funcional claramente separada y se implementa tanto en el **backend** (rama `masterServer`) como en el **frontend** (rama `masterCliente1`), asegurando trazabilidad completa desde los requisitos funcionales hasta el código.

A continuación se describen los 5 componentes del sistema:

---

## 🟦 1. Componente de Gestión de Usuarios y Autenticación
Este componente gestiona todo lo relacionado con el acceso y la identidad del usuario:

- Registro de nuevos usuarios.
- Inicio de sesión mediante SSO.
- Gestión de roles: estudiante, profesor, bibliotecario, administrador.
- Validación y permisos.

Es un componente crítico para la seguridad, ya que controla quién puede acceder y qué puede hacer dentro del sistema.

**Ramas asociadas:**
- `server-componente-usuarios`
- `client-ui-usuarios`

---

## 🟩 2. Componente de Catálogo y Material Bibliográfico
Se encarga de toda la lógica relacionada con los recursos bibliográficos:

- Búsqueda y filtrado de libros, tesis, revistas y material especial.
- Consulta de detalles del material.
- Alta, modificación y eliminación de registros (bibliotecario).
- Sincronización del catálogo con el sistema de préstamos.

Es la base funcional sobre la cual dependen los demás módulos del sistema.

**Ramas asociadas:**
- `server-componente-catalogo`
- `client-ui-catalogo`

---

## 🟧 3. Componente de Préstamos, Reservas y Recursos
Controla todo el proceso de préstamo y uso de instalaciones:

- Préstamos y devoluciones.
- Renovaciones.
- Reservas de material y salas de estudio.
- Control de disponibilidad y sanciones.
- Lógica de políticas de préstamo.

Este componente debe garantizar consistencia y control simultáneo de recursos.

**Ramas asociadas:**
- `server-componente-prestamos`
- `client-ui-prestamos`

---

## 🟪 4. Componente de Docencia, Grupos y Apoyo a la Investigación
Da soporte a funciones dirigidas a profesores e investigadores:

- Creación y gestión de asignaturas.
- Gestión de bibliografía recomendada.
- Creación de grupos de estudio.
- Gestión de grupos de investigación.
- Petición de estudios bibliométricos.

Este componente conecta el sistema bibliotecario con las necesidades académicas.

**Ramas asociadas:**
- `server-componente-grupos`
- `client-ui-grupos`

---

## ⬛ 5. Componente de Administración, Configuración e Informes
Incluye todas las funcionalidades de alto nivel para la gestión del sistema:

- Configuración de políticas generales (préstamos, horarios, sanciones).
- Generación de estadísticas globales.
- Informes de actividad para bibliotecarios y administradores.
- Auditorías del sistema.

Es el componente encargado de supervisar y controlar todo el ecosistema.

**Ramas asociadas:**
- `server-componente-informes`
- `client-ui-informes`

---

Estos cinco componentes permiten:

- una arquitectura limpia y coherente,  
- un reparto claro del trabajo del equipo,  
- una trazabilidad directa RF → componente → rama → submódulo,  
- y una integración perfecta con Maven, GitHub y la estructura exigida por el profesor.

---

# 🎯 Objetivo de la normativa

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
| **feature-for-next-release** | Funcionalidades próximas | Características destinadas a la siguiente release. |
| **features-for-future-versions** | Funcionalidades futuras | Ideas o prototipos. |
| **pre-release-version** | Preparación de versión candidata | Rama para pruebas finales. |
| **hotfixes** | Correcciones urgentes | Bugs críticos. |

---

## ⚙️ Normativa de las branches

| Rama | Uso autorizado | Tipo de integración |
|------|----------------|---------------------|
| **masterServer** | Producción backend | 🔁 *Merge Commit* desde `release/*` o `hotfix/*` |
| **masterCliente1** | Producción frontend | 🔁 *Merge Commit* desde `release/*` o `hotfix/*` |
| **server-componente-\*** | Desarrollo backend | 🔄 PR → `develop` |
| **client-ui-\*** | Desarrollo frontend | 🔄 PR → `develop` |
| **develop** | Integración | 🔄 *Squash & Merge* |
| **feature-for-next-release** | Nuevas funcionalidades | 🔄 *Squash & Merge* → `develop` |
| **features-for-future-versions** | Futuras versiones | 🔄 *Squash & Merge* → `develop` |
| **pre-release-version** | Validación final | 🔁 *Merge Commit* → `main` |
| **hotfixes** | Urgencias | 🔄 *Squash* o 🔁 *Merge Commit* |

---

## 🚫 Restricciones generales

- ❌ Prohibido hacer **push directo** a `main`, `develop`, `masterServer` o `masterCliente1`.
- ✔️ Todos los PR requieren validación de **Fernando de Haro**.
- ⚠️ Commits siguiendo **Conventional Commits**.
- 🔍 Resolver conflictos **solo en local**.

---

## 🧩 Reglas de Pull Requests

| Requisito | Descripción |
|-----------|-------------|
| **Título** | `type(scope): resumen` |
| **Descripción completa** | objetivos, alcance, riesgos, pruebas, cómo probar |
| **Issues vinculados** | `Closes #ID` / `Relates #ID` |
| **Tamaño recomendado** | < 300 LOC |
| **Evidencias** | capturas, logs, vídeos |

---

## 🚀 Flujo de Release

1. Crear rama `release/vX.Y.Z` desde `develop`.  
2. Solo commits de tipo: `fix`, `perf`, `docs`, `chore(release)`.  
3. PR hacia `release/*`.  
4. Validar e integrar:
   - Merge commit `release/* → main`
   - Tag `vX.Y.Z`
   - Release en GitHub
   - Back-merge `main → develop`
   - Eliminar `release/*`

---

## 🩹 Flujo de Hotfix

1. Crear `hotfix/<slug>` desde `main`.  
2. Incrementar versión (PATCH/MINOR).  
3. PR urgente.  
4. Tras merge:
   - Tag  
   - Back-merge a `develop`  
   - Actualizar `release/*` si existe  

---

## 🏷️ Etiquetado y Changelog

- Tag anotado para cada merge a `main`.
- `CHANGELOG.md` se genera automáticamente.
- Pre-releases usan sufijos: `-alpha.N`, `-beta.N`, `-rc.N`.

---

## ❌ Criterios de rechazo automático de PR

- No seguir Conventional Commits  
- Sin `Closes #ID`  
- Sin tests  
- Cobertura insuficiente  
- Vulnerabilidades críticas  
- Sin aprobación CODEOWNERS  

---

## 🧱 Procedimiento estándar de fusión

1. Rama actualizada  
2. CI/CD verde  
3. PR aprobado  
4. Issues vinculados  
5. Rollback documentado  
6. Eliminar rama tras merge  

---

## 💻 Comandos de referencia

```bash
git fetch origin
git checkout feature/nueva-funcion
git rebase origin/develop
git push -f origin feature/nueva-funcion

git checkout -b release/v1.2.0 origin/develop

git checkout develop
git merge --no-ff main
git push origin develop

git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0


