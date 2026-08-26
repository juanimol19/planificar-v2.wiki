# Requisitos del sistema

Para ejecutar, desarrollar y contribuir al proyecto **Planificar-v2**, se necesitan los siguientes componentes y herramientas.

## Software Requerido

| Componente | Versión / Requisito | Notas |
|---|---|---|
| **Backend Framework** | **Laravel 13.x** | Framework utilizado para el desarrollo del backend y la API REST. |
| **Entorno de Ejecución** | **PHP 8.3+** | Necesario para ejecutar Laravel y sus dependencias. |
| **Motor de Base de Datos** | **SQLite** | Utilizado para la persistencia de datos y las migraciones del proyecto. |
| **Gestor de Dependencias PHP** | **Composer 2.x** | Utilizado para instalar y gestionar las dependencias de Laravel. |
| **Frontend Framework** | **Vue 3** | Framework utilizado para desarrollar la interfaz de usuario. |
| **Lenguaje Frontend** | **TypeScript** | Utilizado para el desarrollo del frontend con tipado estático. |
| **Node.js** | **Versión compatible con Vite** | Entorno necesario para ejecutar las herramientas del frontend. |
| **npm** | **Incluido con Node.js** | Utilizado para instalar y gestionar las dependencias del frontend. |
| **Control de Versiones** | **Git / GitHub** | Utilizado para el control de versiones y la gestión del repositorio. |
| **Editor de Código** | **Visual Studio Code (Recomendado)** | Editor utilizado para el desarrollo del proyecto. |

---

## Herramientas y Tecnologías de Desarrollo

| Herramienta / Tecnología | Propósito |
|---|---|
| **Laravel Sanctum** | Autenticación y protección de las rutas de la API. |
| **Vue Router** | Gestión de la navegación entre las vistas del frontend. |
| **Pinia** | Gestión del estado de la aplicación frontend. |
| **Axios** | Comunicación entre el frontend y la API REST. |
| **Vite** | Servidor de desarrollo y herramienta de compilación del frontend. |
| **Laravel Migrations** | Creación y modificación de la estructura de la base de datos. |
| **Laravel Seeders** | Carga de datos iniciales o datos de prueba. |
| **SQLite** | Almacenamiento de los datos de la aplicación. |
| **Git** | Control de versiones del código fuente. |
| **GitHub** | Alojamiento del repositorio y colaboración en el proyecto. |

---

## Extensiones de PHP

Para utilizar SQLite correctamente, la instalación de PHP debe contar con las siguientes extensiones habilitadas:

- `pdo_sqlite`
- `sqlite3`

Estas extensiones permiten que Laravel pueda establecer la conexión y trabajar con la base de datos SQLite.

---

## Hardware Recomendado

Para una experiencia de desarrollo fluida se recomienda contar con:

- **CPU:** Procesador Dual Core de 2.0 GHz o superior.
- **RAM:** **8 GB o más**.
- **Almacenamiento:** Al menos **5 GB de espacio libre** para el proyecto, dependencias y herramientas de desarrollo.
- **Conexión a Internet:** Necesaria para clonar el repositorio e instalar las dependencias.
- **Pantalla:** Resolución suficiente para trabajar cómodamente con el editor de código y el navegador.