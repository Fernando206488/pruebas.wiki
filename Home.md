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


