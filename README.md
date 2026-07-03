# Sistema de Gestion de Proyectos con Microservicios

Modulo elegido: **Modulo 3 - Sistema de Gestion de Proyectos**.

## Arquitectura

- `config-server`: configuracion centralizada con Spring Cloud Config.
- `eureka-server`: descubrimiento de servicios.
- `api-gateway`: entrada unica y balanceo por nombre de servicio.
- `user-service`: registro, login y CRUD de responsables.
- `project-service`: CRUD de proyectos y consulta de responsables.
- `task-service`: CRUD de tareas, asignacion y seguimiento de avance.
- `users-db`, `projects-db`, `tasks-db`: bases MySQL independientes.

## Ejecutar

```bash
docker compose up --build
```

Servicios principales:

- Gateway: `http://localhost:8080`
- Eureka: `http://localhost:8761`
- Config Server: `http://localhost:8888`
- User Service: `http://localhost:8081`
- Project Service: `http://localhost:8082`
- Task Service: `http://localhost:8083`

## Rutas por Gateway

- Usuarios: `http://localhost:8080/api/users`
- Proyectos: `http://localhost:8080/api/projects`
- Tareas: `http://localhost:8080/api/tasks`

## Actuator

Cada servicio expone:

- `/actuator/health`
- `/actuator/info`
- `/actuator/metrics`

Ejemplo:

```bash
curl http://localhost:8080/actuator/health
```

## Prueba de Circuit Breaker

1. Levantar todo con `docker compose up --build`.
2. Crear usuario, proyecto y tarea usando la coleccion Postman.
3. Detener un servicio remoto:

```bash
docker compose stop user-service
```

4. Consultar proyectos o tareas desde el gateway. La respuesta incluira el mensaje alternativo configurado:

```text
No fue posible consultar el servicio requerido. Intente nuevamente.
```

## Entregables

- Codigo fuente completo.
- Dockerfile por proyecto.
- `docker-compose.yml`.
- Script SQL en `sql/init.sql`.
- Coleccion Postman en `postman/gestion-proyectos.postman_collection.json`.
