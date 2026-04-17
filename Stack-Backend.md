# Stack Tecnológico para el Desarrollo Backend

Este documento define el stack de tecnologías autorizado para el desarrollo backend. El uso de estas herramientas es obligatorio para garantizar estandarización, compatibilidad y facilidad de mantenimiento en los proyectos.

## 1. Tecnologías Autorizadas

| Tecnología                  | Versión Mínima | Descripción                                                 |
|-----------------------------|----------------|-------------------------------------------------------------|
| `Node.js`                   | 22.x           | Entorno de ejecución para JavaScript en el backend.         |
| `express`                   | 5.x            | Framework para construir APIs y aplicaciones web.           |
| `helmet`                    | 8.x            | Middleware de seguridad para `Express`.                     |
| `sequelize`                 | 6.37.x         | ORM para bases de datos `SQL`.                              |
| `vitest`                    | 4.x.x          | Test runner con sistema integrado de mocking.               |
| `node-mocks-http`           | 1.17.x         | Helper para crear objetos `Request`/`Response` en pruebas   |
| `slug`                      | 10.x           | Generador de slugs para URLs amigables.                     |
| `http-status`               | 2.1.x          | Códigos de estado HTTP estandarizados.                      |
| `zod`                       | 4.x            | Validación y tipado de datos. (JSDocs/Typescript-friendly)  |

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
 ┃ ┃ ┗ 📜 user.js
 ┃ ┣ 📂 middlewares
 ┃ ┃ ┗ 📜 auth.js
 ┃ ┣ 📂 models
 ┃ ┃ ┗ 📜 user.js
 ┃ ┣ 📂 routes
 ┃ ┃ ┗ 📜 user.js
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
  "test": "vitest --coverage --reporter=default --reporter=html",
  "test:coverage": "vitest --coverage"
}
```

### 3.3 .node-version

`// .node-version`

```javascript
v22.xx.x
```

## 4. Variables de Entorno

> Las variables de entorno deben cumplir con las características definidas sección [variables de entorno](https://github.com/asincode-sas/wiki/wiki/Variables-de-Entorno)

A continuación, se muestra un ejemplo con las variables requeridas por el backend:

```markdown
# ==========================
#     BACKEND VARIABLES
# ==========================

# Activa o desactiva el modo debug en el backend
DEBUG=true

# Configuración de límites de solicitudes
# Número máximo de solicitudes permitidas
LIMIT_REQUESTS=100
# Número máximo de solicitudes permitidas por segundo
LIMIT_REQUESTS_PER_SECOND=10
# Peso máximo acumulado de solicitudes
LIMIT_WEIGHT=100

# Configuración del JWT (autenticación)
# Secreto usado para firmar los tokens
JWT_SECRET="lorem ipsum"
# Tiempo de expiración del token (ej. 1h, 30m, 2d)
JWT_EXPIRES=1h

# Configuración para integración con ZOHO
ZOHO_APP=
ZOHO_URL=

# Configuración de la base de datos
DB_HOST=localhost
DB_PORT=5432
DB_NAME=segurocercano-dev
DB_USER=
DB_PASSWORD=
```

## 5. Buenas Prácticas

- Mantener las dependencias actualizadas dentro de los límites establecidos.
- Seguir las convenciones de codificación y documentación.
- Evitar crear hooks en `sequelize`. Dichas funcionalidades son imposibles de testear sin una base de datos real de por medio.
- Utilizar `vitest` para pruebas unitarias y aprovechar el sistema de mocking para funciones pesadas o que se conecten a servicios externos.
- Implementar **Helmet** para mejorar la seguridad de las APIs.
- Evitar el uso de bibliotecas fuera de este stack sin aprobación previa del equipo **DevOps**.

El cumplimiento de esta guía garantiza la calidad y mantenibilidad del código.

¡Sigamos construyendo software eficiente! 🚀
