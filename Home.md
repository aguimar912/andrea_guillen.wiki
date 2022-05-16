
Este tutorial se realizó en un equipo con las siguientes características:
Computador Dell Inspiron 14
Sistema Operativo Ubuntu 16.04
Memoria Ram 4 GB
1. Como instalar el JDK de Java
Para Windows descargamos el JDK desde la siguiente dirección: revisar. Descargar JDK Java, elegimos la versión para Windows aceptamos y descargamos, el proceso de instalación se resume a un par de clics, pero si deseas lo puedes ver paso a paso en el siguiente tutorial  Cómo instalar Java 8 en Windows 10.

En Ubuntu lo podemos hacer desde la consola con los siguiente comandos, lo haremos con el usuario root caso contrario no permitirá instalar.

sudo apt-get update
sudo apt-get install default-jdk
Ponemos Y para aceptar, este proceso demora de acuerdo a la velocidad de la conexión a internet. Esperamos a que se instale y continuamos con el paso 2

2. Cómo instalar Eclipse
Finalmente debemos descargar Eclipse desde la siguiente dirección Descargar Eclipse Neon, lo descargamos de acuerdo a nuestro sistema operativo, elegimos Eclipse IDE for Java EE Developers y descargamos(Eclipse Neon (4.6) Release)

Una vez descargado lo descomprimimos y lo podemos copiar en la carpeta C: si estamos en Windows o en la carpeta /opt en Ubuntu.

Para descomprimir en Ubuntu utilizamos el siguiente comando desde una terminal y con permisos de root:

tar xvzf eclipse-jee-neon-R-linux-gtk-x86_64.tar.gz
Luego copiamos en la carpeta /opt:

cp -r eclipse /opt/
Cabe recalcar que Eclipse no se instala si no que trae un ejecutable el cual debemos ejecutar cada vez que lo queramos utilizar./span>