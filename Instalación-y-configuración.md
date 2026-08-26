Esta guía detalla los pasos necesarios para instalar y configurar el sistema PlanificAr en un entorno local de desarrollo. El proyecto se encuentra alojado en el siguiente repositorio:

[Repositorio GitHub - PlanificAr](https://github.com/sergiohibrich/practica-profesionalizante2-planificar)

Pasos Iniciales
1. Clonar el repositorio
Abrí la terminal y ejecutá:

git clone https://github.com/sergiohibrich/practica-profesionalizante2-planificar.git
cd practica-profesionalizante2-planificar
2. Instalar dependencias de Laravel
Asegurate de tener PHP 8.2+ y Composer 2.x instalados. Luego ejecutá:

composer install
3. Configurar archivo .env
Copiá el archivo de ejemplo y generá la clave de aplicación:

cp .env.example .env
php artisan key:generate
4. Conectar con la base de datos MySQL
Editá el archivo para configurar la conexión con MySQL Workbench. Asegurate de que la base esté creada y accesible:

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=nombre_de_la_base
DB_USERNAME=usuario_mysql
DB_PASSWORD=contraseña_mysql
5. Ejecutar migraciones
Esto creará las tablas necesarias en la base de datos:

php artisan migrate
6. Verificación
Para verificar que todo está funcionando correctamente, podés levantar el servidor local:

php artisan serve
Luego accedé a [http://localhost:8000](https://localhost:8000/) desde tu navegador.

Recomendaciones
Usá MySQL Workbench para visualizar y administrar la base de datos.
Si necesitás cargar datos de prueba, podés utilizar los Laravel Seeders.