Este es un artículo de la página oficial de React "[You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)" enfocado en explicar
por qué a veces no es necesario usar `useEffect` para manejar ciertos casos en React, y cómo podemos resolver esos casos de manera más sencilla.

## Antes de empezar
Hay casos donde sí es necesario usar `useEffect`, entre ellos:

- Manipulación del DOM que no se puede hacer durante el renderizado.
- Suscripción a APIs del navegador, como eventos de scroll o resize.
- Mantener un widget de jQuery sincronizado (raro caso).
- Sincronizar resultados de búsqueda con la query actual.

> [!NOTE]
> Sincronizar un socket con `useEffect` solía ser la forma estándar de hacerlo, pero con la introducción de `useSyncExternalStore` en React 18, ahora es posible sincronizar un socket sin necesidad de un efecto.

## El problema
En React, `useEffect` se utiliza comúnmente para manejar efectos secundarios, como la manipulación del DOM, la suscripción
a eventos o la realización de llamadas a APIs. Sin embargo, a veces los desarrolladores pueden usar `useEffect` para resolver
problemas que podrían ser manejados de manera más simple sin necesidad de un efecto. Por ejemplo:

### Petición de datos
```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [userData, setUserData] = useState(null);

  useEffect(() => {
    fetch(`/api/user/${userId}`)
      .then(response => response.json())
      .then(data => setUserData(data));
  }, [userId]);

  if (!userData) {
    return <div>Loading...</div>;
  }

  return (
    <div>
      <h1>{userData.name}</h1>
      <p>{userData.email}</p>
    </div>
  );
}
```

En este ejemplo, se está utilizando `useEffect` para realizar una petición de datos cada vez que el `userId` cambia. Sin embargo,
en React 19, con la introducción de `use` y `Suspense`, podemos manejar esta situación de manera más sencilla sin necesidad de un efecto.

```jsx
import { use, Suspense } from 'react';

function fetchUserData(userId) {
  return fetch(`/api/user/${userId}`)
    .then(response => response.json());
}

function UserProfile({ userId }) {
  const userData = use(fetchUserData(userId));

  return (
    <Suspense fallback={<div>Loading...</div>}>
      <div>
        <h1>{userData.name}</h1>
        <p>{userData.email}</p>
      </div>
    </Suspense>
  );
}
```

### Transformación o renderizado de datos
Otro caso común es cuando queremos transformar o renderizar datos basados en props. A menudo, los desarrolladores
pueden usar `useEffect` para actualizar el estado con los datos transformados, pero esto puede ser innecesario.

```jsx
import { useState, useEffect } from 'react';

function UserList({ users }) {
  const [userNames, setUserNames] = useState([]);

  useEffect(() => {
    const names = users.map(user => user.name);
    setUserNames(names);
  }, [users]);

  return (
    <ul>
      {userNames.map(name => (
        <li key={name}>{name}</li>
      ))}
    </ul>
  );
}
```

En este ejemplo poco probable de ver en un entorno real, se está utilizando `useEffect` para transformar los datos
de `users` a `userNames`. Sin embargo, esto puede ser resuelto de manera más sencilla sin necesidad de un efecto:

```jsx
function UserList({ users }) {
  const userNames = users.map(user => user.name);

  return (
    <ul>
      {userNames.map(name => (
        <li key={name}>{name}</li>
      ))}
    </ul>
  );
}
```

### Actualizar estado basado en props u otros estados
Suponte que tienes dos variables de estado, `count` y `doubleCount`, y quieres que `doubleCount` siempre sea el
doble de `count`. Podrías usar `useEffect` para actualizar `doubleCount` cada vez que `count` cambie:

```jsx
import { useState, useEffect } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const [doubleCount, setDoubleCount] = useState(0);

  useEffect(() => {
    setDoubleCount(count * 2);
  }, [count]);
}
```

Sin embargo, esto puede ser resuelto de manera más sencilla sin necesidad de un efecto usando una variable derivada:

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const doubleCount = count * 2; // Se actualiza automáticamente cada vez que count cambia
}
```

### Cachear cálculos costosos
Si tienes un componente que renderice una lista de tareas y pasas como props una función para filtrar las tareas, podrías
usar `useEffect` para cachear el resultado del filtrado cada vez que las tareas o el filtro cambien:

```jsx
import { useState, useEffect } from 'react';

function TaskList({ tasks, filter }) {
  const [filteredTasks, setFilteredTasks] = useState([]);

  useEffect(() => {
    setFilteredTasks(getFilteredTasks(tasks, filter));
  }, [tasks, filter]);
}
```

Esto es innecesario e ineficiente, ya que el filtrado se puede realizar directamente en el renderizado sin necesidad de un efecto:

```jsx
function TaskList({ tasks, filter }) {
  const filteredTasks = getFilteredTasks(tasks, filter);
}
```

### Resetear todo el estado cuando los props cambian
El componente `ProfilePage` recibe un `userId` como prop y tiene varios estados relacionados con el usuario, como
`userData`, `posts`, y `comments`. Podrías usar `useEffect` para resetear todos estos estados cada vez que el `userId` cambie:

```jsx
import { useState, useEffect } from 'react';

function ProfilePage({ userId }) {
  const [userData, setUserData] = useState(null);
  const [posts, setPosts] = useState([]);
  const [comments, setComments] = useState([]);

  useEffect(() => {
    setUserData(null);
    setPosts([]);
    setComments([]);
  }, [userId]);
}
```

En lugar de usar un efecto para resetear el estado, al momento de renderizar el componente, pasa como segundo
prop el `userId` como `key` al componente, lo que hará que React recree el componente completamente cada vez que
el `userId` cambie, reseteando automáticamente todo el estado:

```jsx
function ProfilePage({ userId }) {
  return (
    <Profile key={userId} userId={userId} />
  );
}

function Profile({ userId }) {
  // Este y cualquier otro estado dentro de este componente se reseteará automáticamente cada vez que el userId cambie
  const [userData, setUserData] = useState(null);
  const [posts, setPosts] = useState([]);
  const [comments, setComments] = useState([]);
}
```

Normalmente, React preservaría el estado cuando el mismo componente se renderiza en el mismo lugar. Al pasar el
`userId` como `key`, le estás diciendo a React que trate cada `userId` como un componente completamente nuevo, recreando
el DOM y reseteando el estado del componente y todos sus hijos.

### Ajustar algún estado cuando un prop cambia
Algunas veces, querrás resetear o ajustar una parte del estado cuando un prop cambia, pero no todo.

Este componente `List` recibe una lista de `items` como prop, y mantiene el item seleccionado en la variable de estado `selectedItem`.
Querrías resetear el `selectedItem` a `null` cada vez que la lista de `items` reciba una nueva lista.

```jsx
import { useState, useEffect } from 'react';

function List({ items }) {
  const [isReversed, setIsReversed] = useState(false);
  const [selectedItem, setSelectedItem] = useState(null);

  useEffect(() => {
    setSelectedItem(null);
  }, [items]);
}
```

Esto no es ideal. Cada que la lista de `items` cambie, el componente y sus hijos re-renderizarán con un estado desincronizado, donde `isReversed` se mantendrá igual pero `selectedItem` se reseteará a `null`. Esto puede causar problemas de UI, como que el item seleccionado desaparezca repentinamente sin que el usuario entienda por qué.

En lugar de usar un efecto para resetear el estado, ajusta el estado durante el renderizado:

```jsx
function List({ items }) {
  const [isReversed, setIsReversed] = useState(false);
  const [selectedItem, setSelectedItem] = useState(null);

  const [prevItems, setPrevItems] = useState(items);
  if (prevItems !== items) {
    setSelectedItem(null);
    setPrevItems(items);
  }
}
```

A simple vista, esto puede parecer un poco extraño, pero es una forma efectiva de mantener el estado sincronizado con
los props sin necesidad de un efecto. Cada vez que `items` cambie, el componente detectará el cambio durante el renderizado
y reseteará `selectedItem` a `null`, manteniendo el estado sincronizado con los props.

Otra forma mucho más eficiente sería almacenando el ID del item seleccionado en lugar del item completo:

```jsx
function List({ items }) {
  const [isReversed, setIsReversed] = useState(false);
  const [selectedId, setSelectedId] = useState(null);

  // Estado derivado...
  const item = items.find(item => item.id === selectedId) ?? null;
}
```

Ya no hay necesidad de ajustar el estado cuando `items` cambie, porque el estado `selectedId` se mantiene igual,
y el item seleccionado se calcula dinámicamente durante el renderizado. Esto hace que el estado
esté siempre sincronizado con los props sin necesidad de un efecto.

### Compartir lógica entre event handlers
Digamos que tienes una página de producto con dos botones: "Agregar al carrito" y "Comprar ahora". Querrías notificar al usuario mediante
un toast que el producto escogido se ha agregado al carrito (independientemente de la acción). Llamarlo en ambas funciones puede resultar
en código repetitivo, así que podrías ser tentado a usar `useEffect` para mostrar el toast cada vez que el usuario agregue un producto al carrito:

```jsx
import { useEffect } from 'react';

function ProductPage({ product, addToCart }) {
  useEffect(() => {
    if (product.isInCart) {
      showToast(`${product.name} has been added to your cart!`);
    }
  }, [product]);

  const handleAddToCart = () => addToCart(product);

  const handleCheckout = () => {
    addToCart(product);
    navigateTo('/checkout');
  };
}
```

Este efecto es innecesario y posiblemente pueda causar bugs. Por ejemplo: digamos que tu app "recuerda" el carrito
en cada recarga de la página, el toast se mostraría cada vez que el usuario recargue la página. Esto es porque `product.isInCart`
sería `true` cada vez que el componente se renderice, no solo cuando el usuario agregue el producto al carrito.

Lo más eficiente en este caso sería extraer la lógica compartida en una función separada y llamarla directamente en ambos event handlers:

```jsx
function ProductPage({ product, addToCart }) {
  const buyProduct = () => {
    addToCart(product);
    showToast(`${product.name} has been added to your cart!`);
  };

  const handleAddToCart = () => buyProduct();

  const handleCheckout = () => {
    buyProduct();
    navigateTo('/checkout');
  };
}
```

### Enviar una petición POST
Este componente `Form` envía dos tipos de peticiones POST. Envía un evento de analítica cada que se monta, y
cuando el usuario envía la información del formulario al endpoint `/api/auth/register`:

```jsx
function Form() {
  const [data, setData] = useState({ firstName: '', lastName: '' });

  // Buen uso de useEffect: Cada que se monta el componente, se envía un evento de analítica para registrar la visita al formulario
  useEffect(() => {
    post('/analytics/event', { eventName: 'visit_form' });
  }, []);

  const [jsonToSubmit, setJsonToSubmit] = useState(null);
  useEffect(() => {
    if (jsonToSubmit !== null) {
      post('/api/register', jsonToSubmit);
    }
  }, [jsonToSubmit]);

  function handleSubmit(e) {
    e.preventDefault();
    setJsonToSubmit(data);
  }
  // ...
}
```

La petición `/api/auth/register` no es causada por el formulario siendo mostrado al usuario, solo necesitas
enviar la petición en un momento en específico: cuando el usuario envía el formulario.

Maneja la petición directamente en el event handler del formulario, sin necesidad de un efecto:

```jsx
function Form() {
  const [data, setData] = useState({ firstName: '', lastName: '' });

  useEffect(() => {
    post('/analytics/event', { eventName: 'visit_form' });
  }, []);

  function handleSubmit(e) {
    e.preventDefault();
    post('/api/register', data);
  }
  // ...
}
```

### Cadena de computaciones

Algunas veces puedes sentirte tentado a usar efectos que ajusten cada uno una pieza de estado basada en otro estado:

```jsx
function Game() {
  const [card, setCard] = useState(null);
  const [goldCardCount, setGoldCardCount] = useState(0);
  const [round, setRound] = useState(1);
  const [isGameOver, setIsGameOver] = useState(false);

  useEffect(() => {
    if (card !== null && card.gold) {
      setGoldCardCount(c => c + 1);
    }
  }, [card]);

  useEffect(() => {
    if (goldCardCount > 3) {
      setRound(r => r + 1)
      setGoldCardCount(0);
    }
  }, [goldCardCount]);

  useEffect(() => {
    if (round > 5) {
      setIsGameOver(true);
    }
  }, [round]);

  useEffect(() => {
    toast.victory('Good game!');
  }, [isGameOver]);

  function handlePlaceCard(nextCard) {
    if (isGameOver) {
      throw Error('Game already ended.');
    } else {
      setCard(nextCard);
    }
  }

  // ...
}
```

Hay dos problemas con este código:

1. Es muy ineficiente: El componente (y sus hijos) tienen que re-renderizar entre cada `set` en la cadena. En el caso de arriba, en el peor caso (`setCard` -> render -> `setGoldCardCount` -> render -> `setRound` -> render -> `setIsGameOver` -> render), hay al menos 3 re-renderizados innecesarios.
2. Incluso si no fuera lento, mientras más tu código evoluciona, te puedes encontrar casos donde la cadena que escribiste ya no cumpla con los requerimientos. Imagina agregar una forma de ver un historial de movimientos. Lo harías actualizando cada variable de estado a un valor del pasado. Sin embargo, establecer el estado de `card` a un valor del pasado activaría la cadena de efectos, cambiando el estado que muestras. Dicho código es frágil y propenso a bugs.

En este caso, es mejor calcular lo que puedas durante el renderizado y ajustar el estado en event handlers:

```jsx
function Game() {
  const [card, setCard] = useState(null);
  const [goldCardCount, setGoldCardCount] = useState(0);
  const [round, setRound] = useState(1);

  const isGameOver = round > 5;

  function handlePlaceCard(nextCard) {
    if (isGameOver) throw Error('Game already ended.');

    setCard(nextCard);
    if (nextCard.gold) {
      if (goldCardCount < 3) {
        setGoldCardCount(goldCardCount + 1);
      } else {
        setGoldCardCount(0);
        setRound(round + 1);
        if (round === 5) toast.victory('Good game!');
      }
    }
  }

  // ...
}
```

### Inicializar la aplicación
En algunos casos, hay lógica que solo quieres ejecutar una vez, cuando la aplicación se inicia. Quizás te sientas tentado a poner
un `useEffect` en el componente raíz de tu aplicación.

```jsx
import { useEffect } from 'react';

function App() {
  useEffect(() => {
    loadBrowserPreferences();
    checkAuthToken();
  }, []);
}
```

Sin embargo, notarás que esto se ejecuta dos veces en desarrollo, pudiendo causar problemas. Por ejemplo: Podría invalidar el
token de autenticación cada vez que recargas la página, o podría cargar las preferencias del navegador dos veces, lo que no es ideal.

Dos formas de abordar el problema serían poner una variable global para asegurarte de que la lógica solo se ejecute una vez:

```jsx
let hasInitialized = false;

function App() {
  useEffect(() => {
    if (!hasInitialized) {
      loadBrowserPreferences();
      checkAuthToken();
      hasInitialized = true;
    }
  }, []);
}
```

...o ejecutarla durante la inicialización del módulo, fuera del componente:

```jsx
if (typeof window !== 'undefined') {
  loadBrowserPreferences();
  checkAuthToken();
}

function App() {
  // ...
}
```

> [!NOTE]
> Código top-level se ejecuta una vez que el componente es importado, incluso si no termina siendo renderizado. Para evitar lentitud o
> comportamiento inesperado cuando importas componentes arbritrarios, no abuses de este patrón. Mantén inicialización app-wide en
> módulos como `App.jsx` o en el punto de entrada de tu aplicación.

### Notificar a componentes padre sobre cambios en el estado
Supongamos que haces un componente `Toggle` con un estado interno `isOn`. Hay varias formas de activarlo: Clickeando o arrastrando, y quieres notificar
al componente padre cada vez que el estado cambie, así que expones un prop `onChange` y lo llamas desde un `useEffect`.

```jsx
import { useState, useEffect } from 'react';

function Toggle({ onChange }) {
  const [isOn, setIsOn] = useState(false);

  useEffect(() => {
    onChange(isOn);
  }, [isOn, onChange])

  const handleClick = () => setIsOn(!isOn);

  const handleDragEnd = (e) => setIsOn(isCloserToRightEdge(e));

  // ...
}
```

Esto no es ideal. Cada vez que `isOn` cambie, el componente y sus hijos re-renderizarán con un estado desincronizado, donde `isOn`
se habrá actualizado pero el componente padre aún no habrá sido notificado del cambio. Esto puede causar problemas de UI, como que
el toggle cambie de estado pero el componente padre no actualice su UI en respuesta al cambio.

Elimina el efecto y actualiza ambos componentes dentro del mismo event handler:

```jsx
function Toggle({ onChange }) {
  const [isOn, setIsOn] = useState(false);

  const updateToggle = (nextIsOn) => {
    setIsOn(nextIsOn);
    onChange(nextIsOn);
  }

  const handleClick = () => updateToggle(!isOn);

  const handleDragEnd = (e) => updateToggle(isCloserToRightEdge(e));

  // ...
}
```

Con este acercamiento, ambos componentes actualizan su estado durante el evento. React une las actualizaciones de los
diferentes componentes juntos, y solo pasa una sola re-renderización.

Puedes incluso eliminar el estado interno del toggle y dejar que el componente padre controle el estado:

```jsx
function Toggle({ isOn, onChange }) {
  const handleClick = () => onChange(!isOn);

  const handleDragEnd = (e) => onChange(isCloserToRightEdge(e));

  // ...
}
```

"Subir el estado" le permite al componente tener control completo de `Toggle` al solo activar el estado del padre. Esto significa que el
componente padre tendrá más lógica que contener, pero habrá menos estados de que preocuparse.

### Pasar props al componente padre
El componente `Child` trae data de una API y la pasa al componente `Parent` usando un efecto:

```jsx
import { useState, useEffect } from 'react';

function Parent() {
  const [data, setData] = useState(null);

  return <Child onData={setData} />;
}

function Child({ onFetched }) {
  const data = useFetch('/api/data');

  useEffect(() => {
    if (data) onFetched(data);
  }, [data, onFetched]);
}
```

En React, la data fluye de arriba hacia abajo. Cuando el componente hijo actualiza el estado de su componente padre mediante efectos,
el flujo se vuelve difícil de seguir.

Ya que ambos necesitan la data, lo más eficiente sería que el componente padre se encargue de traer la data y pasarla al hijo como prop:

```jsx
function Parent() {
  const data = useFetch('/api/data');

  return <Child data={data} />;
}

function Child({ data }) {
  // ...
}
```

### Suscribirse a un store externo

Algunas veces, tus componentes necesitan suscribirse a data fuera del estado de React, que puede venir de una librería o de una API integrada del
navegador. Ya que la data puede cambiar sin el conocimiento de React, necesitas manualmente suscribir un componente.
Usualmente se hace con un efecto, por ejemplo:

```jsx
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(true);
  useEffect(() => {
    const updateState = () => setIsOnline(navigator.onLine);

    updateState();

    window.addEventListener('online', updateState);
    window.addEventListener('offline', updateState);
    return () => {
      window.removeEventListener('online', updateState);
      window.removeEventListener('offline', updateState);
    };
  }, []);
  return isOnline;
}

function ChatIndicator() {
  const isOnline = useOnlineStatus();
  // ...
}
```

Aquí, el componente se suscribe a un store de data externo, el `navigator.onLine` del navegador. Ya que esta API no existe en el servidor,
inicialmente el estado se establece a `true`. Cada que el store cambia en el navegador, el componente actualiza su estado.

Aunque es trabajo común de `useEffect`s, React ya tiene una API integrada de propósito para manejar este tipo de casos: `useSyncExternalStore`.

```jsx
function subscribe(callback) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

const useOnlineStatus = () =>
  useSyncExternalStore(
    subscribe, // React no se re-suscribirá mientras que pases la misma función
    () => navigator.onLine, // Cómo obtener el valor en el cliente
    () => true // Cómo obtener el valor en el servidor
  );

function ChatIndicator() {
  const isOnline = useOnlineStatus();
  // ...
}
```

Este acercamiento es menos propenso a errores que manualmente sincronizar data usando un efecto.