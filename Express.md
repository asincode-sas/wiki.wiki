# Configuración de proyectos de express

## Estructura de un proyecto de express

### Estructura de Carpetas del Proyecto Express

Este documento describe la estructura de archivos y carpetas utilizada en este proyecto basado en Express.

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
 ┃ ┃ ┗ 📜 environment.js
 ┃ ┣ 📂 controllers
 ┃ ┃ ┗ 📜 user.controller.js
 ┃ ┣ 📂 middlewares
 ┃ ┃ ┗ 📜 auth.middleware.js
 ┃ ┣ 📂 models
 ┃ ┃ ┗ 📜 user.model.js
 ┃ ┣ 📂 routes
 ┃ ┃ ┗ 📜 user.route.js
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

### Alias

`// package.json`

```json
"imports": {
  "#*": "./src/*",
  "#test": "./test/*",
}
```

## Testing

`// package.json`

```json
"scripts": {
  "test": "node --import ./test/setupTest.js --test",
  "test:coverage": "npx c8 --reporter=lcov npm test"
}
```