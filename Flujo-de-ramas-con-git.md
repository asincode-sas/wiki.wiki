# Manejo de Ramas y Commits en la Creación de Pull Requests (PR)

La siguiente información establece las directivas, estándares y buenas prácticas usadas en la compañía para el manejo de ramas en el desarrollo.

## Ramas principales

Sólo se permiten cambios en estas ramas por medio de PRs aprobados por el equipo supervisor.

- **main:** Contiene el código en producción y se usa para lanzar versiones estables. Se crean tags desde aquí para cada version publicada.

- **develop:** Contiene el código en desarrollo activo. Se unen aquí nuevas funcionalidades previamente validadas.

## Ramas secundarias

- **feature/*:** Se crea desde `develop` y se usa para desarrollar nuevas características. Luego de aprobadas en un PR se fusionan a la rama develop.

- **bugfix/*:** Se crea desde `develop` para corregir errores en el codigo de desarrollo. Se fusiona en `develop` nuevamente.

- **hotfix/*:** Se crea desde `main` para corregir errores críticos en producción. Se fusiona en `main` y `develop`. También se crea un nuevo tag al mezclar cambios en `main`.

## Convención de ramas

Formato: `tipo/descripción-corta`

- **tipo:** `feature/*`, `bugfix/*`, `hotfix/*`, `release/*`.

- **descripción:** En minúsculas separadas por guiones.

Ejemplo: `feature/autenticacion-usuario`

**Nota:** NO usar nombres genéricos, ni monosilabos en la descripción.

## Nomenclatura de Commits (Commitlint)

Formato: `tipo(alcance): mensaje`

Para más información ver la [convención de commits](https://commitlint.js.org/concepts/commit-conventions.html)

- **tipo:** se refiere al contenido del commit. 

- **feat:** Agrega una nueva feature.

- **fix:** Corrige un bug.

- **docs:** Cambios en la documentación.

- **style**: Cambios de formato sin afectar código

- **refactor:** Modifica la estructura del código sin cambiar su comportamiento.

- **perf:** Relacionado con optimización.

- **test:** Agrega o corrige pruebas.

- **build**: Cambios en el sistema de compilación o dependencias.

- **ci:** Configuración de herramientas de integración continua.

- **chore**: Cambios que no afectan el código fuente de la aplicación.

- **alcance:** dato opcional para dar información más detallada.

- **mensaje:**  una breve descripción del cambio.

Ejemplo:

```bash
git commit -m "fix(shopping-cart): corrige validación de los formularios"
```
Estas buenas prácticas permiten realizar un código limpio, organizado y escalable.
