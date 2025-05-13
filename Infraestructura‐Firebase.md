# 📦 infraestructura-firebase

## 🛠️ Stack de Infraestructura
Se utiliza Firebase como plataforma para desplegar aplicaciones frontend. Este entorno permite gestionar el hosting estático de aplicaciones modernas, así como servicios complementarios como autenticación y funciones serverless.

## 🚀 Creación de un Proyecto en Firebase

Accede a [Firebase Console](https://console.firebase.google.com/) y sigue estos pasos:

1. Selecciona "Create a Firebase project"

2. Nombra el proyecto usando la siguiente nomenclatura:

```bash
asincode-<nombre_repo>
```

3. Activa la opción Enable Gemini in Firebase

4. Desactiva la opción Google Analytics

5. Haz clic en Continuar y finaliza la creación del proyecto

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

3. Verificar si Firebase CLI está instalada

```
firebase --version
```

4. Instalar Firebase CLI (si no está instalada)

```
curl -sL https://firebase.tools | bash
```

5. Iniciar sesión en Firebase

```
firebase login
```

6. Validar que exista el archivo `firebase.json` en la raíz del proyecto

Este archivo es esencial para definir cómo Firebase debe comportarse durante el despliegue, incluyendo configuración del hosting.

7. Instalar dependencias

```
npm ci
```

8. Compilar el proyecto

```
npm run build
```

9. Desplegar la aplicación

a. Verificar los proyectos disponibles en tu cuenta:

```
firebase projects:list
```

b. Ejecutar el despliegue

```
firebase deploy --project <TU_ID_DEL_PROYECTO>
```

10. ✅ Verificación de Despliegue

Consola del proyecto:

https://console.firebase.google.com/project/<TU_ID_DEL_PROYECTO>/overview

URL de la aplicación desplegada:

https://<TU_ID_DEL_PROYECTO>.web.app