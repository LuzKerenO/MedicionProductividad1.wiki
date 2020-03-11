## Requerimientos

Para ejecutar la aplicación final, el usuario deberá tener instalado el servidor Glassfish, así como Java EE 8 Web. 
Se requiere MySQL Server 8.0 o superior (librerías JDBC) para la base de datos.
Se requiere también un navegador como Google Chrome o Firefox.
Versión de Java JDK8.

## Instalación

Para la instalación del software será necesario contar con una computadora para realizar el hosteo. La computadora deberá contar con los requerimientos señalados (JDK 8, navegador Google Chrome o Firefox) y que pueda ejecutar Glassfish.

Se tiene que instalar la base de datos, se recomienda administrar a través de phpMyAdmin con Xampp.

Se ejecuta Xampp, se abre el navegador y se abre el localhost/dashboard, se selecciona phpMyAdmin y se importa la base de datos. 

La URL, usuario y contraseña determinados para la base de datos, se modifican en la clase Conexion.java del proyecto, en caso de ser distintos a los asignados.

El puerto en que se debe realizar el hosteo del proyecto es el 8080, y se podrá acceder a través del navegador, en caso de acceso remoto, se debe abrir el puerto para generar la conexión.

### Pruebas manuales
Algunas de las pruebas para probar la funcionalidad son:

| Función de prueba | Dato introducido | Respuesta esperada | 
| ----------------- | ---------------- | -------------------|
| Cálculo de porcentaje de tiempo por pieza | Métrica: 2, Operador: 5 | 0.1 |
| Cálculo de porcentaje de piezas de retrabajo | Métrica: 25, Operador: 30 | 0.2083 |
| Cálculo de porcentaje de piezas completas | Métrica: 50, Operador: 25 | 0.125 |
| Cálculo de porcentaje de piezas de desecho | Métrica: 2, Operador: 3 | 0.1666 |
| Cálculo de porcentaje de bono de empleado | 0.1, 0.2083, 0.125, 0.1666 | 0.60 |
| Cálculo de bono otorgado | 800, 0.60 | 480 |


## Configuración

**Glassfish:** 
La descarga se puede realizar en: https://javaee.github.io/glassfish/

**JDK 8:**
La descarga se puede realizar en: https://www.oracle.com/java/technologies/javase-jdk8-downloads.html

**Java EE 8:**
La descarga se puede realizar en: https://www.oracle.com/mx/java/technologies/java-ee-glance.html

**Xampp:**
La descarga se puede realizar en: https://www.apachefriends.org/es/index.html

**Google Chrome o Firefox:**
Se pueden descargar respectivamente en: https://www.google.com.mx/chrome/?brand=CHBD&gclid=Cj0KCQjw9ZzzBRCKARIsANwXaeL06Xak8EXfmCNKivKM7pIv2rLiUD3FtWcK56q9ZDuCGloT_XXMIc0aAh87EALw_wcB&gclsrc=aw.ds y https://www.mozilla.org/es-MX/firefox/new/

## Uso

**Usuarios finales (Administradores)**
Como en esta etapa se trabajó en la funcionalidad, en este manual se mostrarán los prototipos de la interfaz con la que trabajará el usuario.

Inicio de sesión a través de usuario y contraseña.
![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/Web%201920%20%E2%80%93%202.png)
Tablero con secciones Métricas, Bonos, Empleados y Registro mensual.
![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/Web%201920%20%E2%80%93%201.png)
Apartado de métricas del mes.
![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/Web%201920%20%E2%80%93%203.png)
Apartado de bonos.
![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/Web%201920%20%E2%80%93%205.png)
Apartado de empleados.
![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/Web%201920%20%E2%80%93%207.png)
Historial de empleado.
![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/Web%201920%20%E2%80%93%208.png)
Registro mensual.
![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/Web%201920%20%E2%80%93%209.png)
## Contribución
**Clonar un repositorio**

Para clonar un repositorio, primero se debe instalar GitBash  en nuestra computadora, y nos dirimos a la dirección del repositorio en el navegador. Damos click en el botón de Clone or download para obtener la URL del repositorio.

![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/clone.png)

En Git Bash escribimos el comando "git clone" y pegamos la dirección copiada del repositorio.
**Crear branch**

Nos dirigimos al repositorio en el botón de Branch, le damos click y comenzamos a escribir el nombre que queremos darle al branch, si este no existe aparece la opción "Create branch"

![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/branch.png)

**Enviar pull request**

Nos dirigimos a la pestaña Pull Requests, y damos click en el botón New pull request. Para que sea posible, debe haber cambios entre los branches que se desea realizar el Pull request.

![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/pull%20request.png)

**Merge**

En el apartado de Pull Requests, podemos revisar las solicitudes de Pull Request, y si no existen conflictos, aparece la opción de Merge.

![alt text](https://github.com/LuzKerenO/MedicionProductividad/blob/master/Imagenes/merge.png)


## Roadmap

Durante la fase II de este proyecto, se trabajará en la construcción de una Web App con Java, por lo que se trabajará en los controladores y las vistas del proyecto, así como la conexión a base de datos.
