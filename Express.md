# Configuración de proyectos de express

## Testing

` // package.json`

```json
"scripts": {
  "test": "node --import ./test/setupTest.js --test",
  "test:coverage": "npx c8 --reporter=lcov npm test"
}
```

## Estructura de carpetas
# Estructura de Carpetas del Proyecto Express

Este documento describe la estructura de archivos y carpetas utilizada en este proyecto basado en Express.

## Estructura General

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
 ┣ 📂 src
 ┃ ┣ 📂 config
 ┃ ┃ ┗ 📜 database.js
 ┃ ┣ 📂 controllers
 ┃ ┃ ┗ 📜 userController.js
 ┃ ┣ 📂 middlewares
 ┃ ┃ ┗ 📜 authMiddleware.js
 ┃ ┣ 📂 models
 ┃ ┃ ┗ 📜 userModel.js
 ┃ ┣ 📂 routes
 ┃ ┃ ┗ 📜 userRoutes.js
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

## Alias

` // package.json`

```json
"imports": {
  "#*": "./src/*",
  "#test": "./test/*",
}
```