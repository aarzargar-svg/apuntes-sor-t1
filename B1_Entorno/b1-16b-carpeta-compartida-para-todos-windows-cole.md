- **Alumno:** Aarón Zaragoza García 
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** b1-16b-carpeta-compartida-para-todos-windows-cole
- **Fecha de inicio:** 13/12/2026
- **Fecha de entrega:** 13/12/2026

---

## 🎯 Qué se pedía

Crear una carpeta compartida entre dos máquinas virtuales Windows 11 (W11-SRV y W11-CLI), configurar los permisos y comprobar que los usuarios podían acceder desde la red.

Había que crear cuatro usuarios (Juan, Pedro, María y Ana) en los dos equipos, compartir la carpeta `C:\Compartida` y conectarla como unidad de red `S:` desde el cliente.

También había que comprobar quién podía crear, modificar y borrar archivos, y quién era el propietario de cada archivo.

## ⌨️ Comandos y pasos importantes

- `Win + R` → `lusrmgr.msc`: crear los usuarios locales.
- `Win + R` → `compmgmt.msc`: abrir Administración de equipos.
- `ping -4 W11-SRV`: comprobar la conexión con el servidor.
- `net view \\W11-SRV`: ver los recursos compartidos.
- `net use S: \\W11-SRV\Compartida /persistent:yes`: conectar la carpeta como unidad de red.
- `New-Item -Path S:\juan_1.txt -ItemType File`: crear un archivo.
- `Get-SmbSession`: comprobar quién está conectado al servidor.
- `Get-SmbShareAccess -Name Compartida`: consultar los permisos del recurso compartido.
- `icacls C:\Compartida`: consultar los permisos NTFS.

## 🛠️ Qué he hecho

Primero he activado la detección de redes y el uso compartido de archivos en las dos máquinas virtuales.

Después he creado los usuarios Juan, Pedro, María y Ana tanto en el servidor como en el cliente, utilizando la misma contraseña de laboratorio.

A continuación, he creado la carpeta `C:\Compartida` en el servidor y he añadido los archivos iniciales. Después he configurado los permisos del recurso compartido y los permisos NTFS.

Desde el cliente he accedido al servidor y he conectado la carpeta compartida como unidad `S:`. He iniciado sesión con cada usuario y he realizado las acciones indicadas en la práctica, creando y borrando archivos.

Finalmente, he comprobado desde el servidor las sesiones activas y los archivos que habían quedado en la carpeta.

## 🚩 Qué me ha fallado y cómo lo he resuelto

Al principio, al intentar acceder a la carpeta compartida desde W11-CLI, Windows me pidió una contraseña porque los usuarios de los dos equipos no estaban configurados igual. Lo solucioné creando los mismos usuarios en ambos ordenadores y poniendo la misma contraseña para cada uno.

También hay que tener cuidado al configurar los permisos, porque los permisos de uso compartido y los permisos NTFS son diferentes. Para evitar problemas, comprobé que los usuarios tuvieran los permisos necesarios para crear y eliminar archivos.

Por último, el acceso como invitado no funcionaba debido a las restricciones de seguridad de Windows 11. Por eso utilicé usuarios con contraseña para acceder a la carpeta compartida.

## 🤔 Respuestas a las preguntas

1. En el Paso 5 el servidor te pidió contraseña y en el Paso 6, con juan , no. Explica con tus
palabras por qué. ¿Qué tendrías que hacer para que b1w11cli entrara en W11-SRV sin que
se la pidiera?

En el Paso 5 el servidor pidió contraseña porque no tenía ningún usuario llamado `b1w11cli`. Cada ordenador tiene sus propios usuarios y contraseñas.
En el Paso 6 no la pidió porque Juan tenía el mismo nombre de usuario y la misma contraseña en los dos equipos, así que Windows pudo comprobar sus credenciales automáticamente.
Para que `b1w11cli` entrara sin contraseña, tendría que crear ese mismo usuario también en el servidor y ponerle la misma contraseña.

2. Explica para qué sirve el juan del cliente y para qué sirve el juan del servidor. ¿Cuál de los
dos tiene los permisos sobre la carpeta?

El Juan del cliente sirve para iniciar sesión en W11-CLI y utilizar ese ordenador.
El Juan del servidor sirve para identificar al usuario cuando accede a los archivos compartidos de W11-SRV.
El que tiene los permisos sobre la carpeta es el Juan del servidor, porque es el equipo que almacena los archivos y controla sus permisos.

3. Explica la diferencia entre permisos del recurso compartido y permisos NTFS. Inventa
un ejemplo en el que una deje pasar y la otra no.

Los permisos del recurso compartido controlan lo que puedes hacer cuando accedes a una carpeta a través de la red. Los permisos NTFS controlan quién puede acceder a los archivos y qué acciones puede realizar.
Por ejemplo, si el recurso compartido permite Control total, pero los permisos NTFS solamente permiten Lectura, el usuario podrá entrar y ver los archivos, pero no podrá modificarlos ni borrarlos.

4. maria ha borrado un archivo de juan , y ana uno de pedro . Pon un ejemplo real de oficina
en el que esto sea un problema serio. ¿Qué cambiarías?

Por ejemplo, en una oficina donde varios empleados trabajan con documentos importantes de clientes, uno podría borrar accidentalmente el trabajo de otro empleado y provocar la pérdida de información.
Cambiaría los permisos NTFS para que cada empleado pudiera modificar y borrar sus propios archivos, pero no los de los demás. También crearía carpetas separadas para cada empleado.

5. En la empresa de tu tío hay 15 ordenadores en grupo de trabajo y 15 empleados. Una
empleada cambia su contraseña. ¿Qué hay que hacer para que siga entrando en la carpeta
compartida? ¿Qué te sugiere eso?

Habría que cambiar también la contraseña de su usuario en el ordenador que comparte la carpeta, para que coincidan las credenciales del cliente y del servidor.
Esto demuestra que administrar muchos ordenadores en un grupo de trabajo es complicado, porque hay que gestionar los usuarios y las contraseñas en cada equipo. Sería mejor utilizar un dominio con Active Directory para centralizar la administración.

6. ¿Por qué un tutorial que comparte la carpeta con la cuenta de invitado no funciona en
Windows 11 actual? Explícalo sin copiar el Fundament

Porque las versiones actuales de Windows 11 han aumentado la seguridad de las conexiones compartidas. Desde Windows 11 24H2 se exige la firma SMB y las conexiones de invitado no pueden cumplir ese requisito.
Por eso Windows bloquea el acceso de invitados. Lo correcto es utilizar usuarios con contraseña para acceder a las carpetas compartidas.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/e9_GA6v1j9E?si=IkP6Y_P8spZBlAs3
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

- [ ] Nada.