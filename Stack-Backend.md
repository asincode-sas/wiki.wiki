# Stack Tecnológico para el Desarrollo Backend

Este documento define el stack de tecnologías autorizado para el desarrollo backend. El uso de estas herramientas es obligatorio para garantizar estandarización, compatibilidad y facilidad de mantenimiento en los proyectos.

## 1. Tecnologías Autorizadas

| Tecnología                | Versión Mínima | Descripción                                    |
|---------------------------|---------------|------------------------------------------------|
| `Node.js`                   | 22.x          | Entorno de ejecución para JavaScript en el backend. |
| `Express`                   | 4.x           | Framework para construir APIs y aplicaciones web. |
| `Helmet`                    | 8.x           | Middleware de seguridad para `Express`.         |
| `Joi`                       | 17.13.x       | Validación de esquemas de datos.              |
| `Sequelize`                 | 6.37.x        | ORM para bases de datos `SQL`.                  |
| `Supertest`                 | 7.x           | Framework para realizar pruebas HTTP.         |
| `sequelize-test-helpers`    | 1.4.x         | Herramientas para pruebas unitarias con `Sequelize`. |
| `Slug`                      | 10.x          | Generador de slugs para URLs amigables.       |
| `http-status`               | 2.1.x         | Códigos de estado HTTP estandarizados.        |
| `Zod`               | 3.x         | Validación y tipado de datos.        |

## 2. Requisitos y Consideraciones

- **Versiones**: Se debe usar al menos la versión indicada en la tabla. Las actualizaciones deben ser validadas antes de implementarse en los proyectos.
- **Consistencia**: Todos los desarrolladores deben seguir este stack sin modificaciones.
- **Configuración**: Se recomienda utilizar `npm` para gestionar dependencias.

## 3. Estructura de un proyecto
Estructura de archivos y carpetas utilizadas en un proyecto basado en Express.

```plaintext
📦 mi-app
 ┣ 📂 .github
 ┃ ┗ 📂 workflows
 ┃ ┃ ┗ 📜 idle-prs.yaml
 ┃ ┃ ┗ 📜 idle-prs.yaml
 ┃ ┃ ┗ 📜 unit-tests.yaml
 ┣ 📂 .husky
 ┃ ┗ 📜 pre-commit
 ┃ ┗ 📜 commit-msg
 ┣ 📂 scripts
 ┣ 📂 src
 ┃ ┣ 📂 config
 ┃ ┃ ┗ 📜 database.js
 ┃ ┃ ┗ 📜 environment.js
 ┃ ┣ 📂 controllers
 ┃ ┃ ┗ 📜 user.controller.js
 ┃ ┣ 📂 middlewares
 ┃ ┃ ┗ 📜 auth.middleware.js
 ┃ ┣ 📂 models
 ┃ ┃ ┗ 📜 user.model.js
 ┃ ┣ 📂 routes
 ┃ ┃ ┗ 📜 user.route.js
 ┃ ┣ 📂 schemas
 ┃ ┣ 📂 services
 ┃ ┣ 📂 utils
 ┃ ┣ 📜 app.js
 ┣ 📂 test
 ┃ ┗ 📜 setupTest.js
 ┣ 📜 package.json
 ┣ 📜 eslint.config.js
 ┣ 📜 commitlint.config.js
 ┣ 📜 jsconfig.json
 ┣ 📜 README.md
 ┗ 📜 .gitignore
 ┣ 📜 .node-version
 ┣ 📜 .editorconfig
```

### 3.1 Alias

`// package.json`

```json
"imports": {
  "#*": "./src/*",
  "#test": "./test/*",
}
```

### 3.2 Testing

`// package.json`

```json
"scripts": {
  "test": "node --import ./test/setupTest.js --test",
  "test:coverage": "npx c8 --reporter=lcov npm test"
}
```

## 4. Buenas Prácticas

- Mantener las dependencias actualizadas dentro de los límites establecidos.
- Seguir las convenciones de codificación y documentación.
- Utilizar **Supertest** para pruebas de endpoints y **sequelize-test-helpers** para pruebas unitarias de modelos.
- Implementar **Helmet** para mejorar la seguridad de las APIs.
- Evitar el uso de bibliotecas fuera de este stack sin aprobación previa del equipo **DevOps**.

El cumplimiento de esta guía garantiza la calidad y mantenibilidad del código.

¡Sigamos construyendo software eficiente! 🚀
