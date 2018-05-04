# Instalar Apache Stanbol en Ubuntu 18.04
Para ello, primero debemos tener instalado Maven y Java JDK 1.6 o superior.

## Instalar Java
Maven requiere que Java esté instalado, así que primero instalaremos Java. Para ello, basta con escribir los siguientes comandos en una terminal:

`sudo add-apt-repository ppa:webupd8team/java`

Añade el Oracle Java PPA a apt de nuestra máquina.

`sudo apt-get update -y`

Actualizamos nuestro paquete apt.

`sudo apt-get install oracle-java8-installer`

Instalamos la última versión estable de Java 8.

`java -version`

Comprobamos que la instalación ha sido correcta, y debemos leer por consola algo así:

`java version "1.8.0_91"`
`Java(TM) SE Runtime Environment (build 1.8.0_91-b14)`
`Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)`

## Instalar Maven

Basta con instalarlo desde el repositorio de software de Ubuntu

`sudo apt-get install maven`

## Instalar Apache Stanbol
Para ello, lo descargamos desde el repositorio oficial, mediante Subversion. Si no tenemos instalado Subversion, lo instalamos con 

`sudo apt-get install subversion`

Una vez esté instalado, nos traemos el código fuente de Apache Stanbol con el siguiente comando:

`svn co http://svn.apache.org/repos/asf/stanbol/trunk stanbol`

Cuando se haya descargado, dentro de la carpeta ejecutamos:

`mvn install -Dmaven.test.skip=true`

que nos permite una instalación sin ejecutar los tests (ya que tarda bastante tiempo).
Cuando haya acabado, navegamos hacia la carpeta launchers/full-war y dentro ejecutamos el comando:

`mvn clean package tomcat7:run`

Cuando finalice, nuestra instancia de Apache Stanbol estará corriendo en la dirección http://localhost:8080/stanbol. 