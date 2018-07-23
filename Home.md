Welcome to the DjangoSQLServer wiki!
## Connection between ubuntu 14.04 and SQL Server 2017 with Microsoft® ODBC Driver 17 for Linux.
First Install Driver unixODBC 2.2.14.
Download de package: 

***
`user@ubuntu:~$ wget http://archive.ubuntu.com/ubuntu/pool/main/u/unixodbc/unixodbc_2.2.14p2.orig.tar.gz`

***
Unzip de package:

***
`user@ubuntu:~$ tar xf unixodbc_2.2.14p2.orig.tar.gz`

***
Entramos en la carpeta creada al desempaquetar

***

`user@ubuntu:~$ cd unixODBC-2.2.14-p2`
 
***
Vamos a modificar el script configure
`nano configure`

Buscamos (con CTRL + W) la línea

LIB_VERSION="2:0:0"

y la remplazamos por

LIB_VERSION="1:0:0" 

***

Ahora se procede a la instalación de unixODBC

***

`user@ubuntu:~$ ./configure --disable-gui --disable-drivers --enable-stats=no --enable-iconv --with-iconv-char-enc=UTF8 --with-iconv-ucode-enc=UTF16LE`

***

`user@ubuntu:~$ make`

***

`user@ubuntu:~$ sudo make install`

***
