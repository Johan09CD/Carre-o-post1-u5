# Proyecto: Gestión de Tareas con Servlets

Aplicación web desarrollada en Java que implementa el uso de Servlets y JSP para gestionar una lista de tareas en memoria. Permite listar, agregar y eliminar tareas utilizando los métodos HTTP GET y POST, aplicando validación en el servidor y el patrón Post/Redirect/Get (PRG).

## Objetivo

Implementar un Servlet funcional que procese peticiones HTTP, maneje formularios HTML, valide datos en el servidor y transfiera información a una vista JSP.

## Requisitos

- Java JDK 17 o superior
- Apache Maven 3.8+
- Apache Tomcat 10.x (compatible con Jakarta EE)
- IntelliJ IDEA o Eclipse
- Navegador web (Chrome, Firefox)

## Compilar el proyecto

Desde la raíz del proyecto, ejecutar:
mvn clean package


El archivo generado se ubicará en:
target/gestion-tareas-1.0-SNAPSHOT.war


## Despliegue en Tomcat

1. Copiar el archivo WAR a la carpeta `webapps` de Tomcat.

Ejemplo en Windows:
copy target\gestion-tareas-1.0-SNAPSHOT.war C:\ruta\tomcat\webapps\


2. Iniciar o reiniciar el servidor Tomcat.

3. Acceder desde el navegador:
http://localhost:8080/gestion-tareas/tareas


## Ejecución desde el IDE

1. Importar el proyecto como Maven en IntelliJ IDEA.
2. Configurar un servidor Tomcat (SmartTomcat o Local).
3. Ejecutar el proyecto.

## Funcionalidades

- Listar tareas (GET)
- Agregar nuevas tareas (POST)
- Eliminar tareas (POST)
- Validación de formulario (campo obligatorio)
- Aplicación del patrón PRG para evitar reenvío de formularios

## Verificación del funcionamiento

- Al iniciar, se muestran tareas precargadas
- Al agregar una tarea válida, se actualiza la lista
- Si el campo está vacío, se muestra un mensaje de error
- Al eliminar una tarea, desaparece de la lista
- La URL permanece en `/tareas` después de cada acción

## Capturas de pantalla

### Lista de tareas
![Tareas](img/Tareas.png)

### Agregar tarea
![Agregar](img/Agregar.png)

### Tarea agregada
![Agregada](img/Agregada.png)
## Autor

Johan