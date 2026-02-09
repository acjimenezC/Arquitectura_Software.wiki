

# 1. Guía de estilo de codificación del proyecto

### Introducción

Esta guía de estilo define las normas y buenas prácticas de codificación que deben seguirse durante el desarrollo del sistema de tickets y reservas de eventos. Su objetivo es garantizar la legibilidad del código, facilitar el trabajo colaborativo entre los integrantes del equipo y asegurar la mantenibilidad y escalabilidad del sistema.

---

### Convenciones generales

* El código fuente deberá escribirse en inglés.
* Se utilizará indentación de 4 espacios, evitando el uso de tabulaciones.
* El código debe mantenerse claro, ordenado y coherente en todos los módulos del proyecto.
* Se debe evitar la duplicación de código, promoviendo la reutilización de funciones y componentes.

---

### Convenciones de nombres

* Clases: se utilizará PascalCase.
  Ejemplo: `Event`, `TicketReservation`
* Funciones y métodos: se utilizará snake_case.
  Ejemplo: `create_reservation()`, `validate_ticket()`
* Variables: se utilizará snake_case con nombres descriptivos.
  Ejemplo: `available_seats`, `total_reservations`
* Constantes: se utilizará UPPER_CASE.
  Ejemplo: `MAX_TICKETS_PER_USER`

---

### Organización del proyecto

* Cada módulo del sistema debe implementarse como una aplicación independiente de Django.
* Las vistas y plantillas del usuario final y del administrador deben mantenerse separadas.
* Los templates deben organizarse por módulo y tipo de usuario.
* Los modelos deben representar exclusivamente la lógica del dominio del sistema.

---

### Estilo en vistas y lógica de negocio

* Las vistas deben ser simples y delegar la lógica compleja a funciones o servicios auxiliares.
* El acceso a las vistas debe protegerse mediante autenticación y control de roles.
* Las consultas a la base de datos deben optimizarse para evitar accesos innecesarios.

---

### Manejo de errores y validaciones

* Los datos de entrada deben validarse antes de ser procesados.
* Los errores deben manejarse de forma controlada y comprensible para el usuario.
* No se deben exponer mensajes de error técnicos en la interfaz de usuario.

---

### Documentación y control de versiones

* El código debe ser lo suficientemente claro para minimizar el uso de comentarios innecesarios.
* Las funcionalidades importantes deben documentarse en la wiki del proyecto.
* El control de versiones se realizará mediante ramas y commits descriptivos.

---

### Cumplimiento de la guía

Todos los integrantes del equipo deberán cumplir esta guía de estilo durante el desarrollo del proyecto, con el fin de mantener la calidad, coherencia y sostenibilidad del código.

# 2. Reglas de programación.
##


