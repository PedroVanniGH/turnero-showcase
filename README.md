# Turnero — Sistema de gestión de turnos

Aplicación de escritorio para gestionar turnos entre clientes y profesionales, con tres roles, validaciones de negocio, persistencia en SQLite, backend REST en FastAPI con Docker e integración con Google Calendar.

Proyecto en equipo para la materia **Programación Orientada a Objetos** — Ingeniería en Informática, Universidad Blas Pascal (2025).

> **Código en el repositorio privado del equipo.** Este repositorio presenta el proyecto: qué hace, cómo está diseñado y cómo se ve.

**Stack:** C++17 · Qt 6 (Widgets, Designer, SQL) · SQLite · Python · FastAPI · SQLAlchemy · Docker Compose · Google Calendar API (OAuth2) · Git/GitHub

---

## Capturas

**Panel del administrador:** turnos con filtros por estado, profesional y fecha, y gestión de usuarios y profesionales.

![Panel del administrador](capturas/turnero-admin.png)

| Panel del usuario: horarios libres calculados | Panel del profesional: servicios y turnos |
| :-: | :-: |
| ![Panel del usuario](capturas/turnero-usuario.png) | ![Panel del profesional](capturas/turnero-profesional.png) |

---

## Qué hace

**Administrador:** ve todos los turnos, los crea, edita y cancela, filtra por estado, profesional o fecha, y activa o desactiva usuarios y profesionales sin borrar su historial.

**Usuario:** elige especialidad, servicio y profesional, consulta los horarios libres, pide un turno y cancela los suyos.

**Profesional:** ve los turnos que tiene asignados, agrega los servicios que ofrece y marca turnos como atendidos o cancelados.

---

## Arquitectura

```mermaid
flowchart LR
    UI["Interfaz Qt<br/>Login · Admin · Usuario · Profesional"] --> S["TurnoService<br/>reglas de negocio"]
    S --> R["Repositorios<br/>Cliente · Profesional · Servicio<br/>Especialidad · Turno"]
    R --> DB[("SQLite local")]
    R --> API["API REST<br/>FastAPI + SQLAlchemy<br/>(Docker)"]
    S --> GC["GoogleCalendarService<br/>OAuth2"]
```

- **Capas separadas.** La interfaz no tiene lógica de negocio: delega en `TurnoService`, que usa los repositorios para leer y guardar datos (patrones Service Layer y Repository).
- **Modo local o servidor.** Al iniciar, la app detecta si la API está disponible y trabaja contra ella. Si no lo está, usa la base SQLite local.
- **POO aplicada.** `Persona` es una clase base abstracta con `getTipoPersona()` virtual puro. `Cliente` y `Profesional` heredan de ella y la redefinen. Las entidades de dominio son `Turno`, `Servicio` y `Especialidad`, y el estado del turno es un `enum class`.
- **Google Calendar.** Crear un turno crea un evento en el calendario con los datos del cliente, el profesional y el servicio. El turno guarda el `google_event_id` para poder cancelar el evento después. El token se renueva solo con el *refresh token*.

---

## Reglas de negocio

`TurnoService` valida cada turno antes de guardarlo:

- inicio anterior al fin y nunca en una fecha pasada;
- sin solapamiento con otro turno del mismo profesional;
- cliente y profesional activos;
- el servicio tiene que pertenecer a la especialidad del profesional, y el profesional tiene que prestarlo;
- solo el dueño del turno (cliente o profesional) puede cancelarlo desde su panel;
- observaciones de 300 caracteres como máximo.

La API calcula la **disponibilidad** de un profesional para un día y un servicio: recorre la jornada en bloques de 30 minutos, según la duración del servicio, y descarta los horarios pasados o ya ocupados.

---

## API REST (FastAPI)

Documentación interactiva en `/docs` (Swagger UI). Se levanta con `docker compose up --build`.

| Recurso | Endpoints |
| :- | :- |
| Salud | `GET /health` |
| Autenticación | login de usuario y de administrador, registro de usuario y de profesional |
| Clientes | listar, obtener, buscar por email, crear, activar/desactivar |
| Profesionales | listar, obtener, buscar por email, crear, activar/desactivar, asignar servicios |
| Especialidades y servicios | listar, obtener, buscar por nombre, crear |
| Turnos | listar (simple y detallado), por profesional y fecha, crear, editar, cambiar estado, vincular evento de Google, eliminar |
| Disponibilidad | `GET /api/disponibilidad?profesionalId&fecha&servicioId` |

---

## Contacto

Pedro Vanni Palacio — [LinkedIn](https://www.linkedin.com/in/pedrovannipalacio) · [GitHub](https://github.com/PedroVanniGH)
