- **Alumno:** Aarón Zaragoza García 
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** b1-16a-red-basica-virtualbox-casa
- **Fecha de inicio:** 13/12/2026
- **Fecha de entrega:** 13/12/2026

---

## 🎯 Qué se pedía

Crear una red entre dos máquinas virtuales con Windows 11 Pro en VirtualBox, una como servidor (W11-SRV) y otra como cliente (W11-CLI). Había que instalarlas desde cero, conectarlas a una Red NAT llamada B1_LAB, comprobar que se comunicaban mediante ping y configurar una IP fija para el servidor.

## ⌨️ Comandos y pasos importantes

- `hostname` — muestra el nombre del equipo.
- `whoami /user` — muestra el usuario y su SID.
- `ipconfig /all` — muestra la configuración completa de red.
- `Get-NetConnectionProfile` — muestra el perfil de red.
- `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` — cambia el perfil a privado.
- `ping 192.168.100.X` — comprueba la conexión con el otro equipo.
- `arp -a` — muestra las direcciones IP y MAC de los equipos conocidos.
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — muestra la ruta predeterminada.
- `nslookup www.google.es` — comprueba la resolución DNS.

## 🛠️ Qué he hecho

Primero he creado la red NAT B1_LAB en VirtualBox y después he creado las dos máquinas virtuales, instalando Windows 11 Pro desde la ISO en cada una.
He activado EFI y TPM 2.0, he creado los usuarios locales y he cambiado los nombres de los equipos a W11-SRV y W11-CLI.
Después he conectado las dos máquinas a la red, he consultado sus direcciones IP, máscaras, puertas de enlace, DNS, servidores DHCP y direcciones MAC. También he comprobado que los SID fueran diferentes.
A continuación, he cambiado el perfil de red a privado, he creado una regla en el firewall para permitir el ping y he comprobado que las dos máquinas se comunicaban.
Por último, he configurado la IP fija 192.168.100.10 en el servidor y he comprobado que seguía teniendo conexión a Internet y que la configuración se mantenía después de reiniciar.

## 🚩 Qué me ha fallado y cómo lo he resuelto

Al principio, el primer ping no funcionaba aunque las dos máquinas estaban conectadas a la misma red. El problema era el firewall de Windows, que bloqueaba las solicitudes de ping. Lo solucioné cambiando el perfil de red a privado y creando una regla de entrada para permitir el ICMPv4.
También había que tener cuidado al instalar las máquinas, porque si se deja el cable conectado Windows intenta configurar una cuenta de Microsoft. Para evitarlo, desconecté el cable durante la instalación y creé un usuario local.
Otro error que podía provocar problemas era clonar la máquina del servidor para crear el cliente. Para evitarlo, instalé Windows desde cero en las dos máquinas y comprobé que sus SID fueran diferentes.

## 🤔 Respuestas a las preguntas

1. ¿Por qué Windows 11 exige EFI y TPM, y qué pasaría si no los activas?

EFI permite utilizar el arranque seguro, que comprueba que los archivos que se cargan al iniciar Windows sean fiables. El TPM es un componente de seguridad que guarda claves y ayuda a proteger las credenciales y el cifrado del disco. Si no activamos EFI o TPM 2.0 en VirtualBox, Windows 11 no arrancará correctamente o el instalador indicará que el equipo no es compatible.

2. ¿Por qué se instala Windows con el cable desconectado? ¿Qué te ahorras?

Porque Windows 11 intenta obligarnos a iniciar sesión con una cuenta de Microsoft cuando tiene conexión a Internet. Al desconectar el cable podemos crear directamente un usuario local. Así nos ahorramos tener que iniciar sesión con una cuenta Microsoft y facilitamos la preparación de las máquinas.

3. Explica con tus palabras los cinco datos de red, con el ejemplo de tu tabla.

- **Dirección IP:** es la dirección que identifica a cada equipo dentro de la red. Por ejemplo, el servidor tiene la 192.168.100.10.
- **Máscara de subred:** indica qué equipos pertenecen a la misma red. En esta práctica es 255.255.255.0.
- **Puerta de enlace:** es la dirección del router por el que salen los equipos cuando quieren comunicarse fuera de su red. En esta práctica es 192.168.100.1.
- **Servidor DNS:** traduce los nombres de las páginas web a direcciones IP para que podamos acceder a ellas.
- **Servidor DHCP:** es el encargado de repartir automáticamente la configuración de red, como la IP, la máscara, la puerta de enlace y el DNS.

4. ¿Por qué la puerta de enlace es la .1 en esta red?

Porque en la Red NAT de VirtualBox el router virtual utiliza la dirección 192.168.100.1. Es el encargado de comunicar las máquinas virtuales con otras redes y con Internet.

5. Has clonado una máquina en vez de instalar dos veces. ¿Qué comprobación lo detecta, y qué
fallará después?

Se detecta ejecutando el comando `whoami /user` en las dos máquinas y comparando los tres números largos que forman el SID del equipo. Si son iguales, significa que se ha clonado una máquina en vez de instalar Windows dos veces.
Después, cuando intentemos acceder a recursos que necesitan autenticación, como una carpeta compartida, puede aparecer un error indicando que la contraseña no es válida aunque esté bien escrita.

6. ¿Por qué el ping falla la primera vez, si las dos máquinas están bien conectadas?

Porque el firewall de Windows bloquea por defecto las solicitudes de ping que llegan de otros equipos. Para solucionarlo hay que cambiar el perfil de red a privado y crear una regla de entrada que permita las solicitudes ICMPv4.

7. ¿Qué cambia en la tarjeta del servidor después del Paso 8? Mira las líneas «DHCP habilitado»
y «Servidor DHCP».

Antes del Paso 8, el servidor recibe automáticamente su configuración de red mediante DHCP. Después de configurar la IP fija, la línea «DHCP habilitado» cambia de Sí a No y deja de aparecer la línea «Servidor DHCP», porque la dirección IP ya no se la está dando ningún servidor DHCP, sino que la hemos configurado manualmente.

8. ¿Por qué el servidor lleva IP fija y el cliente no?

Porque el servidor necesita mantener siempre la misma dirección IP para que los demás equipos puedan encontrarlo. Si cambiara de IP, los equipos que intentaran conectarse a él podrían dejar de encontrarlo. El cliente puede utilizar DHCP porque no necesita tener siempre la misma dirección.

9. En una empresa, ¿qué equipos llevarían IP fija y cuáles DHCP? Explícalo con el caso de la
gestoría.

En una gestoría, el ordenador de la jefa, que guarda las carpetas compartidas de los clientes, debería tener una IP fija para que la administrativa siempre pueda encontrarlo. También llevarían IP fija otros dispositivos que necesiten estar localizables, como servidores o impresoras de red.
En cambio, los ordenadores normales de los trabajadores podrían utilizar DHCP para recibir automáticamente su configuración de red. Así sería más fácil administrar la red y no habría que configurar manualmente cada ordenador.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/_mvH5WmXPPU?si=a59zrcpxr8w7cc9y
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

- [ ] Nada.