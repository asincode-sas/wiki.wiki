# RESTful API Standard

Este documento describe el estándar RESTful que se utiliza en la empresa para la definición y consumo de APIs. Este estándar se basa en métodos HTTP bien definidos que permiten realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) de manera consistente y predecible.

## Métodos HTTP

### 1. Listar información - GET
- **Descripción:** Recupera información desde el servidor.
- **Uso:** Consultar recursos individuales o listas de recursos.
- **Ejemplos:**
  - `GET /companies` - Lista todas las compañías. Se pueden aplicar filtros mediante query params (e.g., `?name=example`).
  - `GET /companies/:id` - Obtiene una compañía específica por `id` o `slug`.

### 2. Crear Una Entidad - POST
- **Descripción:** Crea un nuevo recurso en el servidor.
- **Uso:** Enviar datos a través del body de la solicitud para crear un recurso.
- **Ejemplo:**
  - `POST /companies` - Crea una nueva compañía con la información proporcionada en el body (e.g., JSON con los campos necesarios).

### 3. Actualizar Una Entidad - PUT
- **Descripción:** Reemplaza completamente un recurso existente.
- **Uso:** Sobreescribir completamente la entidad especificada por el `id`.
- **Ejemplo:**
  - `PUT /companies/:id` - Actualiza completamente la compañía identificada por `id`.

### 4. Actualizar Parcialmente Una Entidad - PATCH
- **Descripción:** Actualiza parcialmente un recurso existente.
- **Uso:** Modificar únicamente ciertos campos de la entidad especificada por el `id`.
- **Ejemplo:**
  - `PATCH /companies/:id` - Modifica parcialmente la compañía identificada por `id` (solo campos enviados en el body).

### 5. Eliminar Una Entidad - DELETE
- **Descripción:** Elimina un recurso existente.
- **Uso:** Eliminación física o lógica de un recurso identificado por `id`.
- **Ejemplo:**
  - `DELETE /companies/:id` - Elimina la compañía identificada por `id`. Si la eliminación física no es posible, se realiza una eliminación lógica.

## Convenciones adicionales

1. **Autenticación y Autorización:**
   - Todas las solicitudes que requieren autenticación deben incluir un token válido en el encabezado `Authorization`.

2. **Respuesta de errores:**
   - Deben seguir un formato estándar con:
     ```json
     {
       "error": "Mensaje descriptivo del error",
       "code": "Código de error",
       "details": "Información adicional opcional"
     }
     ```

3. **Versionamiento:**
   - Las rutas deben incluir la versión de la API. Ejemplo: `/v1/companies`.

4. **Paginación:**
   - Las solicitudes que retornan listas deben permitir paginación usando parámetros como `?page=1&limit=20`.

5. **Filtrado y Búsqueda:**
   - Uso de query params para filtrar resultados (e.g., `?name=example&status=active`).

6. **Formato de respuesta:**
   - Todas las respuestas deben ser en formato JSON.

## Ejemplo de uso

### Creación de una compañía
```
POST /v1/companies
Content-Type: application/json

{
  "name": "Ejemplo Corp",
  "address": "123 Calle Principal",
  "email": "contacto@ejemplo.com"
}
```

### Respuesta esperada:
```
{
  "id": "1",
  "name": "Ejemplo Corp",
  "address": "123 Calle Principal",
  "email": "contacto@ejemplo.com"
}
```

## Health Check
- **Descripción:** Permite verificar que el servicio está activo y funcionando correctamente.
- **Uso:**
  - `GET /health` - Retorna un estado `200 OK` si el servicio está operativo.
  - Este endpoint no está versionado y no requiere autenticación.

- **Ejemplo de implementación:**
```javascript
app.get('/health', (_, res) => {
  res.send({
    uptime: process.uptime(),
    message: "Ok",
    date: new Date()
  });
});
```

- **Descripción:** Permite verificar que el servicio está activo y funcionando correctamente.
- **Uso:**
  - `GET /health` - Retorna un estado `200 OK` si el servicio está operativo.
  - Este endpoint no está versionado y no requiere autenticación.