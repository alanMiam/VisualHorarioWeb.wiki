Contraseña
Se emplea la encriptación de la contraseña desde el servidor mediante una clase java
nombrada 'Encriptacion', la contraseña se encripta antes de ser enviada a la base 
de datos y se desencripta posterior al ser obtenida del request de un jsp o una consulta
query.

Inicio de sesión
Al iniciar sesión se le indica al usuario proporcionar su correo electrónico para ser 
identificado, el correo introducido se envía a un servlet para ser comparado con los 
correos electrónicos almacenados en la base de datos, ni no se encuentran coincidencias 
se presenta al usuario las opciones de registrarse o introducir un correo distinto, al 
encontrar el correo en la base de datos se solicita el ingreso de su contraseña para ser 
autenticado.