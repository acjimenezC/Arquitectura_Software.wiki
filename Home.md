
# Descripción de la aplicación

La aplicación es un sistema web para la gestión de eventos, reservas y emisión de tickets, diseñado para centralizar la información de los eventos, controlar la disponibilidad de cupos en tiempo real y facilitar la reserva o compra de entradas por parte de los usuarios. El sistema permite a organizadores crear y administrar eventos, a los asistentes reservar y gestionar sus tickets, y al personal autorizado validar el acceso a los eventos, mejorando la eficiencia operativa y reduciendo errores asociados a procesos manuales.


<h2> Navegacion </h2>

<p>
Utilice las siguientes secciones para explorar el proyecto desde una descripción general hasta los detalles técnicos:
</p>



<ul>
  <li><a href="https://github.com/acjimenezC/Arquitectura_Software/wiki/Entregable-1"><strong>Entregable_1</strong></a></li>
  <li><a href="https://github.com/acjimenezC/Arquitectura_Software/wiki/Funcionalidades."><strong>Funcionalidades</strong></a></li>
</ul>

<hr />

<h2> Miembros</h2>
<ul>
  <li><strong>Anyela Jimenez Suarez</strong></li>
  <li><strong>Jeronimo Restrepo Giraldo</strong></li>
  <li><strong>Sofia Velez</strong></li>
</ul>

TICKER_EVENTOS/
│
├── manage.py
├── dockerfile
├── docker-compose.yml
├── requirements.txt
│
├── config/                     ← configuración global del proyecto
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── apps/                       ← aplicaciones del sistema
│   │
│   ├── accounts/               ← usuarios y roles
│   │   ├── migrations/
│   │   ├── models.py           ← perfiles / roles
│   │   ├── views.py            ← login / logout
│   │   ├── urls.py
│   │   └── templates/
│   │       └── accounts/
│   │           └── login.html
│   │
│   ├── events/                ← gestión de eventos
│   │   ├── migrations/
│   │   ├── models.py           ← Evento, FechaEvento
│   │   ├── views.py
│   │   └── admin.py
│   │
│   ├── tickets/                ← reservas y emisión de tickets
│   │   ├── migrations/
│   │   ├── models.py           ← Ticket, Reserva
│   │   ├── views.py
│   │   └── services.py         ← lógica de cupos / disponibilidad
│   │
│   ├── access/                 ← validación de tickets
│   │   ├── migrations/
│   │   ├── models.py           ← RegistroAcceso
│   │   ├── views.py
│   │   └── urls.py
│   │
│   ├── panel_admin/            ← sección administrador
│   │   ├── migrations/
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── templates/
│   │       └── admin_panel/
│   │           ├── dashboard.html
│   │           ├── reportes.html
│   │           └── usuarios.html
│   │
│   ├── organizer/            ← sección organizador de eventos
│   │   ├── migrations/
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── templates/
│   │       └── organizador/
│   │           ├── events.html
│   │           └── reservations.html
│   │
│   └── usuario_final/          ← usuario asistente
│       ├── migrations/
│       ├── views.py
│       ├── urls.py
│       └── templates/
│           └── usuario/
│               ├── eventos.html
│               ├── reservar.html
│               └── mis_tickets.html
│
├── templates/                  ← templates base
│   └── base.html
│
└── static/
    ├── css/
    ├── js/
    └── images/

