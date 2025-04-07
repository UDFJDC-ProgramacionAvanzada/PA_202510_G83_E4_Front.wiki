# Detallar de historias de usuario  

**Detalla:** [Didier Stiveen Torres Gil]

---

### HU01 - Búsqueda de productos

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Búsqueda de productos | Como comprador, quiero buscar productos por nombre o categoría para encontrarlos fácilmente. |

**Criterios de aceptación**

- El sistema debe permitir ingresar texto en una barra de búsqueda.
- Los resultados deben coincidir con el nombre, categoría o descripción.
- Debe mostrar resultados relevantes de forma rápida.
- El buscador debe estar disponible en todas las páginas principales.

---

### HU02 - Filtros de búsqueda

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Filtros de búsqueda | Como comprador, quiero aplicar filtros a los resultados de búsqueda para encontrar productos que se ajusten a mis necesidades. |

**Criterios de aceptación**

- Deben incluirse filtros como precio, categoría, calificación y disponibilidad.
- El usuario debe poder aplicar varios filtros a la vez.
- Los resultados deben actualizarse automáticamente.
- Debe existir una opción para limpiar los filtros aplicados.

---

### HU03 - Vista detallada de productos

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Vista detallada de productos | Como comprador, quiero ver la información detallada de un producto para tomar una decisión de compra informada. |

**Criterios de aceptación**

- La página debe mostrar imágenes, descripción, precio, disponibilidad y valoraciones.
- Debe incluir información del vendedor y opciones de envío.
- El usuario debe poder agregar el producto al carrito desde esta vista.
- Debe ser accesible desde los resultados de búsqueda o la lista de productos.

---

### HU04 - Registro de vendedores

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Registro de vendedores | Como usuario, quiero registrarme como vendedor para poder publicar mis productos. |

**Criterios de aceptación**

- El formulario de registro debe solicitar información básica y datos del negocio.
- El sistema debe validar que el correo no esté registrado previamente.
- Se debe enviar una confirmación por correo electrónico.
- El vendedor debe poder completar su perfil después del registro.

---

### HU05 - Publicación de productos

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Publicación de productos | Como vendedor, quiero publicar productos con sus detalles para que los compradores puedan verlos y comprarlos. |

**Criterios de aceptación**

- El sistema debe permitir cargar nombre, imágenes, precio, stock y categoría.
- El vendedor debe poder editar o eliminar productos publicados.
- El producto debe mostrarse en el catálogo tras su publicación.
- Se debe validar que todos los campos requeridos estén completos antes de publicar.
---
**Detalla:** [Julian Esteban Valencia Vargas]


## HU06 - Registro de usuario

| Elemento              | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| **Registro de usuario** | Como usuario, quiero registrarme en la plataforma para poder comprar productos. |

### Criterios de aceptación
- El sistema debe permitir el ingreso de datos básicos (nombre, correo electrónico, contraseña).
- El sistema debe validar que el correo no esté registrado previamente.
- El usuario debe recibir una notificación de registro exitoso.
- La contraseña debe tener al menos 8 caracteres.

---

## HU07 - Chat entre compradores y vendedores

| Elemento                        | Descripción                                                                 |
|---------------------------------|-----------------------------------------------------------------------------|
| **Chat entre compradores y vendedores** | Como usuario, quiero enviar mensajes a los vendedores para resolver dudas.     |

### Criterios de aceptación
- El sistema debe permitir iniciar una conversación desde la vista del producto.
- Los mensajes deben mostrarse en tiempo real.
- El historial de conversación debe guardarse por usuario y producto.
- Solo usuarios registrados pueden utilizar el chat.

---

## HU08 - Filtrado y ordenamiento de productos

| Elemento                         | Descripción                                                                              |
|----------------------------------|------------------------------------------------------------------------------------------|
| **Filtrado y ordenamiento de productos** | Como comprador, quiero filtrar y ordenar productos para encontrar lo que necesito más rápido. |

### Criterios de aceptación
- El sistema debe permitir filtrar por categorías, precios y disponibilidad.
- El sistema debe permitir ordenar por precio, nombre y valoración.
- Los filtros deben poder combinarse.
- El listado de productos debe actualizarse sin necesidad de recargar la página.

---

## HU09 - Búsqueda de productos

| Elemento               | Descripción                                                                    |
|------------------------|--------------------------------------------------------------------------------|
| **Búsqueda de productos** | Como comprador, quiero buscar productos por categoría para encontrar lo que necesito. |

### Criterios de aceptación
- El sistema debe mostrar una barra de búsqueda accesible en todo momento.
- Debe permitir sugerencias mientras se escribe.
- La búsqueda debe ser funcional por nombre y categoría.
- Los resultados deben mostrarse ordenados por relevancia.

---

## HU10 - Calificación de productos

| Elemento                 | Descripción                                                                  |
|--------------------------|------------------------------------------------------------------------------|
| **Calificación de productos** | Como comprador, quiero calificar productos para ayudar a otros compradores. |

### Criterios de aceptación
- Solo usuarios que hayan comprado pueden calificar.
- El sistema debe permitir calificar con estrellas (1 a 5) y comentarios.
- Las calificaciones deben mostrarse públicamente en la página del producto.
- Se debe calcular y mostrar el promedio de calificaciones.


---
**Detalla:** [Dominic Felipe Robayo Devia]


### HU11 - Guardado de carrito de compras

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Guardado de carrito de compras | Como comprador, quiero que los productos que agregué al carrito se guarden aunque cierre sesión, para continuar mi compra más tarde. |

**Criterios de aceptación**

- Los productos agregados deben mantenerse en el carrito después de cerrar sesión.
- El sistema debe permitir visualizar y modificar el carrito al volver a iniciar sesión.
- El carrito debe actualizarse correctamente al agregar o eliminar productos.
- Debe respetarse la disponibilidad del producto al momento de la compra.

---

### HU12 - Valoración de vendedores

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Valoración de vendedores | Como comprador, quiero valorar a los vendedores según mi experiencia para ayudar a otros usuarios. |

**Criterios de aceptación**

- El sistema debe permitir al usuario calificar al vendedor con una puntuación.
- Se debe poder dejar comentarios opcionales.
- La valoración debe visualizarse públicamente en el perfil del vendedor.
- Solo compradores que hayan completado una compra pueden valorar.

---

### HU13 - Historial de compras

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Historial de compras | Como comprador, quiero acceder a un historial de compras para revisar mis pedidos anteriores. |

**Criterios de aceptación**

- El usuario debe poder ver una lista con detalles de compras anteriores.
- Se debe mostrar el estado de cada pedido.
- Debe incluir fecha, productos, monto total y número de pedido.
- Debe existir una opción para filtrar por fecha o producto.

---

### HU14 - Notificaciones de envío

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Notificaciones de envío | Como comprador, quiero recibir notificaciones sobre el estado de mi envío para estar informado en tiempo real. |

**Criterios de aceptación**

- El sistema debe notificar cambios en el estado del pedido.
- Las notificaciones deben enviarse por correo o mostrarse en la app/web.
- El usuario debe poder activar o desactivar notificaciones.
- Las notificaciones deben indicar claramente el nuevo estado.

---

### HU15 - Programación de entregas

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Programación de entregas | Como comprador, quiero programar la fecha y hora de entrega de mi pedido para recibirlo en un momento conveniente. |

**Criterios de aceptación**

- El sistema debe mostrar opciones de fecha y hora disponibles.
- La selección debe ser validada antes de confirmar el pedido.
- El usuario debe poder modificar la programación antes del envío.
- Debe enviarse confirmación con los detalles de entrega.

---

### HU16 - Lista de deseos

| **Elemento** | **Descripción** |
|--------------|-----------------|
| Lista de deseos | Como comprador, quiero agregar productos a una lista de deseos para guardarlos y comprarlos más adelante. |

**Criterios de aceptación**

- El usuario debe poder añadir productos desde cualquier página del producto.
- La lista debe ser accesible desde el perfil del usuario.
- Debe permitir eliminar o mover productos al carrito.
- La lista debe mantenerse guardada incluso si el usuario cierra sesión.
