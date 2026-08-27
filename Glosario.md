# Glosario técnico

Este glosario reúne los principales términos, tecnologías y conceptos utilizados durante el desarrollo del proyecto **Planificar-v2**.

## Términos ordenados alfabéticamente

| Término / Acrónimo | Definición |
|---|---|
| **.env** | Archivo de configuración de entorno utilizado por Laravel. Contiene variables de configuración como la conexión a la base de datos y la clave de aplicación. |
| **API** | **Application Programming Interface.** Conjunto de reglas y mecanismos que permiten la comunicación entre diferentes componentes de software. |
| **API REST** | Arquitectura utilizada para desarrollar servicios web mediante recursos y métodos HTTP como GET, POST, PUT, PATCH y DELETE. |
| **api.php** | Archivo ubicado en `routes/api.php` donde se definen las rutas correspondientes a la API de Laravel. |
| **Axios** | Librería utilizada en el frontend para realizar solicitudes HTTP y comunicarse con la API del backend. |
| **CRUD** | Acrónimo de **Create, Read, Update, Delete**. Representa las operaciones básicas de creación, consulta, modificación y eliminación de datos. |
| **Endpoint** | Dirección específica de una API que permite acceder o realizar una operación sobre un recurso. Ejemplo: `GET /api/cursos`. |
| **Eloquent** | ORM (**Object-Relational Mapping**) de Laravel que permite interactuar con la base de datos mediante modelos y relaciones entre entidades. |
| **Git** | Sistema de control de versiones utilizado para registrar y gestionar los cambios realizados en el código fuente. |
| **GitHub** | Plataforma utilizada para alojar el repositorio del proyecto y facilitar el control de versiones y la colaboración. |
| **HTTP** | Protocolo utilizado para la comunicación entre el frontend y el backend mediante solicitudes y respuestas. |
| **JSON** | Formato ligero de intercambio de datos utilizado para enviar y recibir información entre el frontend y la API. |
| **Laravel** | Framework de desarrollo backend basado en PHP utilizado para construir la API, gestionar la lógica del sistema y comunicarse con la base de datos. |
| **Laravel Sanctum** | Sistema de autenticación utilizado por Laravel para proteger las rutas de la API y gestionar el acceso de usuarios autenticados. |
| **Middleware** | Componente que intercepta las solicitudes HTTP antes de que lleguen al controlador. En el proyecto se utiliza para autenticación y control de roles. |
| **Migraciones** | Archivos de Laravel utilizados para crear, modificar y mantener la estructura de las tablas de la base de datos. |
| **Modelo** | Clase de Laravel que representa una entidad de la base de datos y permite interactuar con ella mediante Eloquent. |
| **Node.js** | Entorno de ejecución utilizado para ejecutar herramientas y dependencias necesarias para el desarrollo del frontend. |
| **npm** | Gestor de paquetes utilizado para instalar y administrar las dependencias del frontend. |
| **ORM** | **Object-Relational Mapping.** Técnica que permite trabajar con los datos de una base de datos relacional utilizando objetos y clases del lenguaje de programación. |
| **Planificación Anual** | Registro que representa la planificación general de un período académico, incluyendo la organización de contenidos y actividades. |
| **Planificación Diaria** | Registro correspondiente a la planificación de actividades y contenidos para una jornada o clase determinada. |
| **Pinia** | Librería utilizada en Vue 3 para gestionar el estado global de la aplicación frontend. |
| **REST** | Estilo arquitectónico utilizado para diseñar servicios web basados en recursos y operaciones HTTP. |
| **Request** | Solicitud HTTP enviada desde el frontend hacia el backend para consultar, crear, modificar o eliminar información. |
| **Response** | Respuesta enviada por el servidor como resultado de una solicitud HTTP. Puede contener datos, mensajes o códigos de estado. |
| **Route / Ruta** | Definición que relaciona una URL y un método HTTP con una determinada acción del sistema. |
| **Route::apiResource** | Método de Laravel que permite generar automáticamente las rutas CRUD correspondientes a un controlador de recursos. |
| **Seeder** | Mecanismo de Laravel utilizado para insertar datos iniciales o datos de prueba en la base de datos. |
| **SQLite** | Sistema de gestión de bases de datos relacional utilizado por Planificar-v2 para almacenar la información del sistema. |
| **Status Code HTTP** | Código numérico que indica el resultado de una solicitud HTTP. Algunos ejemplos son `200 OK`, `201 Created`, `401 Unauthorized`, `404 Not Found` y `422 Unprocessable Entity`. |
| **Tabla intermedia** | Tabla utilizada para establecer relaciones entre diferentes entidades. En el proyecto se utilizan estructuras como `persona_cargos` y `persona_cargo_cursado`. |
| **TypeScript** | Lenguaje basado en JavaScript que incorpora tipado estático y es utilizado para desarrollar el frontend del proyecto. |
| **Vue 3** | Framework de JavaScript utilizado para desarrollar la interfaz de usuario del sistema mediante componentes reactivos. |
| **Vue Router** | Librería utilizada para gestionar la navegación y las rutas del frontend desarrollado con Vue. |
| **Vite** | Herramienta utilizada para el desarrollo y compilación del frontend, proporcionando un servidor de desarrollo rápido. |
| **`auth:sanctum`** | Middleware de Laravel utilizado para verificar que una solicitud provenga de un usuario autenticado mediante Sanctum. |
| **`role`** | Middleware utilizado para controlar el acceso a determinadas rutas según el rol del usuario, como Director, Vicedirector, Secretario o Docente. |