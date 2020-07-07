Este proyecto es el encargado de conectarse al servidor FTP y se encargara de mandar los archivos hacia este, para inciar la aplicacion necesita de neat beans y el jdk, ademas de la libreria jdom, esto en caso de que el proyecto se la pidiera, en todo caso va agregada a este, para iniciar la aplicacion debe dar click en el menu luego en cargar jugador, luego de eso aparecera una interfaz donde se debe loguear como cliente, para esto debe haber agregado un cliente con su respectiva contraseña desde el servidor sino no lograra realizar el login luego de esto aparecera una interfaz sensilla en la cual hay un boton para escoger el archivo a mandar y luego otro boton al lado el cual confirma el envio, en el combo box de la derecha se cargaran todos los archivos que usted mande al servidor y de ahí podra escoger una para traerlo desde el servidor, para traerlo solo debe precionar el botón que esta abajo del combobox, los archivos que se traen se guardan en una carpeta llamada usuarios con el respectivo nombre del cliente que este en ese momento haciendo las consulta, es necesario conexion a internet.


ProyectoRedesCliente: Esta es la parte del proyecto es la que se encarga de realizar envios de escoger los archivos que se desean cargar en el servidor, 
ademas de traer los archivos que se encuentren alojados en el servidor si el cliente lo desea.


Como correr el proyecto:
Se inserta la ip del server

![](https://github.com/LuisBrenes1703/ProyectoRedesCliente/blob/master/InsertarIp.png)



Se carga la opción que se deseea hacer en este caso se escoge la de cargar jugador por un error en el nombre.

![](https://github.com/LuisBrenes1703/ProyectoRedesCliente/blob/master/CargarOpcion.png)




Se realice el login del cliente: 


![](https://github.com/LuisBrenes1703/ProyectoRedesCliente/blob/master/Login.png)



Escoge el archivo y luego lo envia, en el combo box se van a cargar los archivos que ya se han subido al server si se desea traer un archivo al cliente nada mas se selecciona en el combo y se le da al botón de traer archivo.


![](https://github.com/LuisBrenes1703/ProyectoRedesCliente/blob/master/EnviarArchivos.png)




Construido con el id Neat Beans en lenguaje de programación java, se utilizo la libreria jdom al igual que los servidores de la base de datos de mysql que nos brinda la Universidad de Costa Rica.


Autor: Luis Fernando Brenes Sanabria