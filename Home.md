# 🧩 Normativa de Branching y Componentes del Proyecto

## 📘 Introducción: Justificación de los Componentes

El sistema se organiza en **cinco componentes principales**, que sirven como base estructural tanto en la arquitectura software como en el control de versiones.  
Esta división garantiza:

- ✔️ **Cohesión funcional**: cada componente agrupa funcionalidades relacionadas.  
- ✔️ **Separación de responsabilidades**: facilita la mantenibilidad y reduce el acoplamiento.  
- ✔️ **Arquitectura cliente–servidor clara**: cada componente tiene:
  - un módulo backend en `masterServer`
  - un módulo frontend en `masterCliente1`
- ✔️ **Alineación con las directrices del profesorado**:
  - ramas `masterServer` y `masterCliente1`
  - subramas por componente
  - submódulos Maven por componente  
- ✔️ **Trazabilidad completa**: RF → componente → rama → submódulo.

---

# 🌳 Estructura Global de Ramas (Servidor + Cliente)



