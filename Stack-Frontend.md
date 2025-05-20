# Stack Tecnológico para el Desarrollo Frontend

Este documento define el stack de tecnologías autorizado para el desarrollo frontend. El uso de estas herramientas es obligatorio para garantizar estandarización, compatibilidad y facilidad de mantenimiento en los proyectos.

## 1. 🛠️ Tecnologías Autorizadas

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
| `React Testing Library` | latest     | Utilidades para probar componentes de React enfocándose en el comportamiento del usuario. |
| `Zod`               | 3.x         | Validación y tipado de datos.        |
| `i18next` (`react-i18next`) | latest | Internacionalización de aplicaciones React.      |


## 2. ✅ Requisitos y Consideraciones

- **Versiones**: Se debe usar al menos la versión indicada en la tabla. Las actualizaciones deben ser validadas antes de implementarse en los proyectos.
- **Consistencia**: Todos los desarrolladores deben seguir este stack sin modificaciones.
- **Configuración**: Se recomienda utilizar `npm` para gestionar dependencias.

## 3. 📂 Estructura de un proyecto
Estructura de archivos y carpetas utilizadas en un proyecto basado en Vite, React y TailwindCSS.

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
 ┣ 📂 public
 ┣ 📂 scripts
 ┣ 📂 src
 ┃ ┣ 📂 assets
 ┃ ┃ ┗ 📜 react.svg
 ┃ ┣ 📂 components
 ┃ ┃ ┗ 📂 ui
 ┃ ┃ ┃ ┗ 📂 buttons
 ┃ ┃ ┃ ┃ ┗ 📜 Button.jsx
 ┃ ┃ ┃ ┗ 📂 titles
 ┃ ┃ ┃ ┃ ┗ 📜 Title.jsx
 ┃ ┃ ┃ ┗ 📂 inputs
 ┃ ┃ ┃ ┃ ┗ 📜 InputText.jsx
 ┃ ┃ ┃ ┃ ┗ 📜 InputSelect.jsx
 ┃ ┃ ┗ 📂 header
 ┃ ┃ ┃ ┗ 📜 Header.jsx
 ┃ ┃ ┃ ┗ 📜 NavLinks.jsx
 ┃ ┃ ┗ 📂 metaTags
 ┃ ┃ ┃ ┗ 📜 MetaTags.jsx
 ┃ ┣ 📂 contexts
 ┃ ┣ 📂 data
 ┃ ┃ ┃ ┗ 📂 stores
 ┃ ┃ ┃ ┃ ┗ 📜 store1.json
 ┃ ┃ ┃ ┃ ┗ 📜 store2.json
 ┃ ┃ ┃ ┗ 📂 generals.jsx
 ┃ ┃ ┃ ┃ ┗ 📜 colors.js
 ┃ ┃ ┃ ┃ ┗ 📜 formGeneralData.json
 ┃ ┃ ┃ ┃ ┗ 📜 paymentMethods.json
 ┃ ┣ 📂 hooks
 ┃ ┣ 📂 layouts
 ┃ ┣ 📂 plugins
 ┃ ┃ ┗ 📜 axios.js
 ┃ ┃ ┗ 📜 i18n.js
 ┃ ┣ 📂 providers
 ┃ ┣ 📂 services
 ┃ ┣ 📂 utils
 ┃ ┣ 📂 views
 ┃ ┣ 📜 App.jsx
 ┃ ┣ 📜 router.jsx
 ┃ ┣ 📜 index.css
 ┃ ┣ 📜 main.jsx
 ┣ 📂 test
 ┃ ┗ 📜 setupTest.js
 ┣ 📜 package.json
 ┣ 📜 eslint.config.js
 ┣ 📜 commitlint.config.js
 ┣ 📜 vite.config.js
 ┣ 📜 jsconfig.json
 ┣ 📜 README.md
 ┣ 📜 index.html
 ┣ 📜 .gitignore
 ┣ 📜 .node-version
 ┣ 📜 .editorconfig
```

### 3.1 Alias

`// package.json`

```json
"imports": {
  "@*": "./src/*",
  "@test": "./test/*",
}
```

### 3.2 Testing

`// package.json`

```json
"scripts": {
  "test": "vitest run --coverage --reporter=html --reporter=default",
  "test:coverage": "vitest run --coverage",
}
```

### 3.3 .node-version

`// .node-version`

```javascript
v22.xx.x
```

## 4. Variables de Entorno

Las variables de entorno permiten gestionar de forma segura y flexible la configuración de la aplicación, sin necesidad de modificar el código fuente. Estas variables se almacenan generalmente en un archivo `.env`, el cual **no debe incluirse en el control de versiones**. Para facilitar la configuración inicial a otros desarrolladores, se recomienda incluir un archivo `.env.example` con las claves necesarias, dejando vacíos los valores sensibles.
A continuación, se muestra un ejemplo con las variables requeridas por el frontend:

```dotenv
# ==========================
#     FRONTEND VARIABLES
# ==========================

# Activa o desactiva el modo debug (útil en desarrollo)
DEBUG=true

# URL base del backend a consumir desde el front (ej. http://localhost:8000/api)
VITE_BACKEND_URL=http://localhost:8000/api
```

📝 Asegúrate de tener este contenido en un archivo `.env.example` dentro del proyecto. Cada desarrollador deberá duplicar este archivo como `.env` y completar los valores según su entorno local o de producción


## 5. 📂 Reglas de Nomenclatura y Formato

### 5.1. Nombres de Carpetas
✅ **Formato:** kebab-case (minúsculas y separadas por guiones).

#### 👍 Ejemplos Correctos:

```tree
data/
./src/components/
./src/components/ui/
./src/contexts/
./src/providers/
```

#### ❌ Evitar:

```
./src/Components/     ❌ (mayúscula innecesaria)
./src/UI-Components/   ❌ (sin kebab-case)
./src/contextFilesForTheProject/   ❌ (nombre muy largo)
```

### 5.2. Nombres de Archivos

#### 💽 Componentes React (.jsx)

✅ **Formato:** PascalCase (Cada palabra inicia con mayúscula).

#### 👍 Ejemplos Correctos:
```
Header.jsx
ProductCard.jsx
UserProfile.jsx
```

#### ❌ Evitar:
```
header.jsx              ❌ (debe iniciar en mayúscula).
product-card.jsx        ❌ (kebab-case no recomendado para componentes).
Userprofile.jsx         ❌ (inconsistencia en mayúsculas).
```

#### 🔗 Hooks Personalizados (.jsx)
✅ **Formato:** camelCase y deben iniciar con `use` (convención de React).

#### 👍 Ejemplos Correctos:
```
useCart.jsx
useFetchData.jsx
useAuth.jsx
```

#### ❌ Evitar:
```
UseCart.js    ❌ (mayúscula innecesaria).
cartHook.js   ❌ (sin el prefijo use).
usecart.js    ❌ (iniciar en minúscula la segunda palabra).
```

#### 📊 Context API (.jsx, .tsx)
✅ **Formato:** PascalCase con `Context` al final.

#### 👍 Ejemplos Correctos:
```
CartContext.jsx
AuthContext.jsx
```

#### ❌ Evitar:
```
cartContext.jsx ❌ (debe ser PascalCase).
Authcontext.jsx ❌ (inconsistencia en mayúsculas).
```

#### 🛠️ Utilidades, Helpers y Services (.js, .ts)
✅ **Formato:** camelCase.

#### 👍 Ejemplos Correctos:

```
formatDate.js
calculateTotal.js
validateInput.js
```

#### ❌ Evitar:

```
FormatDate.js   ❌ (no debe ser PascalCase).
format_date.js  ❌ (no usar guiones bajos).
format-date.js  ❌ (no usar guiones).
```

#### 📁 Archivos JSON (carpeta `data/`)

✅ **Formato:** camelCase (la primera palabra en minúscula, las siguientes con mayúscula).

#### 👍 Ejemplos Correctos:

```
paymentMethods.json
themeColors.json
supportChannels.json
```

#### ❌ Evitar:

```
PaymentMethods.js   ❌ (no debe ser PascalCase).
theme_colors.js  ❌ (no usar guiones bajos).
support-channels.js  ❌ (no usar guiones).
```

### 5.3. Idioma del Código y Comentarios
✅ Todo el código y nombres de archivos deben estar en **inglés**.

#### 👍 Ejemplos Correctos:
```
ProductCard.jsx
CartContext.jsx
useAuth.js
validateInput.js
```

#### ❌ Evitar archivos o código en español:
```
TarjetaProducto.jsx   ❌
CarritoContext.jsx    ❌
validarEntrada.js     ❌
```

⚠️ **Excepción:** Variables de entorno y documentación interna pueden estar en español si es necesario.

### 5.4. Otros Estándares

✅ **Comillas simples:** Se aplican comillas simples para strings o imports.

✅ **Exports:**

```javascript
export default InputGroups() {
  // cuando exportamos un único elemento en el archivo, como componentes.
}

export default getValues()

export const getValues = () => {
  // cuando exportamos varias funciones en un mismo archivo y funciones tipo utils, custom Hooks.
}
```

✅ **Variables en JavaScript:**
- `camelCase` para variables y funciones: `totalPrice`, `fetchData()`.
- `UPPER_SNAKE_CASE` para constantes globales: `API_URL`.

✅ **Manejo de Estilos y Plantillas:**
- Se reemplazan los colores de Tailwind sin extender para evitar el uso de los predeterminados.
- No se deben quemar estilos en los componentes, asegurando su reutilización.
- Uso de librerías como **i18n** para remover los textos fijos y garantizar soporte multilenguaje.


### 🔢 5.4 Resumen de Nomenclatura
---

| Tipo                  | Formato              | Ejemplo Correcto                   |
|-----------------------|----------------------|------------------------------------|
| Carpetas              | kebab-case           | `components/`, `utils/`            |
| Componentes           | PascalCase           | `ProductCard.jsx`                  |
| Hooks                 | camelCase (use)      | `useCart.js`                       |
| Context API           | PascalCase           | `CartContext.jsx`                  |
| Funciones y Helpers   | camelCase            | `formatDate.js`                    |
| Variables Globales    | UPPER_SNAKE_CASE     | `API_URL`                          |
| Estilos (Tailwind)    | kebab-case           | `primary`, `primary-dark`          |
| Archivos JSON (data/) | camelCase            | `paymentMethods.json`              |
| Idioma del código     | Inglés               | `ProductCard.jsx`                  |

---

## 6. Buenas Prácticas

- Mantener las dependencias actualizadas dentro de los límites establecidos.

- Seguir las convenciones de codificación y documentación.

- Utilizar Vitest para pruebas unitarias.

- Evitar el uso de bibliotecas fuera de este stack sin aprobación previa por el equipo **DevOps**.

- El cumplimiento de esta guía garantiza la calidad y mantenibilidad del código. 

¡Sigamos construyendo software eficiente!

