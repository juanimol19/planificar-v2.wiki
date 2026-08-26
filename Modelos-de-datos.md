Modelo de datos

Y pegar esto en Edit → Markdown:

# Modelo de datos

El sistema **Planificar-v2** utiliza una base de datos relacional implementada con **SQLite**. 

El modelo de datos permite gestionar la información de las personas, sus cargos, los cursos y las asignaciones docentes, además de almacenar las planificaciones anuales y diarias.

---

## 1. Entidades principales

El sistema se organiza en diferentes entidades que representan los principales elementos de la institución y del proceso de planificación.

| Entidad | Descripción |
|---|---|
| **Personas** | Almacena la información de las personas que forman parte del sistema. |
| **Cargos** | Representa los diferentes cargos que pueden tener las personas dentro de la institución. |
| **Situación de Revista** | Registra la situación laboral o administrativa asociada a una persona. |
| **Áreas** | Contiene las áreas o espacios utilizados para organizar la planificación. |
| **Cursos** | Representa los cursos existentes dentro de la institución. |
| **Cursados** | Registra información relacionada con el cursado de los espacios o cursos. |
| **Persona-Cargo** | Relaciona una persona con uno o más cargos. |
| **Persona-Cargo-Cursado** | Relaciona una persona, su cargo y un cursado, permitiendo identificar al docente asignado a un curso. |
| **Planificación Anual** | Almacena la planificación general realizada para un período académico. |
| **Planificación Diaria** | Registra las actividades y contenidos correspondientes a la planificación diaria. |
| **Estados Anual** | Representa los diferentes estados de una planificación anual. |
| **Estados Diaria** | Representa los diferentes estados de una planificación diaria. |

---

## 2. Relaciones principales

Las entidades se encuentran relacionadas para permitir representar la estructura institucional y el proceso de planificación.

### Personas y cargos

Una **Persona** puede tener uno o varios **Cargos**.

La relación se gestiona mediante la entidad intermedia **Persona-Cargo**.

```text
Personas
    │
    │
    ▼
Persona-Cargos
    │
    │
    ▼
Cargos
Docentes y cursos

La relación entre una persona, su cargo y un curso se gestiona mediante Persona-Cargo-Cursado.

Esta relación permite determinar qué docente se encuentra asignado a un determinado curso.

Personas
    │
    ▼
Persona-Cargos
    │
    ▼
Persona-Cargo-Cursado
    │
    ▼
Cursados
    │
    ▼
Cursos
Planificación

Las planificaciones se relacionan con los docentes, cursos y áreas correspondientes.

El sistema contempla dos niveles principales:

Planificación Anual: establece la planificación general del período.
Planificación Diaria: permite registrar el desarrollo de las actividades día a día.
Docente
   │
   ▼
Curso
   │
   ├──────────────► Planificación Anual
   │
   └──────────────► Planificación Diaria
3. Estructura general

De forma simplificada, la estructura de datos puede representarse de la siguiente manera:

                    ┌─────────────┐
                    │  Personas   │
                    └──────┬──────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ Persona-Cargos  │
                  └────────┬────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
       ┌─────────────┐        ┌────────────────────┐
       │   Cargos    │        │ Persona-Cargo-     │
       └─────────────┘        │ Cursado            │
                              └─────────┬──────────┘
                                        │
                                        ▼
                                  ┌───────────┐
                                  │ Cursados  │
                                  └─────┬─────┘
                                        │
                                        ▼
                                  ┌───────────┐
                                  │  Cursos   │
                                  └─────┬─────┘
                                        │
                         ┌──────────────┴──────────────┐
                         ▼                             ▼
                ┌──────────────────┐         ┌──────────────────┐
                │ Planificación    │         │ Planificación    │
                │ Anual            │         │ Diaria           │
                └────────┬─────────┘         └────────┬─────────┘
                         │                             │
                         ▼                             ▼
                ┌──────────────────┐         ┌──────────────────┐
                │ Estados Anual    │         │ Estados Diaria   │
                └──────────────────┘         └──────────────────┘
4. Gestión de estados

Las planificaciones cuentan con entidades destinadas a gestionar su estado.

Estados Anual

La entidad Estados Anual permite determinar el estado en el que se encuentra una planificación anual.

Estados Diaria

La entidad Estados Diaria permite determinar el estado correspondiente a una planificación diaria.

Esto permite controlar el avance y seguimiento de las planificaciones dentro del sistema.

5. Implementación

El modelo de datos se implementa en Laravel mediante:

Modelos Eloquent: representan las entidades de la base de datos.
Migraciones: definen la estructura de las tablas.
Relaciones Eloquent: permiten establecer las relaciones entre las entidades.
Seeders: permiten cargar datos iniciales o de prueba.
SQLite: motor utilizado para la persistencia de los datos.

La estructura de la base de datos se encuentra sincronizada mediante las migraciones de Laravel, permitiendo recrear el esquema del sistema en un nuevo entorno de desarrollo.

6. Resumen

El modelo de datos de Planificar-v2 permite representar la estructura institucional y relacionarla con el proceso de planificación docente.

Las entidades de Personas, Cargos, Cursos y Cursados permiten administrar la información necesaria para identificar a los docentes y sus asignaciones, mientras que las entidades de Planificación Anual y Planificación Diaria permiten registrar y realizar el seguimiento de las actividades educativas.