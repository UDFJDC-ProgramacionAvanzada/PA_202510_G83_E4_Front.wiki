# Detallar de historias de usuario  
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
