# Instalación y configuración

Esta guía detalla los pasos necesarios para instalar y configurar el sistema **Planificar-v2** en un entorno local de desarrollo.

El proyecto está compuesto por un **backend desarrollado con Laravel** y un **frontend desarrollado con Vue 3**.

---

## Pasos Iniciales

### 1. Clonar el repositorio

Abrí una terminal y ejecutá:

```bash
git clone URL_DEL_REPOSITORIO
cd Planificar-v2
```

> Reemplazá `URL_DEL_REPOSITORIO` por la URL correspondiente al repositorio de GitHub.

---

### 2. Instalar dependencias de Laravel

Asegurate de tener **PHP 8.3 o superior** y **Composer 2.x** instalados.

Luego ejecutá:

```bash
composer install
```

---

### 3. Configurar el archivo `.env`

Copiá el archivo de configuración de ejemplo:

```bash
cp .env.example .env
```

En Windows también podés utilizar:

```bash
copy .env.example .env
```

Luego generá la clave de aplicación:

```bash
php artisan key:generate
```

---

### 4. Configurar la base de datos SQLite

El proyecto utiliza **SQLite** como motor de base de datos.

Creá el archivo:

```text
database/database.sqlite
```

Luego verificá que el archivo `.env` tenga configurada la conexión:

```env
DB_CONNECTION=sqlite
```

No es necesario instalar ni configurar un servidor MySQL para ejecutar el proyecto.

---

### 5. Verificar las extensiones de SQLite

Para trabajar correctamente con SQLite, PHP debe tener habilitadas las extensiones necesarias.

Podés verificarlas ejecutando:

```bash
php -m
```

En la lista deberían aparecer:

```text
pdo_sqlite
sqlite3
```

---

### 6. Ejecutar las migraciones

Una vez configurada la base de datos, ejecutá:

```bash
php artisan migrate
```

Esto creará las tablas necesarias para el funcionamiento del sistema.

Si el proyecto dispone de datos iniciales mediante Seeders, pueden cargarse con:

```bash
php artisan db:seed
```

También se puede reconstruir completamente la base de datos utilizando:

```bash
php artisan migrate:fresh --seed
```

> **Advertencia:** `migrate:fresh` elimina las tablas existentes y vuelve a crearlas. No debe utilizarse si se desean conservar los datos actuales.

---

## Configuración del Frontend

### 7. Instalar dependencias

Abrí una nueva terminal y dirigite a la carpeta correspondiente al frontend.

Ejecutá:

```bash
npm install
```

Este comando instalará las dependencias definidas en el archivo `package.json`.

---

### 8. Configurar la conexión con la API

El frontend debe conocer la dirección donde se encuentra ejecutándose el backend de Laravel.

La URL de la API debe configurarse mediante la variable de entorno utilizada por el proyecto.

Por ejemplo:

```env
VITE_API_URL=http://127.0.0.1:8000
```

> El nombre de la variable debe coincidir con el utilizado actualmente en la configuración del frontend.

---

## Ejecución del sistema

### 9. Levantar el Backend

Desde la carpeta del backend ejecutá:

```bash
php artisan serve
```

El servidor de Laravel estará disponible normalmente en:

```text
http://127.0.0.1:8000
```

---

### 10. Levantar el Frontend

En una segunda terminal ejecutá:

```bash
npm run dev
```

Vite mostrará en la terminal la dirección donde se encuentra disponible la aplicación, normalmente:

```text
http://localhost:5173
```

---

## Verificación

Para comprobar que la instalación funciona correctamente:

1. Verificá que el servidor de Laravel esté ejecutándose.
2. Verificá que el servidor de Vite esté ejecutándose.
3. Abrí en el navegador la dirección indicada por Vite.
4. Comprobá que el frontend pueda comunicarse correctamente con la API.
5. Verificá que las operaciones de consulta, creación, modificación y eliminación funcionen correctamente.

---

## Recomendaciones

* No subir el archivo `.env` al repositorio.
* No almacenar contraseñas, tokens u otras credenciales en el código fuente.
* Mantener habilitadas las extensiones `pdo_sqlite` y `sqlite3`.
* Ejecutar las migraciones después de realizar una instalación nueva.
* Utilizar los Seeders para cargar datos iniciales o de prueba cuando corresponda.
* Mantener actualizadas las dependencias del proyecto.
* Utilizar Git para registrar los cambios realizados durante el desarrollo.
