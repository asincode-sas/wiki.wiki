El sistema de *logging* es el sistema de navegación de cualquier aplicación backend en producción. Sin embargo,
una mala implementación de logs no solo afecta el rendimiento de la aplicación, sino que puede generar costos
imprevistos sumamente elevados en servicios de infraestructura cloud.

## El Costo Oculto del Logging Desmedido (`stdout`)

En entornos de desarrollo es habitual abusar de `console.log()` o imprimir objetos completos. En producción,
trasladar esta práctica puede convertirse en un problema grave por dos razones principales:

1. **Impacto Financiero (Ingestión y Almacenamiento):**
  * Plataformas Cloud y SaaS de observabilidad (como AWS CloudWatch, Datadog, GCP Operations Suite, Logtail, o Better
Stack) cobran principalmente por **volumen de gigabytes ingeridos** y retención.
  * Un servicio que procesa millones de peticiones diarias emitiendo payloads completos en JSON puede generar cientos
de gigabytes de logs no filtrados al mes, resultando en facturas muy altas únicamente por recolección de logs.

2. **Bloqueo de Event Loop y Sobrecarga de I/O:**
- En entornos Node.js, métodos estándar como `console.log()` son **sincrónicos** cuando escriben en archivos o *streams*
bajo ciertas condiciones de transporte, lo que bloquea el *Event Loop* y degrada el *throughput* general
del servidor bajo alta concurrencia.

## Consola (`stdout`/`stderr`) vs. Archivos `.log`

### Pros

- **Consola**: <br>• Sigue el estándar de *12-Factor App*.<br>• Excelente integración con Docker/Kubernetes (los *log collectors*
leen el stream automáticamente).<br>• Sin estado local (*stateless*).
- **Archivos**: <br>• I/O optimizado mediante *buffering* en disco.<br>• Menor impacto inmediato de red.<br>• Fácil inspección
directa en servidores VPS/dedicados.

### Contras

- **Consola**: <br>• Ingestión costosa si los *log drains* de la plataforma no tienen límites configurados.<br>• Sobrecarga de
formateo si no es asíncrono.
- **Archivos**: <br>• Requiere gestión manual de rotación (`logrotate`) para evitar llenar el disco.<br>• Pérdida de logs en
contenedores o instancias efímeras al reiniciarse.

### Cuando usar

- **Consola**: <br>• Entornos containerizados, Serverless, Kubernetes o PaaS (Render, Fly.io, AWS ECS) con filtros/agregadores
centralizados.
- **Archivos**: <br>• Servidores VPS/Dedicados tradicionales (Nginx, EC2), o aplicaciones que almacenan temporalmente en disco
antes de procesar envíos en lote (*batch*).

## Fastify y Pino

**Fastify** adopta como logger por defecto a **Pino**, una de las librerías de logging más rápidas y eficientes para Node.js.
Juntos resuelven el problema del rendimiento y el volumen de logs mediante varias técnicas:

### Logging Asíncrono no Bloqueante (Non-Blocking I/O)
Pino utiliza un mecanismo de escritura con buffer (*buffered writing*). En lugar de pausar la ejecución para escribir cada entrada
individualmente en `stdout` o disco, acumula las entradas en memoria y las escribe en lotes mediante un hilo dedicado (`worker thread`)
o usando `pino.destination({ minLength: 4096, sync: false })`. Esto garantiza un costo casi nulo en el tiempo de respuesta de las
peticiones HTTP.

### Serialización JSON de Alto Rendimiento
Pino genera datos estructurados en JSON puro directamente usando técnicas de optimización de cadenas, evitando el costo de cómputo de
`JSON.stringify()` convencional.

### Reducción del Payload y Redacción de Datos Sensibles
Fastify permite personalizar los *serializers* para emitir únicamente las propiedades estrictamente necesarias de cada *request* y
*response*, descartando cabeceras pesadas o cuerpos de mensaje innecesarios que inflan la factura de ingestión:

```typescript
import Fastify from 'fastify';

const fastify = Fastify({
  logger: {
    level: process.env.NODE_ENV === 'production' ? 'info' : 'debug',
    // Reducción de bytes: solo loggear campos clave
    serializers: {
      req(request) {
        return {
          method: request.method,
          url: request.url,
          hostname: request.hostname,
          remoteAddress: request.ip,
        };
      },
      res(reply) {
        return {
          statusCode: reply.statusCode,
        };
      },
    },
    // Redacción automática para seguridad y privacidad
    redact: ['req.headers.authorization', 'req.body.password'],
  },
});