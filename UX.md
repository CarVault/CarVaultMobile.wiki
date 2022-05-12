# Inicio de sesion

En vez de tener solamente el formulario clasico para iniciar sesion, se introduce la posibilidad de iniciar sesion conectandose con servicios de terceros, como Facebook, Twitter o Google.
En un principio solo se implementa la integracion con Google, pero se abre la posibilidad de integrar otros en el futuro.

# Perfil de usuario
Esta es la primera pantalla que se muestra al iniciar sesion.
Se puede navegar por ella perfectamente con un solo pulgar, tanto el derecho como el izquierdo: el usuario se puede mover entre las dos pestanas (cars y transactions) deslizando el dedo hacia derecha e izquierda, y deslizando hacia arriba y abajo para recorrer las listas de coches y transacciones. Si se pulsa en un elemento, se abre en detalle (tanto de coche como de transaccion), y se vuelve al perfil pulsando el boton de retroceder en la barra de navegacion inferior.

El boton de Editar Perfil es accesible de forma natural con el pulgar derecho, pero no con el izquierdo. No obstante, no es un problema ya que la funcionalidad que implementa (editar los datos del usuario) se espera que sea empleada de manera muy esporadica.

### Mejoras que se plantean

En las pantallas de detalle, tanto de coches como de transacciones, se plantea incorporar un gesto para volver a la pantalla anterior. El gesto mas intuitivo para esta tarea es deslizar el dedo de derecha a izquierda.

Incorporar animaciones a las transiciones entre las pantallas del Perfil de usuario y las accesibles desde el mismo, para dar sensacion de fluidez al usuario.

# Menu

El menu se puede abrir y cerrar mediante el gesto de deslizar el dedo de derecha a izquierda (abrir) y de izquierda a derecha (cerrar). Los botones del menu son accesibles con ambos pulgares, aunque con mas facilidad con el pulgar izquierdo.

# Buscar vehiculo y transferir vehiculo

Estas dos pantallas incorporan elementos que abren un teclado, por lo que su uso mas natural es sujetando el telefono movil con ambas manos para poder escribir.

# Opciones y ajustes

Se pretende implementar la funcionalidad para que la aplicacion tenga dos modos: Claro y oscuro. 
Dado que muchos dispositivos modernos incluyen esta opcion en las preferencias del sistema, la opcion por defecto sera la del propio dispositivo, pero se dara al usuario la posibilidad de modificarla si lo desea.
Tambien se tendran en cuenta las preferencias del sistema para otro tipo de configuraciones, como el tipo y tamano de las fuentes.