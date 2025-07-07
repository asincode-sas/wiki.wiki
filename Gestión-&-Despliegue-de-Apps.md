# Manejo de Apps en Vault

> ⚠️ **Nota Importante:**  
> Este sitio está limitado sólo para el manejo y despliegue de apps por parte del equipo **DevOps** conforme a los **lineamientos técnicos** definidos.  
> La información aquí gestionada es sensible y debe mantenerse bajo buenas prácticas de seguridad.

Esta documentación describe la estructura de configuración genérica usada para aplicaciones gestionadas con **Vault**.  
No hace referencia a un proyecto en particular. El siguiente JSON es solo un ejemplo representativo del formato esperado.
 
## 📦 Estructura del Secreto

El secreto debe estar en formato JSON, con claves clave-valor que definan el comportamiento de la aplicación:

Campos obligatorios:

```json
{
  "domain": "example.co",
  "firebase": "example-firebase",
  "limit": "20"
}
```

Todos los campos:

```json
{
  "backend": "https://example.com/api/v1",
  "domain": "example.co",
  "firebase": "example-firebase",
  "limit": "20",
  "zoho": "example"
}
```

 ## 🗂️ Descripción de Claves

| Clave        | Requerido | Descripción                                                                                     |
|--------------|-----------|--------------------------------------------------------------------------------------------------|
| `domain`     | ✅ Sí     | Dominio principal asociado a la marca o instancia del cliente.                                  |
| `firebase`   | ✅ Sí     | ID del proyecto en Firebase, usado para autenticación, analítica y otros servicios.             |
| `backend`    | ❌ No     | URL personalizada del backend. Si no se define, se usa el backend por defecto de la plataforma. |
| `limit`      | ❌ No     | Límite por defecto para paginación en la API (por ejemplo, ítems por página).                   |
| `zoho`       | ❌ No     | Alias de cuenta en Zoho, usado si la marca está integrada con CRM o correo de Zoho.             |

## 🔄 Comportamiento por defecto

- Si **`backend`** no está presente, la app usará el endpoint general definido por defecto.
- Si **`limit`** no se especifica, se usará un valor predeterminado (ej. `10`) definido por el frontend.
- Si **`zoho`** no existe, se desactivan las integraciones relacionadas con Zoho para esa instancia.

## ✅ Buenas prácticas

- Asegúrate de que `domain` y `firebase` estén siempre definidos.
- No incluir claves innecesarias si no se usan en esa instancia.
- El secreto debe ser accesible desde CI/CD o inyectado como `.env` en tiempo de ejecución.
- Nunca utilizar ejemplos reales como valores en producción.

## 📁 Ubicación en Vault

- **Mount:** `apps`
- **Path:** `{cliente}/{projecto}/<entorno>` (Entorno es sólo obligatorio en despliegues de la vps)
- **Tipo:** `kv v2`