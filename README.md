# Grupo 2: Servidor de base de datos y servidor de archivos (Samba)

**Estudiante:** Luis Illescas  
**Asignatura:** Sistemas Operativos  
**Semana:** 8  
**Institución:** Instituto Superior Tecnológico Sudamericano  

**Figura 1. Esquema general de los servidores de bases de datos y Samba.**

![Diagrama de servidores](<imagenes8/Servidores de bases de datos y Samba.png>)

---

## 1. Introducción

En este trabajo investigué dos servicios que se usan mucho en empresas e instituciones: los servidores de bases de datos y Samba.

Un servidor de bases de datos guarda información ordenada para que las aplicaciones puedan consultarla. MariaDB y MySQL son dos opciones conocidas. Samba, por su parte, permite compartir archivos entre computadoras, incluso cuando unas usan Linux y otras Windows.

En las siguientes páginas explico para qué sirven, cómo se instalan y qué cuidados básicos ayudan a mantenerlos seguros.

**Figura 1. Esquema general de los servidores de bases de datos y Samba.**

![Diagrama de servidores](imagenes8/Servidores de bases de datos y Samba.png
)

## 2. Objetivos

## Objetivo general

Conocer cómo funcionan los servidores de bases de datos y Samba, y entender para qué se usan en una red.


## Objetivos específicos

- Comparar MariaDB y MySQL.
- Entender cómo se conecta una aplicación con un servidor de bases de datos.
- Conocer algunos comandos básicos de instalación y configuración.
- Explicar cómo Samba permite compartir archivos.
- Identificar algunas medidas para proteger la información.
  
## 3. ¿Qué son y cómo funcionan?

### 3.1. Servidor de bases de datos

Es un programa que guarda información de forma organizada y permite que las aplicaciones la consulten. Por ejemplo, una institución puede guardar en una base de datos la información de sus estudiantes, docentes y calificaciones.

### 3.2. Conexión entre cliente y servidor

El cliente es la computadora o aplicación que solicita información. El servidor la recibe y responde cuando el usuario tiene permiso.

Por lo general, la conexión funciona así:

1. El cliente intenta conectarse al servidor.
2. Lo ubica usando su dirección IP y un puerto.
3. El servidor revisa el usuario y la contraseña.
4. Si los datos son correctos, el cliente envía una consulta.
5. El servidor responde con el resultado.
 
### 3.3. MariaDB

MariaDB es un programa que permite crear y administrar bases de datos. Es de código abierto y surgió como una alternativa a MySQL.

### 3.4. MySQL

MySQL también sirve para organizar y consultar datos. Se utiliza en páginas web, aplicaciones y sistemas de diferentes empresas.

### 3.5. Semejanzas y diferencias entre MariaDB y MySQL

Los dos trabajan con bases de datos y usan SQL. También permiten crear tablas, usuarios y consultas. Se diferencian principalmente en quién los desarrolla y en algunas de sus funciones.

| MariaDB | MySQL |
|---|---|
| Es un proyecto de código abierto. | Actualmente lo desarrolla Oracle. |
| Surgió como una alternativa a MySQL. | Es uno de los gestores de bases de datos más conocidos. |
| Tiene algunas funciones propias. | También cuenta con sus propias herramientas y versiones. |
| Es compatible con muchas aplicaciones hechas para MySQL. | Se usa en una gran variedad de aplicaciones. |

### 3.6. Servidor de archivos

Es un equipo que guarda archivos para que otras computadoras de la red puedan utilizarlos. Por ejemplo, en una oficina se puede tener una carpeta compartida para que todos trabajen con los mismos documentos.

### 3.7. SMB y Samba

SMB es una forma de compartir archivos y carpetas en una red, muy usada en Windows. Samba permite que Linux también trabaje con este sistema. Así, una computadora Windows puede acceder a una carpeta guardada en un servidor Ubuntu.

## 4. Paquetes, comandos y configuración

### 4.1. Instalación de MariaDB

Primero se actualiza la lista de paquetes:

sudo apt update

Luego se instala MariaDB:

sudo apt install mariadb-server

Para iniciar el servicio:

sudo systemctl start mariadb

Y para revisar si está funcionando:

sudo systemctl status mariadb

También se puede ingresar a la consola con:

sudo mariadb
 
### 4.2. Instalación de MySQL

Si se desea trabajar con MySQL, los comandos son parecidos:

sudo apt update
sudo apt install mysql-server

Para revisar el estado del servicio:

sudo systemctl status mysql

### 4.3. Configuración de seguridad

MariaDB incluye una herramienta que ayuda a revisar algunas opciones básicas de seguridad. Se ejecuta así:

sudo mariadb-secure-installation

### 4.4. Crear una base de datos y un usuario

Dentro de la consola de MariaDB se puede crear una base de datos:

CREATE DATABASE institucion;

También se puede crear un usuario:

CREATE USER 'estudiante'@'localhost'
IDENTIFIED BY 'ClaveSegura123!';

Para consultar las bases de datos creadas:

SHOW DATABASES;
 
### 4.5. Asignar permisos con GRANT

Después de crear un usuario, hay que definir qué acciones puede realizar. En este ejemplo podrá consultar e insertar información en la base institucion:

GRANT SELECT, INSERT
ON institucion.*
TO 'estudiante'@'localhost';

### 4.6. Puerto 3306

MariaDB y MySQL suelen utilizar el puerto 3306 para recibir conexiones. Si otros equipos necesitan conectarse, se debe revisar la configuración, los permisos del usuario y el firewall. Es mejor limitar quién puede conectarse, en vez de permitir el acceso a cualquier equipo.
### 4.7. Respaldos con mysqldump

Los respaldos sirven para tener una copia de la información por si ocurre algún problema. Para guardar una copia de la base institucion se puede usar:

mysqldump -u root -p institucion > respaldo.sql

Esto crea un archivo llamado respaldo.sql. Para recuperar la información en una base de datos existente:

mysql -u root -p institucion < respaldo.sql

### 4.8. Instalación de Samba

Primero se actualizan los paquetes y después se instala Samba:

sudo apt update
sudo apt install samba

Para revisar el servicio:

sudo systemctl status smbd

### 4.9. Configuración de Samba

La configuración de Samba se encuentra en este archivo:

/etc/samba/smb.conf

Se puede abrir con nano:

sudo nano /etc/samba/smb.conf

Al final del archivo se puede agregar una sección como esta para compartir una carpeta:

[Documentos]
   path = /srv/samba/documentos
   browseable = yes
   read only = no
   valid users = luis
 
### 4.10. Usuarios de Samba
Primero se crea el usuario en Ubuntu:

sudo adduser luis

Después se agrega a Samba y se le asigna una contraseña:

sudo smbpasswd -a luis

### 4.11. Comprobar la configuración

Antes de reiniciar Samba, conviene revisar que la configuración no tenga errores:

testparm

Luego se reinicia el servicio para aplicar los cambios:

sudo systemctl restart smbd

### 4.12. Acceso desde Windows

Desde el Explorador de archivos de Windows se puede escribir la dirección del servidor y el nombre de la carpeta compartida:

\\192.168.1.100\Documentos

La dirección IP del ejemplo debe reemplazarse por la dirección real del servidor.
 
### 4.13. Otras opciones: NFS y SFTP

Además de Samba, existen otras formas de compartir o transferir archivos:

- NFS: se usa sobre todo para compartir carpetas entre equipos Linux o Unix.
- SFTP: permite transferir archivos de forma segura.
- Samba: resulta útil cuando se necesita compartir archivos entre Windows y Linux.
  
## 5. Ejemplo de uso

### 5.1. Servidor de bases de datos
Imaginemos que una institución necesita guardar los datos de sus estudiantes. Puede crear una base de datos llamada institucion y, dentro de ella, una tabla para registrar sus nombres y correos:

CREATE TABLE estudiantes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    correo VARCHAR(100)
);

Para agregar un estudiante:
INSERT INTO estudiantes (nombre, correo)
VALUES ('Sara Rodriguez', 'sara@email.com');

Y para revisar los registros:
SELECT * FROM estudiantes;

De esta manera, una aplicación conectada al servidor puede guardar y consultar la información.

### 5.2. Servidor Samba

En una oficina donde se usan computadoras Windows y un servidor Ubuntu, Samba puede ayudar a compartir documentos. Se crea una carpeta, se configura quién puede entrar y luego los usuarios la abren desde Windows usando la dirección del servidor.

## 6. Seguridad y buenas prácticas

Al configurar estos servicios, es importante cuidar la información. Algunas medidas sencillas son:

- Usar contraseñas seguras.
- Crear usuarios para las personas que necesitan acceder.
- Dar a cada usuario solo los permisos que necesita.
- Mantener los servicios actualizados.
- Hacer copias de seguridad con frecuencia.
- Limitar las conexiones desde otros equipos.
- Evitar que las carpetas compartidas queden abiertas para todos.

Estos cuidados ayudan a reducir el riesgo de que alguien acceda sin permiso o de perder información.

## 7. Problemas comunes

Al instalar o configurar estos servicios pueden aparecer algunos inconvenientes. En la tabla se muestran ejemplos de qué revisar:

| Problema | Qué se puede revisar |
|---|---|
| MariaDB no inicia. | Consultar su estado con `sudo systemctl status mariadb`. |
| No se puede ingresar a MySQL. | Revisar el usuario y la contraseña. |
| No hay conexión por el puerto 3306. | Revisar la red y el firewall. |
| No se puede crear un respaldo. | Comprobar los permisos y la ubicación del archivo. |
| Samba no inicia. | Revisar el estado del servicio `smbd`. |
| Hay un error en `smb.conf`. | Ejecutar el comando `testparm`. |
| Windows no encuentra la carpeta. | Verificar la IP y el nombre de la carpeta compartida. |

Cuando aparece un error, es mejor leer el mensaje completo antes de cambiar la configuración. Muchas veces ahí se encuentra una pista sobre lo que está fallando.

## 8. Mi aporte personal
Mi parte en este trabajo fue investigar los servidores de bases de datos. Antes conocía las bases de datos, pero no tenía muy clara la diferencia entre MariaDB y MySQL ni cómo se conecta una aplicación con el servidor.

Lo que más entendí fue que el servidor revisa los permisos antes de entregar la información. También aprendí que no es necesario dar acceso completo a todos los usuarios.

De Samba me pareció interesante que permite compartir carpetas entre Windows y Linux. Este tema me sirve para mis estudios de Desarrollo de Software, porque muchos proyectos utilizan bases de datos.

## 9. Conclusiones
Con esta investigación entendí mejor cómo se guardan y se comparten los datos dentro de una red. MariaDB y MySQL permiten organizar información, mientras que Samba facilita compartir archivos entre computadoras Windows y Linux. También aprendí que es importante cuidar los permisos, las contraseñas y los respaldos.

## 10. Referencias

- MariaDB. (s. f.). Documentación oficial. https://mariadb.com/docs/
- MySQL. (s. f.). MySQL Reference Manual. https://dev.mysql.com/doc/
- Ubuntu. (s. f.). Ubuntu Server Documentation. https://documentation.ubuntu.com/server/
- Samba. (s. f.). Documentación oficial de Samba. https://www.samba.org/samba/docs/
- Samba. (s. f.). smb.conf – Configuration file for the Samba suite. https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html
  
Fin del informe – Semana 8
