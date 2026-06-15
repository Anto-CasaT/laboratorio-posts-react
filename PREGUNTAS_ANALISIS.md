# Preguntas de análisis

## 1. ¿Para qué sirve useState en este laboratorio?

`useState` se utiliza para almacenar y actualizar información dentro de los componentes. En este laboratorio permite gestionar el contenido de los formularios, la lista de publicaciones, los mensajes de error, el estado de carga y el texto del buscador.

## 2. ¿Por qué usamos useEffect para cargar las publicaciones?

Se utiliza `useEffect` para ejecutar la carga de publicaciones cuando el componente se monta por primera vez. De esta forma, los datos se obtienen automáticamente desde la API sin necesidad de que el usuario realice ninguna acción.

## 3. ¿Qué diferencia hay entre api.js y postService.js?

`api.js` contiene la configuración general de Axios, como la URL base y el tiempo de espera. Por otro lado, `postService.js` contiene las funciones específicas relacionadas con las publicaciones, como obtener, crear y eliminar registros.

## 4. ¿Por qué separamos la lógica en un custom hook?

La lógica se separa en un custom hook para mejorar la organización del código y facilitar su reutilización. Esto permite que el componente visual se enfoque únicamente en mostrar información mientras que el hook administra los datos y las operaciones.

## 5. ¿Qué hace setPosts(datos.slice(0, 10))?

La instrucción toma únicamente los primeros diez elementos obtenidos desde la API y los almacena en el estado `posts`. Esto evita mostrar una cantidad excesiva de publicaciones en la interfaz.

## 6. ¿Qué hace filter cuando eliminamos una publicación?

El método `filter` crea un nuevo arreglo excluyendo la publicación cuyo identificador coincide con el seleccionado para eliminar. De esta manera se actualiza la lista mostrada sin modificar directamente el arreglo original.

## 7. ¿Qué ocurre si la API no responde?

Si ocurre un error durante la comunicación con la API, se ejecuta el bloque `catch` y se almacena un mensaje de error en el estado correspondiente. Posteriormente, la interfaz muestra dicho mensaje al usuario.

## 8. ¿Por qué se usa preventDefault() en el formulario?

Se utiliza `preventDefault()` para evitar que el formulario recargue la página al enviarse. Esto permite que React procese la información de forma dinámica sin perder el estado actual de la aplicación.

## 9. ¿Qué ventaja tiene Axios frente a escribir todo directamente con fetch?

Axios simplifica las peticiones HTTP mediante una sintaxis más sencilla, permite configurar una URL base, manejar tiempos de espera y facilita el tratamiento de respuestas y errores en comparación con `fetch`.

## 10. ¿Qué parte del proyecto se encarga de la interfaz visual?

La interfaz visual se encuentra principalmente en el componente `GestorPosts.jsx`, que contiene el formulario, la lista de publicaciones y los botones de interacción. Además, los estilos visuales son definidos en el archivo `index.css`.
