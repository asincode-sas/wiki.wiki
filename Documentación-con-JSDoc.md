# Guía de Documentación de Funciones con JSDoc

La documentación con [JSDoc](https://jsdoc.app/) es un **estándar obligatorio** para **todas las funciones, clases y métodos** en JavaScript y Node.js. Esto incluye funciones tradicionales, flechas (`arrow functions`), anónimas y métodos dentro de clases.

Su uso mejora la comprensión del código, facilita el mantenimiento y permite que otros desarrolladores trabajen de forma más eficiente.

---

## 1. Formato Básico

Cada función debe incluir:

- Una descripción clara de su propósito.
- Todos los parámetros con sus tipos y descripciones.
- El valor retornado (o `void` si no retorna nada).
- **Al menos un ejemplo de uso.**

```js
/**
 * Descripción breve de la función.
 *
 * @param {Tipo} nombre - Descripción del parámetro.
 * @returns {Tipo} Descripción del valor retornado.
 * @example
 * // ejemplo de uso aquí
 */
function ejemplo(parametro) {
  return parametro;
}
```

## 2. Etiquetas más comunes en JSDoc

|Etiqueta       | Descripción|
|---------------|-----------------------------------|
| `@param`      | Define un parámetro de la función.|
| `@returns`    | Indica el valor que devuelve la función.|
| `@return`     | Sinónimo de `@returns`|
| `@throws`     | Explica los errores que puede lanzar la función.|
| `@exception`  | Sinónimo de `@throws`|
| `@example`    | Proporciona un ejemplo de uso.|
| `@deprecated` | Indica que la función está deprecada.|
| `@author`     | Nombre del desarrollador.|

## 3. Ejemplo de Documentación Completa

```javascript
/**
 * Suma dos números.
 *
 * @param {number} a - Primer número a sumar.
 * @param {number} b - Segundo número a sumar.
 * @returns {number} La suma de ambos números.
 * @example
 * const resultado = sumar(2, 3); // 5
 */
function sumar(a, b) {
  return a + b;
}
```

## 4. Documentar Funciones Asíncronas

Cuando una función devuelve una promesa, usa `@returns {Promise<Tipo>}:`

```javascript
/**
 * Obtiene datos desde una API.
 *
 * @async
 * @returns {Promise<Object>} Los datos obtenidos.
 */
async function obtenerDatos() {
  const respuesta = await fetch('https://api.example.com/data');
  return respuesta.json();
}
```

## 5. Funciones flecha

```javascript
/**
 * Multiplica dos números.
 *
 * @param {number} a - Primer número.
 * @param {number} b - Segundo número.
 * @returns {number} Resultado de la multiplicación.
 * @example
 * const resultado = multiplicar(4, 2); // 8
 */
const multiplicar = (a, b) => a * b;
```

## 6. Clases y Métodos

```javascript
/**
 * Representa un usuario.
 */
class Usuario {
  /**
   * Crea una nueva instancia de Usuario.
   *
   * @param {string} nombre - Nombre del usuario.
   */
  constructor(nombre) {
    this.nombre = nombre;
  }

  /**
   * Retorna el nombre del usuario.
   *
   * @returns {string} Nombre del usuario.
   * @example
   * const user = new Usuario('Ana');
   * user.obtenerNombre(); // 'Ana'
   */
  obtenerNombre() {
    return this.nombre;
  }
}
```

## 7. Funciones Anónimas (Ej. callbacks)

```javascript
/**
 * Ejecuta una operación sobre cada elemento.
 *
 * @param {number[]} lista - Lista de números.
 * @param {function(number): void} callback - Función que se ejecuta por cada número.
 * @example
 * recorrer([1, 2, 3], (n) => console.log(n));
 */
function recorrer(lista, callback) {
  lista.forEach(callback);
}
```

## 8. Estándar obligatorio

Todas las funciones, clases y métodos deben incluir al menos un @example en su bloque de JSDoc.
Este ejemplo debe mostrar claramente cómo se usa el código documentado.

¿Por qué es obligatorio?

- Ayuda a otros a entender rápidamente la intención del código.

- Sirve como mini test o referencia visual.

- Facilita la generación de documentación automática útil y legible.

## 9. Buenas Prácticas

✅ Usa descripciones claras y específicas.

✅ Declara correctamente los tipos (number, string, boolean, Object, etc.).

✅ Usa @returns {void} si la función no devuelve nada.

✅ Agrega siempre al menos un @example.

✅ Actualiza la documentación si cambia la lógica.

✅ Evita ejemplos genéricos como ejemplo(1) si puedes dar uno real.