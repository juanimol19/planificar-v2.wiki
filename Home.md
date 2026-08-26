# Planificar-v2

## Introducción al Proyecto

**Planificar-v2** es un sistema web desarrollado en el marco de la asignatura **Práctica Profesionalizante II** de la Tecnicatura Superior en Desarrollo de Software del Instituto de Educación Superior **“René Favaloro”**.

El proyecto tiene como objetivo proporcionar una herramienta para la **gestión y organización de la planificación docente**, permitiendo administrar información relacionada con personas, cargos, cursos, cursados y planificaciones, así como realizar el seguimiento de las actividades planificadas.

El sistema está compuesto por un **backend desarrollado con Laravel**, encargado de proporcionar la API y gestionar la lógica de negocio y persistencia de datos, y un **frontend desarrollado con Vue 3**, encargado de la interfaz de usuario y la interacción con el sistema.

---

## Objetivos

Los principales objetivos del proyecto son:

* Centralizar la información relacionada con docentes, cargos y cursos.
* Facilitar la gestión de las asignaciones entre docentes y cursos.
* Permitir la elaboración y gestión de planificaciones anuales.
* Permitir la elaboración y seguimiento de planificaciones diarias.
* Gestionar los estados asociados a las planificaciones.
* Proporcionar diferentes funcionalidades según el rol del usuario.
* Facilitar el seguimiento de la planificación mediante un panel de control.
* Mantener una arquitectura organizada y escalable.

---

## Equipo de Desarrollo

### Docente guía

**Erick Gastón Ibáñez**

### Integrantes

* **Juana Molina**
* *Agregar aquí los demás integrantes del equipo.*

---

## Tecnologías Utilizadas

### Backend

* Laravel
* PHP
* Laravel Sanctum
* API REST

### Frontend

* Vue 3
* TypeScript
* Vue Router
* Pinia
* Axios
* Vite

### Base de Datos

* SQLite

### Herramientas

* Visual Studio Code
* Git
* GitHub
* Composer
* Node.js
* npm

---

## Arquitectura General

El sistema utiliza una arquitectura dividida en dos componentes principales:

**Frontend → API REST → Backend → Base de Datos**

El frontend desarrollado con Vue 3 consume los endpoints proporcionados por el backend Laravel mediante solicitudes HTTP.

El backend se encarga de:

* Gestionar las solicitudes de la API.
* Validar los datos recibidos.
* Aplicar las reglas de negocio.
* Gestionar la autenticación y autorización.
* Interactuar con la base de datos.
* Devolver las respuestas correspondientes al frontend.

---

## Módulos Principales

El sistema contempla los siguientes módulos:

* Gestión de Personas.
* Gestión de Cargos.
* Gestión de Situación de Revista.
* Gestión de Cursos.
* Gestión de Cursados.
* Asignación Persona-Cargo.
* Asignación Docente-Curso.
* Planificación Anual.
* Planificación Diaria.
* Gestión de Estados.
* Dashboard y seguimiento de información.

---

## Documentación

La documentación del proyecto se encuentra organizada en las siguientes secciones:

* **Requisitos del sistema**
* **Instalación y configuración**
* **Arquitectura del sistema**
* **Modelo de datos**
* **Endpoints y rutas**
* **Módulos y funcionalidades**
* **Pruebas y validación**
* **Glosario técnico**
* **Gestión del proyecto**

Estas páginas contienen la información necesaria para comprender, instalar, utilizar y mantener el sistema.

---

## Repositorio

El código fuente del proyecto se encuentra alojado en GitHub.

**Repositorio:**
Agregar aquí el enlace al repositorio de `Planificar-v2`.

---

## Estado del Proyecto

**Estado:** En desarrollo.

La aplicación cuenta con funcionalidades implementadas para la gestión de información, planificación y seguimiento, encontrándose en proceso de desarrollo, integración y validación de los diferentes módulos.
