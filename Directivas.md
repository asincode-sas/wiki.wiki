# 📚 Directivas
Esta sección establece reglas fundamentales para garantizar la seguridad, consistencia y eficiencia en el desarrollo del proyecto. El incumplimiento de estas directivas puede conllevar a la reversión de cambios, bloqueo de ramas, llamados de atención o sanciones por parte del equipo responsable.

# 🚫 Restricciones de Consumo de API
* Está prohibido el consumo directo de la API de Zoho desde el frontend.
Cualquier integración debe realizarse a través de una API intermedia con mecanismos de caché o configuraciones equivalentes que garanticen la seguridad y el rendimiento.

# 🔒 Autenticación y Seguridad
* Servicios ejecutados localmente no deben autenticarse entre sí (local con local).
Esta práctica puede exponer datos sensibles innecesariamente y genera pérdida de tiempo durante la depuración y desarrollo.

# ⛔ Tareas Programadas
* Queda prohibido utilizar APIs para implementar cronjobs.
Particularmente, no se permite el uso de la librería node-cron ni similares con este fin. Para tareas programadas, se deben seguir los lineamientos establecidos por el equipo DevOps.

# 🛑 Control de Ramas
* Está terminantemente prohibido hacer commits directos a las ramas `main` y `develop`.
Todo cambio debe pasar por el flujo de Pull Request, con revisión y validación de pruebas, conforme a las políticas definidas en la sección de [Control de Cambios](https://github.com/asincode-sas/wiki/wiki/Control-de-Cambios).