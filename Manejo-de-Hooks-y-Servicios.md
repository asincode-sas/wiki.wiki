# Cuándo usar Hooks vs. Servicios

En esta sección, usamos dos patrones principales para separar responsabilidades:

📁 `hooks/`: lógica reactiva de React (estado, efectos, dependencias).

📁 `services/`: lógica imperativa y reutilizable que interactúa con APIs, sin depender de React.

## Uso de hooks

✅ Usa un hook (`useX`) cuando:

- Necesitas estado local, `useEffect`, `useMemo`, etc.

- Estás reaccionando a cambios o ciclos de vida.

- Es parte de la UI y necesita acceder al contexto de React (como router, auth, etc.).

### Ejemplos

#### 📌 Ejemplo: Hook para traer usuarios con loading y error

📄 `~/src/hooks/useUsuarios.jsx`

```javascript
import { useState, useEffect } from 'react';
import { getUsuarios } from '../services/usuarioService';

export const useUsuarios = () => {
  const [usuarios, setUsuarios] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    getUsuarios()
      .then(setUsuarios)
      .catch(setError)
      .finally(() => setLoading(false));
  }, []);

  return { usuarios, loading, error };
};
```

#### 📌 Ejemplo: Hook reactivo por userId

```javascript
import { useState, useEffect } from 'react';
import { getUsuarioPorId } from '../services/usuarioService';

export const useUsuarioPorId = (userId) => {
  const [usuario, setUsuario] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!userId) return;

    setLoading(true);
    getUsuarioPorId(userId)
      .then(setUsuario)
      .catch(setError)
      .finally(() => setLoading(false));
  }, [userId]);

  return { usuario, loading, error };
};
```

### 🚫 Casos inválidos

### Ejemplo inválido: solo lógica pura sin necesidad de React

```javascript
// NO debe ser un hook: no usa nada de React
export const useCalcularIVA = (monto) => {
  return monto * 0.21;
};
```

Esto no necesita ser un hook, porque no tiene estado ni efectos. Se puede escribir como una simple función de utilidad: 

```javascript
export const calcularIVA = (monto) => monto * 0.21;
```

Y debería ir en `~/src/utils/` o `~/src/services/` si es más complejo.

🧠 Regla práctica:

> Si tu "hook" no usa `useState`, `useEffect`, `useMemo`, `useContext`, etc., entonces no debería ser un hook. Probablemente sea solo una función.

## Uso de servicios

✅ Usa un servicio (`XService`) cuando:

- Solo necesitas ejecutar código *una vez*, sin estado ni reactividad.

- Es un acceso a API, base de datos, o lógica pura.

- Puede ser reutilizado en un hook, un componente, o en tests.

### 📌 Ejemplo: Servicio para crear un usuario

📄 `~/src/services/usuarioService.js`

```javascript
import axios from 'axios';

export const crearUsuario = async (usuario) => {
  const response = await axios.post('/api/usuarios', usuario);
  return response.data;
};
```

## Hooks vs Servicios

🧪 ¿Hook o servicio? Preguntas para decidir:

## 🤔 Preguntas para decidir: ¿Hook o Servicio?

| Pregunta                                                                 | 🪝 Hook (`useX`) | 🛠️ Servicio (`XService`) |
|--------------------------------------------------------------------------|------------------|---------------------------|
| ¿Necesita manejar estado local (por ejemplo `useState`, `useEffect`)?    | ✅               | ❌                        |
| ¿Depende del ciclo de vida del componente?                               | ✅               | ❌                        |
| ¿Debe reaccionar a cambios de parámetros (como `userId`, paginación)?    | ✅               | ❌                        |
| ¿Es una llamada simple o directa a una API?                              | ❌               | ✅                        |
| ¿Debe ser reutilizable fuera de React (ej: en tests o en backend)?       | ❌               | ✅                        |
| ¿Debe poder usarse dentro de otro hook o componente React?               | ✅               | ✅                        |
| ¿Contiene solo lógica de negocio o acceso a datos, sin UI?              | ⚠️ (solo si está encapsulado) | ✅             |
| ¿Debe reaccionar a cambios del router, contexto, o eventos de la UI?     | ✅               | ❌                        |

> ❓ ¿Qué significa “solo si está encapsulado”? Significa que la lógica de negocio sin UI (por ejemplo: validaciones, formateo de datos, cálculos, reglas) puede estar en un hook, pero solo si ese hook encapsula esa lógica dentro de un comportamiento reactivo.





