# Instalar Apache Stanbol en Linux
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

Para instalar Maven, basta con hacer 
