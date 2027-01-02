# Laboratorio: Active Directory con Windows Server

Laboratorio práctico en el que monto un dominio, creo usuarios y grupos, comparto una carpeta con
permisos y compruebo que el control de acceso funciona.

## Entorno
- VirtualBox con dos máquinas virtuales: Windows Server (evaluación) y Windows 11 (evaluación)
- Dominio: [homelab.local] | Servidor: [DC01] | Cliente: [Cliente01Win11]

| Categoría | Elemento/Nombre | Detalle/Configuración | Notas |
|---|---|---|---|
| Dominio | homelab.local | Bosque nuevo | Gestión centralizada de identidades |
| Servidor | DC01 | Windows Server 2022 (IP:192.168.10.10) | Controlador de dominio y servidor DNS |
| Cliente | Cliente01Win11 | Windows 11 PRO (IP:192.168.10.20)  | Apuntando al DNS (192.168.10.10) |
| OU Principal | Empresa | Contiene sub-OUs: Usuarios, Grupos, Equipos | Estructura jerárquica de objetos |
| Usuario1 | Ana López (alopez) | Miembro del grupo "GRP_Ventas" | Con acceso de lectura/escritura a carpeta |
| Usuario2 | Carlos Ruiz (cruiz) | Usuario estándar del dominio (sin grupo) | Usado para validar denegación de acceso |
| Grupo | GRP_Ventas | Grupo de Seguridad / Ámbito Global | Controla permisos sobre recursos de ventas |
| Recurso Compartido | \\DC01\Datos_Ventas | Ruta local: "C:\Datos_Ventas" | Compartido: Todos (Control Total) / NTFS: GRP_Ventas (Modificar) |

## Pasos
### 1. Configuración de red del servidor
Abrimos "Conexiones de red" o "Windows + R > ncpa.cpl". Clic derecho al adaptador > propiedades > TCP/IPv4.
Y aplicamos los valores de la "Dirección IP", "Máscara de subred" y "DNS preferido". Como en la siguiente imagen:

![IP estática del servidor](HomeLabAD/01-ip-estatica-servidor.png)


### 2. Instalación del rol y creación del dominio
Dentro del Administrador del servidor vamos a: Administrar > Agregar roles y características.
Seleccionamos "siguiente" hasta "roles del servidor" y marcamos "Servicios de dominio de Active Directory" (aceptamos agregar características).
Instalamos y cerramos el asistente.

![Rol AD DS](HomeLabAD/02-instalacion-rol-adds.PNG) 

Ahora, volvemos dentro del Administrador del servidor vamos a la bandera amarilla de las notificaciones. Seleccionamos "Promover este servidor a controlador de dominio". Seleccionamos "Agregar un nuevo bosque". Introducimos el nombre del dominio raiz (en este caso "homelab.local"). Ponemos una contraseña para el modo de restauración y seleccionamos "siguiente" hasta poder instalar.

![Creación del dominio](HomeLabAD/03-creacion-dominio.PNG)

Una vez reiniciado, verificamos si podemos acceder usando el dominio y la cuenta administrador. Introducimos "nombre dominio raiz\Administrador" (en este caso "HOMELAB\Administrador").

![Verificación](HomeLabAD/04-verificacion-dominio.PNG)


### 3. Unidad organizativa, usuarios y grupo
Volvemos al menú del Administrador del servidor y vamos a: "Herramientas > Usuarios y equipos de Active Directory".

**Crear Unidad Organizativa (OUs):**
Para crear una nueva Unidad Organizativa (OUs), hacemos clic derecho sobre "el nombre del dominio" > Nuevo > Unidad Organizativa. Le ponemos un nombre (en este caso, Empresa) y desmarcamos "Proteger contenedor..." (esto permitirá borrarlo de forma más fácil si es necesario). I dentro de la OUs creamos tres sub-OUs: Usuarios, Grupos y Equipos.

![OU](HomeLabAD/05-unidad-organizativa.PNG)

**Crear usuarios:**
Clic derecho en la OUs "Usuarios" > Nuevo > Usuario. Creamos al menos un par de usuarios (en este caso Ana Lopez (alopez) y Carlos Ruiz (cruiz)). Asignamos una contraseña a los nuevos usuarios y desmarcamos "el usuario debe cambiar la contraseña..." (para agilizar las pruebas).

![Usuarios](HomeLabAD/06-usuarios.PNG)

**Crear grupos y asignar miembros:**
Clic derecho en la OUs "Grupos" > Nuevo > Grupos. Le asignamos un nombre al nuevo grupo (en este caso "GRP_Ventas") y seleccionamos "Ámbito: Global, Tipo: Seguridad". Hacemos doble clic en el grupo nuevo > pestaña "Miembros" > Agregar > escribimos el user de los usuarios que queramos añadir al grupo (en este caso alopez (Ana Lopez)) y Aceptamos.

![Grupo](HomeLabAD/07-grupo.PNG)


### 4. Carpeta compartida y permisos
Dentro de la máquina servidor, abrimos el explorador de archivos > C:\ > creamos una carpeta (en este caso la llamamos "Datos_Ventas").

**Configurar permisos de recurso compartido y NTFS:**
Clic derecho en la carpeta "Datos_Ventas" > Propiedades > pestaña "Compartir" > Uso compartido avanzado. Marcamos "Compartir esta carpeta". Hacemos clic en "Permisos": seleccionamos "Todos" (en grupos y usuarios), damos "Control total" y "Aceptamos" (las restricciones reales las haremos más tarde con NTFS.). 


Vamos a la pestaña "Seguridad" (en el menú de "Propiedades" de la carpeta) > Opciones avanzadas. Hacemos clic en "Deshabilitar herencia" > "Convertir los permisos heredados en permisos explícitos en este objeto".
Ahora, en esta misma pestaña, eliminamos los grupos "Usuarios" ((del servidor), (para que nadie sin permisos entre a la carpeta).

Hacemos clic en "Agregar" > Seleccionar una entidad de seguridad > escribimos "el nombre del grupo" (GRP_Ventas) > Aceptamos.
Marcamos "Modificar" (esta opción permite permisos de lectura y escritura) y aceptamos todo. 

![Permisos](HomeLabAD/08-carpeta-compartida-permisos.PNG)


### 5. Cliente: red y unión al dominio
Ahora abrimos la máquina cliente.

Vamos a "Conexiones de red" o "Windows + R > ncpa.cpl". Clic derecho al adaptador > propiedades > TCP/IPv4.
Y aplicamos los valores de la "Dirección IP", "Máscara de subred" y "DNS preferido" (el DNS debe apuntar a la IP del controlador de dominio (IP máquina servidor)). Como en la siguiente imagen:

![IP del cliente](HomeLabAD/09-ip-estatica-cliente.PNG)

Ahora abrimos el CMD (en el cliente) y hacemos "ping" a la IP del controlador de dominio (DNS) o al nombre de dominio. 
En este caso: "ping 192.168.10.10" o "ping homelab.local". Como podemos ver en la siguiente imagen:

![Ping](HomeLabAD/10-ping-cliente-servidor.PNG)

Una vez comprobada la conectividad con el dominio, procedemos a la union del cliente al dominio. Para ello, pulsamos "Win + R" > "sysdm.cpl". Vamos a la pestaña "Nombre de equipo" > Cambiar. Seleccionamos "Dominio" > escribimos "el nombre del dominio" (en este caso "homelab.local") > Aceptamos.

Nos pedirá credenciales (Usamos "Administrador" y "la contraseña del servidor"). Seguido, nos aparecera el mensaje "Se unió correctamente al dominio" y reiniciamos el cliente.

![Unión al dominio](HomeLabAD/11-union-dominio.PNG)


### 6. Pruebas de acceso
Una vez reiniciado haremos las comprobaciones con los dos usuarios que hemos creado anteriormente.

**Usuario con permisos:**
Primero iniciamos sesión con el usuario1. Deberemos poner  "Nombre_Usuario@Nombre_Dominio" (en este caso "alopez@homelab.local") o "Nombre_Servidor@Nombre_Usuario" (en este caso "HOMELAB@alopez") y con su contraseña asignada anteriormente.

![Login usuario1](HomeLabAD/12-login-usuario1.PNG)

Una vez dentro, abrimos el explorador de archivos y en la barra de direcciones escribimos "\\Nombre_Equipo_Servidor\Nombre_Carpeta" (\\DC01\Datos_Ventas) o "\\IP_Servidor\Nombre_Carpeta" (en este caso "\\192.168.10.10\Datos_Ventas").

En caso de que este todo bien nos dejara acceder a la carpeta creada. Ahora probamos de crear un archivo de texto (nos debería de dejar porque el usuario se encuentra en el grupo "GRP_Ventas"). Una vez echo, cerramos sesión. 

![Acceso y creación de archivo](HomeLabAD/13-acceso-carpeta-usuario1.PNG)

**Usuario sin permisos:**
Ahora hacemos la comprobación con el usuario2. Para ello, deberemos de realizar el mismo proceso de inició de sesión que con el usuario1, pero con los datos del usuario2.

![Login usuario2](HomeLabAD/14-login-usuario2.PNG)

Una vez dentro del escritorio, abrimos el explorador de archivos y en la barra de direcciones escribimos la misma dirección que en el punto anterior con el usuario1. Si esta todo bien, nos deberá de salir un mensaje que nos verificara que tenemos el acceso a la carpeta denegado (ya que este usuario no se encuentra dentro del grupo "GRP_Ventas"). Como en la siguiente imagen:

![Acceso denegado](HomeLabAD/15-acceso-denegado-usuario2.PNG)



## Problemas encontrados y resolución
### Problema 1. Opción de unión al dominio bloqueada en el cliente Windows 11
- **Síntoma:** Al intentar unir la máquina cliente a "homelab.local" desde "sysdm.cpl", la opción "Dominio" aparecía deshabilitada y solo permitía configurar un "Grupo de trabajo". 
- **Causa raíz:** La instalación base de la ISO se había desplegado con la edición Windows 11 Home, la cual carece de soporte nativo para unirse a dominios de Active Directory.
- **Resolución:** Se realizó una actualización de edición sin reinstalar el sistema operativo ejecutando "slmgr /ipk" desde una consola con privilegios elevados (Administrador) utilizando la clave genérica de instalación de Windows 11 Pro. Tras reiniciar, la opción de dominio quedó habilitada.

### Problema 2. Persistencia de permisos tras revocar acceso a un usuario 
- **Síntoma:** Tras retirar al usuario de prueba (cruiz) del grupo de seguridad "GRP_Ventas" en el servidor, este seguía pudiendo acceder a la carpeta compartida "\\DC01\Datos_Ventas" desde el cliente.
- **Causa raíz:** En Active Directory, la pertenencia a grupos se evalúa mediante un token de seguridad (ticket kerberos) que se genera únicamente al iniciar sesión. Mientras la sesión siga activa, el cliente conserva los permisos anteriores en caché.
- **Resolución:** Se cerró completamente la sesión del usuario en el cliente Windows 11 (sin limitarse a bloquear la pantalla) y se volvió a iniciar sesión para forzar la emisión de un nuevo token kerberos, verificando así que el acceso a la carpeta quedaba correctamente denegado.
