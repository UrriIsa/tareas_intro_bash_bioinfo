# Manejo de servidores e información de las colecciones biologicas nacionales

**Titulo del proyecto** : Xilema

### Introducción
Utilizando el framework Yii2, se busca centralizar la información taxonómica y técnica en una base de datos robusta, permitiendo a investigadores, técnicos, estudiantes
y administradores gestionar ejemplares con altos estándares de integridad de datos y eficiencia en el servidor.

### Objetivos
- **General** : Desarrollar un sistema de gestión de bases de datos para administrar de manera eficiente la información de colecciones biológicas nacionales.
- **Específicos** :
    - Implementar una arquitectura MVC (Modelo-Vista-Controlador) para facilitar el mantenimiento del sistema.
    - Optimizar las consultas a la base de datos para el manejo de grandes volúmenes de registros biológicos.
    - Garantizar la seguridad y el control de acceso de usuarios según su rol (investigador, técnico, administrador).


### Estructura de carpetas

Basado en el esquema de Yii 2 Basic, la organización de Xilema es la siguiente :

- `assets/`: Contiene los paquetes de recursos (CSS/JS) que se publican en la web.
- `commands/` : Comandos de consola (scripts que se ejecutan desde la terminal)
- `config/` : Archivos de configuración de la base de datos y la aplicación (db.php, web.php).
- `controllers/` : Contiene las clases que manejan la lógica de las peticiones del usuario.
- `migrations/` : Scripts para crear y modificar las tablas de la base de datos de forma controlada.
- `models/` : Clases que representan las tablas de la base de datos y las reglas de validación.
- `runtime/` : Archivos generados durante la ejecución (logs, caché).
- `tests/` : Pruebas unitarias y funcionales del sistema.
- `views/` : Archivos PHP/HTML que muestran la interfaz al usuario.
- `web/` : El directorio raíz público (donde entran los usuarios). Contiene el index.php.
- `widgets/` : Componentes reutilizables de la interfaz.



### Programas a utilizar
Para el desarrollo y despliegue del proyecto, se requieren las siguientes herramientas:

- **PHP** (Versión 8.1 o superior) : Motor de lenguaje principal.
- **MariaDB o MySQL** (Versión 10.4+ / 8.0+) : Gestor de base de datos para las colecciones.
- **Composer** (Versión 2.x ): Gestor de librerías y dependencias de PHP.
- **Yii Framework** (Versión 2.0.x) : Framework PHP basado en el patrón MVC.
- **Servidor Web (Apache)** : Para servir la aplicación localmente.
- **Git** : Para el control de versiones del código.

