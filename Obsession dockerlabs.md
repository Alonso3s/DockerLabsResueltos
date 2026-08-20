Iniciamos este lab instalando la maquina en nuestro kali, luego de eso extraemos el archivo descargado de la maquina en la carpeta que querramos y luego en nuestra terminal vamos hasta esa carpeta extraida ahi dentro hay dos documentos que seran nuetra maquina.

Usamos el comando: `sudo bash auto_deploy.sh obsession.tar`
Tenemos la maquina vulnerable de ip: 172.17.0.2
Sabiendo esto podemos escanearla usando nmap
Con el comando:  `sudo nmap -p- -sVC --open -sS -n -Pn 172.17.0.2 -oN escaneo.txt`

-p-: Escaneo de puertos
-sVC: escaneo por defecto y servicios corriendo en cada puerto
-sS: escaneo de flags SYN(estado de los puertos)
-n: Desactiva DNS
-Pn: omite host activos
-oN: guarda los resultados en un archivo que se le indique, este caso **escaneo.txt**

PORT   STATE SERVICE VERSION
21/tcp open  ftp     vsftpd 3.0.5
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13 (Ubuntu Linux; protocol 2.0)
80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))

Visitamos en nuestro navegador de confianza la ip 172.17.0.2 y encontramos un sitio web http, al final del sitio web encontramos un correo asociado: russoski@dockerlabs.es

Gracias al escaneo y el correo, asumimos que "russoski" es un usuario
hacemos: `ftp 172.17.0.2`
user: anonymous
pass: (enter)

`get chat-gonza.txt`
`get pendientes.txt`

`cat chat-gonza.txt`
(russoski cocinando jaja)
`cat pendientes.txt`

Sabiendo esto podemos usar las herramientas de hydra
`hydra -l russoski -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2 -t 64`
Explicando el comando:
-l russoski: cuando sabemo el usuario usamos la minuscula( -l para usuario) seguido de russoski.
-P: contraseña que no conocemos, por eso va en mayuscula y luego le decimos el dicionario que queremos usar, en este caso rockyou.txt(pd: si da error: no encontro el directorio, puede deberse a que rockyou está comprimido, solucion: /usr/share/wordlists/rockyou.txt.gz, usar esa otra ruta hacia el archivo comprimido.
-t 64: hilos que usa hydra para probar contraseñas, por defecto son 16 pero lo aceleramos al ponerle 64 para que pruebe más posibles contraseñas a la vez.


Credenciales encontradas!!!
user: russoski
pass: iloveme

ftp russoski@172.17.0.2
La contraseña será la que encontramos antes: iloveme

Listo, tenemos acceso a todos los directorios.
Revisando encontré una fotico de frases que nunca dijo tesla, un sistema de python para contraseñas.
