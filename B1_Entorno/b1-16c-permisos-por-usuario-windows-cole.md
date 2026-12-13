- **Alumno:** Aarón Zaragoza García 
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** b1-16c-permisos-por-usuario-windows-cole
- **Fecha de inicio:** 13/12/2026
- **Fecha de entrega:** 13/12/2026

---

## 🎯 Qué se pedía

Configurar los permisos NTFS de la carpeta compartida `C:\Compartida` para que cada usuario tuviera unos permisos diferentes:

- **Juan y Pedro:** poder leer, crear, modificar y borrar archivos.
- **María:** poder consultar y leer archivos, pero sin crear ni borrar.
- **Ana:** no tener ningún acceso a la carpeta.

También había que comprobar los permisos mediante el acceso efectivo de Windows y probarlos desde cada usuario en la unidad `S:`.

## ⌨️ Comandos y pasos importantes

- `Win + R` → `compmgmt.msc`: abrir Administración de equipos.
- Entrar en Herramientas del sistema → Carpetas compartidas → Recursos compartidos → Compartida → Seguridad.
- Abrir Opciones avanzadas y deshabilitar la herencia convirtiendo los permisos heredados en explícitos.
- Quitar los grupos Usuarios autentificados y Usuarios.
- Añadir a Juan y Pedro con permisos de Modificar.
- Añadir a María con permisos de Lectura y ejecución.
- No añadir a Ana.
- Comprobar los permisos desde Acceso efectivo.
- Entrar con cada usuario en la unidad `S:` para comprobar que los permisos funcionan.

## 🛠️ Qué he hecho

He accedido a Administración de equipos y he abierto las propiedades de la carpeta Compartida.
Primero he comprobado los permisos que tenía cada usuario antes de realizar los cambios. Después he cortado la herencia y he quitado los grupos que permitían acceder a todos los usuarios.
A continuación, he configurado los permisos individualmente: Juan y Pedro con Modificar, María con Lectura y ejecución y Ana sin ningún permiso.
Finalmente, he comprobado el acceso efectivo y he iniciado sesión con cada usuario para probar que podían realizar únicamente las acciones permitidas.

## 🚩 Qué me ha fallado y cómo lo he resuelto

Al principio, cortar la herencia no eliminaba los permisos que tenían los usuarios. Esto ocurría porque Windows convertía los permisos heredados en permisos propios, por lo que tuve que eliminar manualmente los grupos.
También podía aparecer un error de acceso denegado al intentar cambiar los permisos desde el Explorador de archivos. Lo solucioné utilizando Administración de equipos, que se ejecuta con permisos de administrador.
## 🤔 Respuestas a las preguntas

1. Explica con tus palabras por qué cortar la herencia no fue suficiente para quitarle a maria
el permiso de borrar.

Porque al cortar la herencia los permisos anteriores no desaparecen, simplemente dejan de heredarse y se convierten en permisos propios de la carpeta. María seguía teniendo permisos a través de los grupos Usuarios autentificados y Usuarios. Por eso tuve que eliminar esos grupos y darle permisos individuales.

2. El recurso compartido sigue diciendo Todos: control total. ¿Por qué maria no puede
borrar? ¿Y si lo cambiaras a Todos: leer, qué pasaría con juan ?

Porque Windows aplica tanto los permisos del recurso compartido como los permisos NTFS, y siempre prevalece el más restrictivo. Aunque Todos tenga control total en el recurso compartido, María solamente tiene lectura en NTFS, así que no puede borrar.
Si cambiara Todos a lectura, Juan tampoco podría crear ni borrar archivos a través de la red, aunque tuviera permisos de Modificar en NTFS.

3. ana ve que Compartida existe, pero no entra. Pon un ejemplo real en el que sería mejor que
ni siquiera supiera que existe.

Por ejemplo, una empresa que tiene una carpeta con información confidencial de sus clientes. Un técnico externo que viene a reparar los ordenadores no debería poder ver ni siquiera que existe esa carpeta, para proteger la privacidad de los clientes.

4. Si mañana entran tres becarios más como maria , tendrías que añadir tres filas a la lista.
Propón una forma mejor de organizarlo. Pista: Windows tiene grupos.

Crearía un grupo llamado Becarios y añadiría a María y a los nuevos becarios dentro de ese grupo. Después asignaría al grupo los permisos de Lectura y ejecución. Así, cuando entre un nuevo becario, solamente tendría que añadirlo al grupo sin modificar los permisos de la carpeta.
También podría crear un grupo llamado Gestores para Juan y Pedro con permisos de Modificar.

5. Compara tu tabla de predicción con la de resultado. Si alguna casilla falló, explica por qué. Si
acertaste todas, explica cuál te costó más predecir.

La tabla final debería coincidir con la predicción: Juan y Pedro pueden realizar todas las acciones, María solamente puede abrir y leer archivos y Ana puede ver que existe la carpeta, pero no entrar.
Lo que más me costó predecir fue el caso de Ana, porque puede ver que la carpeta compartida existe, aunque no tenga permisos para acceder a su contenido.

6. ¿Por qué Administradores y SYSTEM tienen que estar siempre en la lista de una carpeta de
datos?

Porque Administradores necesita tener control total para poder gestionar los permisos y solucionar problemas. SYSTEM también necesita acceso para que Windows pueda realizar tareas internas y de mantenimiento. Si los quitáramos, podríamos provocar problemas de administración y funcionamiento del sistema.

7. Eres administrador del servidor y, aun así, el Explorador no te dejó entrar en C:\Compartida .
¿Por qué? ¿Y por qué Administración de equipos sí pudo cambiar los permisos?

Porque el Explorador de archivos no se ejecuta con permisos elevados de administrador debido al UAC. Al quitar los grupos anteriores, mi usuario dejó de tener acceso a la carpeta.
En cambio, Administración de equipos se ejecuta con permisos de administrador, por lo que puede modificar los permisos de seguridad aunque el usuario no tenga acceso normal a la carpeta.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/wqGXGcWeKl0?si=uXrg6sglGuXFxFz_
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

- [ ] Nada.