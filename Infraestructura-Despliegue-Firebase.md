# 📦 Infraestructura Despliegue Firebase

## 🛠️ Stack de Infraestructura
Se utiliza Firebase como plataforma para desplegar aplicaciones frontend. Este entorno permite gestionar el hosting estático de aplicaciones modernas, así como servicios complementarios como autenticación y funciones serverless.

## 🚀 Creación de un Proyecto en Firebase

Accede a [Firebase Console](https://console.firebase.google.com/) y sigue estos pasos:

1. Selecciona **"Create a Firebase project"**

2. Nombra el proyecto usando la siguiente nomenclatura:

```bash
<customer>-<servicio>
```

3. Activa la opción **"Enable Gemini in Firebase"**

4. Desactiva la opción **"Google Analytics"**

5. Haz clic en Continuar y finaliza la creación del proyecto

## 🔧 Pasos Previos (Solo una vez por entorno/local)
Estos pasos deben realizarse una única vez por entorno de trabajo para preparar la consola local para futuros despliegues.

1. Instalar Firebase CLI

```
curl -sL https://firebase.tools | bash
```

2. Verificar si Firebase CLI quedo correctamente instalada

```
firebase --version
```

3. Iniciar sesión en Firebase

```
firebase login
```

## 🖥️ Despliegue en Consola

1. Clonar el repositorio
```
git clone <URL_DEL_REPO>
cd <nombre_repo>
```

2. Validar la presencia del archivo `.env`

Si no existe, créalo en la raíz del proyecto con el siguiente contenido:
```
VITE_BACKEND_URL=<URL_DE_TU_BACKEND>
```

3. Validar que exista el archivo `firebase.json` en la raíz del proyecto

Este archivo es esencial para definir cómo Firebase debe comportarse durante el despliegue, incluyendo configuración del hosting.

4. Instalar dependencias

```
npm ci
```

5. Compilar el proyecto

```
npm run build
```

6. Desplegar la aplicación

a. Verificar los proyectos disponibles en tu cuenta:

```
firebase projects:list
```

b. Ejecutar el despliegue

```
firebase deploy --project <TU_ID_DEL_PROYECTO>
```

7. ✅ Verificación de Despliegue

Consola del proyecto:

https://console.firebase.google.com/project/<TU_ID_DEL_PROYECTO>/overview

URL de la aplicación desplegada:

https://<TU_ID_DEL_PROYECTO>.web.app