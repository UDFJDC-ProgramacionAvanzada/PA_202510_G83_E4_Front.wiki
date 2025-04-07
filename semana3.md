
# Revisión de historias de usuario  
**Revisa:** [Julian Esteban Valencia Vargas]

---


### Historia de usuario: Registro de emprendedor  
Como emprendedor, quiero registrarme en la plataforma para poder publicar y vender mis productos.

| Criterio     | Revisión |
|--------------|----------|
| Independiente | La historia puede desarrollarse de forma independiente, ya que el registro no depende de la publicación de productos ni del sistema de pagos. |
| Negociable    | Se puede negociar si el registro incluye solo datos básicos o también información adicional como ubicación y tipo de productos. |
| Valiosa       | Es fundamental para que los emprendedores accedan a la plataforma y puedan comenzar a vender. |
| Estimable     | Es estimable, ya que implica formularios, validaciones y conexión con la base de datos. |
| Pequeña       | Puede implementarse en un sprint. Si es muy extensa, puede dividirse (registro básico vs. perfil extendido). |
| Testeable     | Se puede verificar si el formulario funciona y almacena los datos correctamente. |

---

### Historia de usuario: Publicación de productos  
Como emprendedor, quiero publicar mis productos con imágenes, descripciones y precios para que los clientes puedan verlos y comprarlos.

| Criterio     | Revisión |
|--------------|----------|
| Independiente | Se puede desarrollar de forma independiente si el usuario ya está autenticado. |
| Negociable    | Se puede discutir qué campos incluir, si las imágenes son obligatorias, etc. |
| Valiosa       | Permite a los emprendedores ofrecer productos, cumpliendo el objetivo del sistema. |
| Estimable     | Implica formularios, carga de imágenes y validaciones, por lo tanto es estimable. |
| Pequeña       | Puede dividirse en versiones (solo texto, luego imágenes, etc.). |
| Testeable     | Se puede probar que los productos se publiquen y se muestren correctamente. |

---

### Historia de usuario: Métodos de pago  
Como cliente, quiero contar con diferentes métodos de pago disponibles para elegir el que más me convenga al momento de comprar.

| Criterio     | Revisión |
|--------------|----------|
| Independiente | Puede desarrollarse aparte del resto del sistema, siempre que haya un flujo de compra definido. |
| Negociable    | Se puede discutir qué métodos integrar primero y si se usará una pasarela externa. |
| Valiosa       | Aumenta la comodidad del cliente y puede incrementar las ventas. |
| Estimable     | Puede estimarse con base en la complejidad de integración con terceros. |
| Pequeña       | Puede dividirse por tipo de método de pago a implementar. |
| Testeable     | Se puede verificar que cada método funcione correctamente. |

---

### Historia de usuario: Valoración de vendedores  
Como comprador, quiero valorar a los vendedores según mi experiencia para ayudar a otros usuarios.

| Criterio     | Revisión |
|--------------|----------|
| Independiente | Se puede implementar de forma independiente si ya existe la funcionalidad de compras. |
| Negociable    | Se puede acordar si la valoración será por estrellas, comentarios o ambos. |
| Valiosa       | Fomenta la confianza y mejora la experiencia de compra. |
| Estimable     | Puede estimarse el tiempo necesario para desarrollar e integrar la funcionalidad. |
| Pequeña       | Puede dividirse en puntuación y comentarios. |
| Testeable     | Se puede comprobar que la valoración se guarde y muestre correctamente. |

---

### Historia de usuario: Notificaciones de envío  
Como comprador, quiero recibir notificaciones sobre el estado de mi envío para estar informado en tiempo real.

| Criterio     | Revisión |
|--------------|----------|
| Independiente | Se puede desarrollar aparte, siempre que haya un sistema de seguimiento de pedidos. |
| Negociable    | Se puede acordar el medio de notificación (correo, app, SMS) y en qué momentos se envía. |
| Valiosa       | Mejora la confianza del usuario al mantenerlo informado. |
| Estimable     | Es posible estimar el esfuerzo con base en los eventos y canales de notificación. |
| Pequeña       | Puede dividirse según el tipo de evento que genera notificación. |
| Testeable     | Se puede simular un envío para comprobar que la notificación llegue. |

---

### Historia de usuario: Lista de deseos  
Como comprador, quiero agregar productos a una lista de deseos para guardarlos y comprarlos más adelante.

| Criterio     | Revisión |
|--------------|----------|
| Independiente | Es una funcionalidad que puede desarrollarse de forma independiente, ya que no afecta directamente el proceso de compra ni la publicación de productos. |
| Negociable    | Es negociable si los productos se guardan con o sin inicio de sesión, si se pueden compartir las listas o si se permite tener varias listas personalizadas. |
| Valiosa       | Mejora la experiencia del usuario al permitirle guardar productos que le interesan y facilita futuras compras. |
| Estimable     | Se puede calcular el esfuerzo necesario para desarrollar la interfaz, el almacenamiento de la lista y la recuperación de productos guardados. |
| Pequeña       | Puede dividirse en partes pequeñas: una historia para guardar productos, otra para eliminarlos y otra para ver la lista. |
| Testeable     | Se puede verificar que un producto se guarde correctamente, que aparezca en la lista y que se pueda eliminar o mover. |

---

