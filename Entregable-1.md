
# TickerFisher

<img width="275" height="260" alt="image" src="https://github.com/user-attachments/assets/2d2a386e-32d7-4397-9923-22755e0b2119" />

## Modelo verbal definitivo 
### Descripción del proyecto

El proyecto consiste en el diseño y desarrollo de un sistema de tickets y reservas de eventos, cuyo objetivo es gestionar de manera eficiente la creación de eventos, la reserva de cupos, la emisión de entradas y el control de accesos. La solución permitirá centralizar la información del evento, automatizar los procesos de reserva y venta de tickets, y garantizar la disponibilidad en tiempo real, reduciendo errores operativos y mejorando la trazabilidad de las transacciones.

### Alcance del proyecto
El alcance del proyecto incluye la implementación de los siguientes módulos funcionales:
Gestión de eventos (creación, edición y configuración de fechas, cupos y precios).


 - Gestión de reservas y venta de tickets.
 - Control de disponibilidad en tiempo real.
 - Administración de usuarios y roles.
 - Validación de tickets y control de acceso a eventos.
 - Generación de reportes básicos para organizadores.


El proyecto no contempla la integración con plataformas externas de pago ni sistemas contables en esta fase inicial.
Actores involucrados

Los actores principales del sistema son:
 - Administrador del sistema: encargado de la configuración general, gestión de usuarios y supervisión del sistema.
 - Organizador del evento: responsable de crear eventos, definir cupos, precios y monitorear las reservas.
 - Usuario final / Asistente: realiza la reserva o compra de tickets y accede al evento.

### Beneficios de la propuesta

La implementación del sistema permitirá mejorar la eficiencia operativa, reducir errores asociados a la gestión manual de reservas, evitar la sobreventa de cupos y proporcionar información confiable en tiempo real. Además, mejorará la experiencia del usuario final mediante un proceso de reserva ágil y seguro, y brindará a los organizadores mayor control, visibilidad y capacidad de toma de decisiones sobre sus eventos. 


## Diagrama de clases

<img width="470" height="650" alt="graph1" src="https://github.com/user-attachments/assets/f0bbae48-1dac-474f-b48b-817f4106dec7" />

## Diagrama de arquitectura

<img width="535" height="415" alt="image" src="https://github.com/user-attachments/assets/1571b546-95f7-49a7-8f8a-d8db5fc6330b" />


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

## Reglas generales

* Todas las funcionalidades del sistema deben respetar la arquitectura definida del proyecto.
* No se deben mezclar responsabilidades entre módulos.
* Todo el código debe cumplir la guía de estilo de codificación establecida.
* El desarrollo debe priorizar la claridad, mantenibilidad y reutilización del código.

---

## Reglas para modelos (Models)

* Todos los modelos deben representar entidades del dominio del sistema.
* Cada modelo debe heredar de `models.Model`.
* Los nombres de los modelos deben utilizar PascalCase.
* Las relaciones entre modelos deben definirse explícitamente mediante claves foráneas o relaciones ManyToMany.
* No se debe incluir lógica de presentación ni lógica de control en los modelos.
* Toda modificación en los modelos debe reflejarse mediante migraciones.

---

## Reglas para vistas (Views)

* Toda vista debe estar asociada a una ruta definida en su correspondiente archivo `urls.py`.
* Las vistas deben ser simples y actuar como intermediarias entre los modelos y los templates.
* El acceso a las vistas debe controlarse mediante autenticación y validación de roles.
* Todas las vistas que rendericen contenido HTML deben extender del archivo `base.html`.
* Las vistas del usuario final, organizador y administrador deben mantenerse separadas.

---

## Reglas para controladores y lógica de negocio

* La lógica de negocio compleja debe abstraerse en servicios, helpers o métodos auxiliares.
* No se debe duplicar lógica entre distintas vistas.
* La lógica del sistema no debe depender de la capa de presentación.
* Las operaciones críticas deben manejar errores y excepciones de forma controlada.

---

## Reglas para rutas (URLs)

* Toda ruta definida debe estar asociada a una vista.
* Las rutas deben ser claras, descriptivas y coherentes con la funcionalidad que representan.
* Las rutas deben separarse según el tipo de usuario (usuario final, organizador, administrador).
* No se deben definir rutas sin un propósito funcional claro.

---

## Reglas para templates

* Todos los templates deben estar escritos en HTML.
* Todos los templates deben extender de un template base (`base.html`).
* Los templates deben organizarse por aplicación y tipo de usuario.
* No se debe incluir lógica de negocio compleja en los templates.
* Se debe utilizar correctamente el sistema de plantillas de Django.

---

## Reglas para autenticación y autorización

* Toda funcionalidad sensible debe requerir autenticación.
* El acceso a las funcionalidades debe restringirse según el rol del usuario.
* No se deben permitir accesos directos a secciones restringidas del sistema.
* La gestión de sesiones debe realizarse mediante el sistema de autenticación de Django.

---

## Reglas para archivos estáticos

* Los archivos CSS, JavaScript e imágenes deben ubicarse en la carpeta `static`.
* Los estilos y scripts deben mantenerse separados del contenido HTML.
* No se deben incluir estilos o scripts inline en los templates.

---

## Reglas para base de datos

* Las consultas a la base de datos deben optimizarse para evitar accesos innecesarios.
* Se debe evitar el acceso directo a la base de datos desde los templates.
* Todas las operaciones sobre la base de datos deben manejar errores de forma controlada.

---

## Reglas para control de versiones

* Todo push debe compilar y ejecutar correctamente.
* Los commits deben ser claros y descriptivos.
* No se permite hacer push directo a main.
* Todo cambio debe pasar por revisión.

---

## Reglas para testing (tests/)

Todo módulo importante debe tener pruebas.
* Los tests deben ser automáticos y reproducibles.
* No se permite código de producción en archivos de test.
* Los tests deben tener nombres descriptivos.





