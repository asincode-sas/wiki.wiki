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

### 3.3 .node-version

`// .node-version`

```javascript
v22.xx.x
```

## 4. Variables de Entorno

La aplicación utiliza variables de entorno para definir su configuración en los distintos entornos (desarrollo, pruebas, producción). Estas variables permiten ajustar comportamientos sin necesidad de modificar el código fuente.

Por seguridad, el archivo `.env` **no debe versionarse**. En su lugar, se incluye un archivo `.env.example` que lista las variables requeridas, con los valores sensibles en blanco, para facilitar la configuración inicial del entorno local.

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
ZOHO_API_URL=

# Configuración de la base de datos
DB_HOST=localhost
DB_PORT=5432
DB_NAME=segurocercano-dev
DB_USER=
DB_PASSWORD=
```

### 4.1 📌 Reglas generales de nomenclatura

#### Formato:

- Siempre en mayúsculas.
- Separación de palabras con guion bajo (_).
- Alfabeto ASCII básico (sin tildes, ñ, etc).

#### Prefijos:

- Usar prefijos relacionados al proveedor, contexto o servicio si aplica.

#### Dominio de aplicación:

- Las variables deben ser descriptivas, reflejando su propósito:
- ZOHO_API_URL (URL base de ZOHO)
- WOMPI_API_URL (URL base de Wompi)
- BD_NAME (nombre de la base de datos)
- JWT_EXPIRES (tiempo de expiración del token JWT)

#### Evitar palabras genéricas:
- Ejemplos a evitar: USER, PASSWORD, TOKEN.
- Mejor: DB_USER, JWT_SECRET, API_TOKEN.

### 4.2 📌 Buenas prácticas adicionales con el uso de variables de entorno

- Documentar siempre el uso de cada variable.
- Validar las variables en el arranque de la aplicación.
- Centralizar su carga (por ejemplo: `config/env.config.js`).

Nunca versionar archivos .env con datos reales en el repositorio.

Ofrecer plantillas de ejemplo: .env.example.

### 4.3 🔒 Seguridad en el manejo de variables de entorno

- Las variables sensibles (tokens, claves secretas) deben ser almacenadas de forma segura (Vault, Secret Manager, etc).
- Evitar exponerlas en logs o errores.

> 📝 Asegúrate de tener este contenido en un archivo `.env.example` dentro del proyecto. Cada desarrollador deberá duplicar este archivo como `.env` y completar los valores según su entorno local o de producción

## 5. Buenas Prácticas

- Mantener las dependencias actualizadas dentro de los límites establecidos.
- Seguir las convenciones de codificación y documentación.
- Utilizar **Supertest** para pruebas de endpoints y **sequelize-test-helpers** para pruebas unitarias de modelos.
- Implementar **Helmet** para mejorar la seguridad de las APIs.
- Evitar el uso de bibliotecas fuera de este stack sin aprobación previa del equipo **DevOps**.

El cumplimiento de esta guía garantiza la calidad y mantenibilidad del código.

¡Sigamos construyendo software eficiente! 🚀
