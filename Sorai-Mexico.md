
# Sorai Mexico [Visitame](http://sorai.tk)
***

![](https://bakertillybr.com.br/wp-content/uploads/2018/02/mercado-logistica.png)


**** 

## Sistema de Logística 
### ## Versión 1.0.0.0 


## 1	Introducción 
1.1	Propósito del documento  
 
Este documento pretende especificar todas las características del sistema de Logística, para que así los desarrolladores tengan una guía permanente sobre las características a desarrollar requeridas por el cliente. 
  
1.2	Alcance de Producto  
 
A continuación se describen las características que describen el alcance de este producto: 
 
En alcance: 
 
 
a)	Diseño web adaptable 
b)	Autentificación por medio de un nombre de usuario y una contraseña. 
c)	Administración de Módulos  
d)	Administración de Perfiles de usuario.  
e)	Alertas push a los usuarios  
f)	Documentación 
 
 
Fuera de alcance: 
 
a)	Seguridad 
b)	Disponibilidad 
c)	Alojamiento 
d)	Presencia online 

## 2	Descripción General 
 
2.1	Requerimientos 
 
 
Servidor 
 
Servidor local  
MySQL 
Framewaork Bootstrap 
PHP 5.6 
Memoria de 4 GB 
Disco de 80 GB 
 
 
 
Usuario 
 
Navegador Mozilla superior a 58 
Navegador Chrome superior a 60 
Java 8u161 
Conexión ADLS mínimo de 3 MB 


  
2.2	Supuestos 
  
Suposiciones:  
•	La aplicación debe ser ejecutada navegador Chrome versiones superiores a la 60.0.0 y Mozilla Firefox versión superior a las 58 
•	Se necesitara tener actualiza Java a su última versión  
•	Conexión Mínima de ADLS 3 MB 
•	El usuario solamente puede estar conectado en un dispositivo a la vez. • El usuario ha utilizado anteriormente sistemas Web 
 

2.3	Diagrama Arquitectónico 
![](https://img-17.ccm2.net/1NlxP-sRCWV1jOXtG8xvg_sOv6Q=/2c874a5c0b8a42a49b41fd6e5b385c33/ccm-encyclopedia/cs-images-3-tier.gif)

Arquitectura

Dentro de este aspecto, podemos basarnos en el modelo, vista controlador o MVC 

Modelo
Este miembro del controlador maneja las operaciones lógicas, y de manejo de 
Información, para resultar de una forma explicable y sin titubeos. Cada miembro debe ser meticulosamente llamado, con su correcto nombre y en principio, con su verdadera naturaleza: el manejo de información, su complementación directa.

Vista

Al final, a este miembro de la familia le corresponde dibujar, o expresar la última 
Forma de los datos: la interfaz gráfica que interactúa con el usuario final del 
Programa 

Controlador

Con este apartado podemos controlar el acceso (incluso todo) a nuestra
Aplicación y esto puede incluir: archivos scripts y/o cualquier tipo de información 
que permita la interfaz

![](https://prestashop5estrellas.files.wordpress.com/2010/03/mvc_secuencia2.gif)








