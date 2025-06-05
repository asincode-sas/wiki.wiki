# 📚 Directivas
Esta sección establece reglas fundamentales para garantizar la seguridad, consistencia y eficiencia en el desarrollo del proyecto. El incumplimiento de estas directivas puede conllevar a la reversión de cambios, bloqueo de ramas, llamados de atención o sanciones por parte del equipo responsable.

# 🚫 Restricciones de Consumo de API
* Está prohibido el consumo directo de la API de Zoho desde el frontend.
Cualquier integración debe realizarse a través de una API intermedia con mecanismos de caché o configuraciones equivalentes que garanticen la seguridad y el rendimiento.

✅ Correcto:
```bash
// Frontend solicita información al backend intermedio
fetch("/api/contactos-zoho")
```

❌ Incorrecto:
```bash
// Frontend consumiendo directamente la API de Zoho (prohibido)
fetch("https://zohoapis.com/crm/v2/Contacts")
```

# 🔒 Autenticación y Seguridad
* Servicios ejecutados localmente no deben autenticarse entre sí (local con local).
Esta práctica puede exponer datos sensibles innecesariamente y genera pérdida de tiempo durante la depuración y desarrollo.
* Solo los consumos públicos en donde lo requieran deben ser autenticados.

✅ Correcto:
```bash
// Servicio local de frontend se comunica con backend local sin autenticación
axios.get("http://localhost:3000/api/data");
```

❌ Incorrecto:
```bash
// Frontend local intentando autenticarse con backend local
axios.get("http://localhost:3000/api/data", {
  headers: {
    Authorization: "Bearer token-local"
  }
});
```

# ⛔ Tareas Programadas
* Queda prohibido utilizar APIs para implementar cronjobs.
Particularmente, no se permite el uso de la librería node-cron ni similares con este fin.

✅ Correcto:
```bash
# Cronjob configurado desde el sistema operativo o infraestructura DevOps
0 0 * * * /usr/bin/node /app/scripts/actualizar-contactos.js
```

❌ Incorrecto:
```bash
// Uso de node-cron dentro de la aplicación (prohibido)
const cron = require("node-cron");

cron.schedule("0 0 * * *", () => {
  actualizarContactos();
});
```

# 🛑 Control de Ramas
* Está terminantemente prohibido hacer commits directos a las ramas `main` y `develop`.
Todo cambio debe pasar por el flujo de Pull Request, con revisión y validación de pruebas, conforme a las políticas definidas en la sección de [Control de Cambios](https://github.com/asincode-sas/wiki/wiki/Control-de-Cambios).

✅ Correcto:
```bash
git checkout -b feature/login-validations
# Se realiza el trabajo
git add .
git commit -m "feat: validaciones en login"
git push origin feature/login-validations
# Luego se crea un Pull Request hacia develop
```

❌ Incorrecto:
```bash
git checkout main
# Se hacen cambios directamente
git add .
git commit -m "fix: error en producción"
git push origin main  # ❌ Esto está terminantemente prohibido
```

# 🧾 Convención de nombres de variables

* Los nombres de variables deben ser claros y precisos.
* Se debe evitar el uso de sufijos redundantes o términos innecesarios.

✅ Correcto:
```bash
const cantidadUsuarios = 5;
const nombreCliente = "Juan";
const fechaNacimiento = "1990-01-01";
const productosActivos = ["item1", "item2"];
```

❌ Incorrecto:
```bash
const usuariosCantidad = 5; // Inversión innecesaria de orden lógico
const clienteNombreVariable = "Juan"; // Redundante
const fechaNacimientoDate = "1990-01-01"; // Sufijo innecesario
const listaDeProductosActivosArray = ["item1", "item2"]; // Doble redundancia
```

