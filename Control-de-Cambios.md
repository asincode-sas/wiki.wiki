# 📝 Control de Cambios

Esta sección establece los lineamientos para mantener un historial de cambios claro, consistente y de alta calidad en el repositorio, asegurando la trazabilidad y mantenibilidad del código.

## ✅ Commits

- Se debe realizar **al menos un commit diario** durante el desarrollo activo.
- Cada commit debe seguir la convención establecida en la sección [Flujo de ramas con git](https://github.com/asincode-sas/wiki/wiki/Flujo-de-ramas-con-git)
- Se recomienda que cada commit represente un cambio lógico y autocontenible.

## 🔄 Pull Requests (PR)

Todo Pull Request debe cumplir con los siguientes requisitos para ser considerado para revisión:

- **Máximo 30 archivos modificados.**
- Debe incluir **pruebas unitarias** que validen el comportamiento esperado de las nuevas funcionalidades o correcciones.
- El PR debe alcanzar un **mínimo de 90% de coverage** de pruebas.
- El código debe compilar correctamente y pasar todas las pruebas existentes antes de ser enviado a revisión.

## 🧪 Estructura de pruebas

- Todas las pruebas deben ubicarse dentro de la carpeta raíz `test/`.
- Se recomienda seguir una estructura que refleje los módulos de la aplicación. Ejemplo:

```bash
test/
├── servicios/
│   └── usuario.spec.js
├── componentes/
│   └── login.spec.jsx
└── utils/
    └── formateador-fechas.spec.js
```

Las pruebas deben ser:

- Claras y legibles.
- Independientes entre sí.
- Replicables en cualquier entorno de desarrollo.

Se recomienda usar herramientas de cobertura para verificar el porcentaje alcanzado.

# 📌 Notas

- Si tu proyecto aún no cuenta con la estructura de carpetas necesaria para las pruebas o la configuración básica, **siéntete libre de realizar los ajustes correspondientes**.

- Los pull requests que no cumplan con estos estándares podrán ser **rechazados automáticamente sin revisión previa**, salvo aquellos que hayan sido exceptuados con antelación.