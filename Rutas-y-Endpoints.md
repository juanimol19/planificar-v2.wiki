# Rutas y Endpoints

La API REST de **Planificar-v2** está desarrollada con Laravel. Las rutas se encuentran organizadas según el nivel de acceso de los usuarios y utilizan **Laravel Sanctum** para la autenticación.

## 1. Rutas públicas

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/login` | Iniciar sesión |

---

## 2. Rutas autenticadas

Estas rutas requieren autenticación mediante Laravel Sanctum.

### Autenticación

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/logout` | Cerrar sesión |

### Perfil

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/mi-perfil` | Obtener el perfil del usuario |
| PUT | `/api/mi-perfil` | Actualizar el perfil del usuario |

---

## 3. Director, Vicedirector y Secretario

Estas rutas están protegidas mediante el middleware de roles:

`director | vicedirector | secretario`

### Funcionalidades específicas

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/register` | Registrar un nuevo usuario |
| POST | `/api/docentes` | Registrar un docente |
| GET | `/api/personas-docentes` | Obtener las personas que son docentes |
| GET | `/api/cursos-con-docente` | Obtener cursos con docente asignado |
| GET | `/api/cursos-sin-asignar` | Obtener cursos sin docente asignado |
| GET | `/api/persona-cargos-detalle` | Obtener el detalle de los cargos de las personas |

### Recursos CRUD

Los siguientes recursos utilizan `apiResource` de Laravel.

Esto genera automáticamente las operaciones:

| Método | Operación |
|---|---|
| GET | Listar registros |
| POST | Crear registro |
| GET | Consultar un registro |
| PUT/PATCH | Actualizar un registro |
| DELETE | Eliminar un registro |

### Personas

**Endpoint:** `/api/personas`

**Controlador:** `PersonasController`

### Cargos

**Endpoint:** `/api/cargos`

**Controlador:** `CargosController`

### Situación de Revista

**Endpoint:** `/api/sit-revista`

**Controlador:** `SitRevistaController`

### Áreas

**Endpoint:** `/api/areas`

**Controlador:** `AreasController`

### Cursos

**Endpoint:** `/api/cursos`

**Controlador:** `CursosController`

### Cursados

**Endpoint:** `/api/cursados`

**Controlador:** `CursadosController`

### Persona-Cargo

**Endpoint:** `/api/persona-cargos`

**Controlador:** `PersonaCargosController`

Permite gestionar la relación entre una persona y sus cargos.

### Persona-Cargo-Cursado

**Endpoint:** `/api/persona-cargo-cursado`

**Controlador:** `PersonaCargoCursadoController`

Permite relacionar una persona, un cargo y un cursado, identificando la asignación de un docente a un determinado curso.

---

## 4. Director y Docente

Estas rutas están protegidas mediante el middleware:

`director | docente`

### Planificación Anual

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/planificacion-anual` | Listar planificaciones |
| POST | `/api/planificacion-anual` | Crear una planificación |
| GET | `/api/planificacion-anual/{id}` | Consultar una planificación |
| PUT/PATCH | `/api/planificacion-anual/{id}` | Actualizar una planificación |
| DELETE | `/api/planificacion-anual/{id}` | Eliminar una planificación |

**Controlador:** `PlanificacionAnualController`

### Planificación Diaria

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/planificacion-diaria` | Listar planificaciones |
| POST | `/api/planificacion-diaria` | Crear una planificación |
| GET | `/api/planificacion-diaria/{id}` | Consultar una planificación |
| PUT/PATCH | `/api/planificacion-diaria/{id}` | Actualizar una planificación |
| DELETE | `/api/planificacion-diaria/{id}` | Eliminar una planificación |

**Controlador:** `PlanificacionDiariaController`

### Estados Anual

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/estados-anual` | Listar estados |
| POST | `/api/estados-anual` | Crear un estado |
| GET | `/api/estados-anual/{id}` | Consultar un estado |
| PUT/PATCH | `/api/estados-anual/{id}` | Actualizar un estado |
| DELETE | `/api/estados-anual/{id}` | Eliminar un estado |

**Controlador:** `EstadosAnualController`

### Estados Diaria

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/estados-diaria` | Listar estados |
| POST | `/api/estados-diaria` | Crear un estado |
| GET | `/api/estados-diaria/{id}` | Consultar un estado |
| PUT/PATCH | `/api/estados-diaria/{id}` | Actualizar un estado |
| DELETE | `/api/estados-diaria/{id}` | Eliminar un estado |

**Controlador:** `EstadosDiariaController`

---

## 5. Control de acceso

El sistema utiliza dos niveles de protección:

### Autenticación

Se utiliza:

`auth:sanctum`

para verificar que el usuario haya iniciado sesión.

### Autorización

Se utiliza el middleware `role` para controlar el acceso según el rol del usuario.

| Rol | Acceso |
|---|---|
| Director | Datos maestros y planificación |
| Vicedirector | Datos maestros |
| Secretario | Datos maestros |
| Docente | Planificaciones |

---

## 6. Resumen

| Módulo | Director | Vicedirector | Secretario | Docente |
|---|:---:|:---:|:---:|:---:|
| Personas | ✓ | ✓ | ✓ | — |
| Cargos | ✓ | ✓ | ✓ | — |
| Situación de Revista | ✓ | ✓ | ✓ | — |
| Áreas | ✓ | ✓ | ✓ | — |
| Cursos | ✓ | ✓ | ✓ | — |
| Cursados | ✓ | ✓ | ✓ | — |
| Persona-Cargo | ✓ | ✓ | ✓ | — |
| Persona-Cargo-Cursado | ✓ | ✓ | ✓ | — |
| Planificación Anual | ✓ | — | — | ✓ |
| Planificación Diaria | ✓ | — | — | ✓ |
| Estados Anual | ✓ | — | — | ✓ |
| Estados Diaria | ✓ | — | — | ✓ |
