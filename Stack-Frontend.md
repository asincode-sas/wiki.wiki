# Guía de Stack Tecnológico para el Desarrollo Frontend

Este documento define el stack de tecnologías autorizado para el desarrollo frontend. El uso de estas herramientas es obligatorio para garantizar estandarización, compatibilidad y facilidad de mantenimiento en los proyectos.

## 1. Tecnologías Autorizadas

| Tecnología            | Versión Mínima | Descripción                                      |
|----------------------|---------------|--------------------------------------------------|
| `Node.js`                   | 22.x          | Entorno de ejecución para JavaScript en el backend. |
| `Vite`                | latest        | Herramienta de desarrollo rápida para frontend. |
| `React`               | 19.x          | Biblioteca para construir interfaces de usuario. |
| `react-dom`           | 19.x          | Renderiza componentes de React en el DOM.       |
| `react-router-dom`    | 7.1.x         | Manejo de enrutamiento en aplicaciones `React`.   |
| `TailwindCSS`        | 4.x           | Framework de estilos utilitarios.               |
| `Axios`              | 1.7.x         | Cliente HTTP para hacer peticiones a APIs.      |
| `Vitest`             | latest        | Framework de pruebas para `Vite`.                 |
| `Zod`               | 3.x         | Validación y tipado de datos.        |


## 2. Requisitos y Consideraciones

- **Versiones**: Se debe usar al menos la versión indicada en la tabla. Las actualizaciones deben ser validadas antes de implementarse en los proyectos.
- **Consistencia**: Todos los desarrolladores deben seguir este stack sin modificaciones.
- **Configuración**: Se recomienda utilizar `npm` para gestionar dependencias.

## 3. Buenas Prácticas

- Mantener las dependencias actualizadas dentro de los límites establecidos.

- Seguir las convenciones de codificación y documentación.

- Utilizar Vitest para pruebas unitarias.

- Evitar el uso de bibliotecas fuera de este stack sin aprobación previa por el equipo **DevOps**.

- El cumplimiento de esta guía garantiza la calidad y mantenibilidad del código. 

¡Sigamos construyendo software eficiente!

