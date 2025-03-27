# Guía de Documentacion de Funciones con JSDoc

La documentación de funciones en JavaScript y Node.js con JSDoc es un **estándar obligatorio para todas las funciones**. Su uso mejora la comprensión del código, facilita el mantenimiento y proporciona ayuda a otros desarrolladores. Sigue esta guía para estandarizar la documentación de tus funciones.

## 1. Formato Básico de JSDoc

Cada función debe tener una descripción clara de su propósito, los parámetros que recibe y el valor que devuelve. La sintaxis básica es:

```javascript
/**
 * Descripción breve de la función.
 *
 * @param {Tipo} nombre - Descripción del parámetro.
 * @returns {Tipo} Descripción del valor de retorno.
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

## 5. Documentar Clases y Métodos

```javascript
/**
 * Representa un usuario.
 */
class Usuario {
  /**
   * Crea un nuevo usuario.
   *
   * @param {string} nombre - Nombre del usuario.
   */
  constructor(nombre) {
    this.nombre = nombre;
  }

  /**
   * Obtiene el nombre del usuario.
   *
   * @returns {string} El nombre del usuario.
   */
  obtenerNombre() {
    return this.nombre;
  }
}
```

## 6. Buenas Prácticas

* Usa descripciones claras y concisas.

* Especifica el tipo de dato correctamente.

* Proporciona ejemplos de uso.

* Mantén la documentación actualizada.

Siguiendo esta guía, mejorarás la calidad y mantenibilidad de tu código!! 🚀

