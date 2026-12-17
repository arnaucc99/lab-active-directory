# Laboratorio: Active Directory con Windows Server

Laboratorio práctico en el que monto un dominio, creo usuarios y grupos, comparto una carpeta con
permisos y compruebo que el control de acceso funciona.

## Entorno
- VirtualBox con dos máquinas virtuales: Windows Server (evaluación) y Windows 11 (evaluación)
- Dominio: [homelab.local] | Servidor: [nombre] | Cliente: [nombre]

| Equipo | IP | Función |
|---|---|---|
| Servidor | [IP] | Controlador de dominio y DNS |
| Cliente | [IP] | Equipo unido al dominio |

## Pasos
### 1. Configuración de red del servidor
![IP estática del servidor](HomeLabAD/01-ip-estatica-servidor.png)

### 2. Instalación del rol y creación del dominio
![Rol AD DS](HomeLabAD//02-instalacion-rol-adds.png)
![Creación del dominio](capturas/03-creacion-dominio.png)
![Verificación](capturas/04-verificacion-dominio.png)

### 3. Unidad organizativa, usuarios y grupo
![OU](capturas/05-unidad-organizativa.png)
![Usuarios](capturas/06-usuarios.png)
![Grupo](capturas/07-grupo.png)

### 4. Carpeta compartida y permisos
[Explica qué permisos configuraste y por qué]
![Permisos](capturas/08-carpeta-compartida-permisos.png)

### 5. Cliente: red y unión al dominio
![IP del cliente](capturas/09-ip-estatica-cliente.png)
![Ping](capturas/10-ping.png)
![Unión al dominio](capturas/11-union-dominio.png)

### 6. Pruebas de acceso
**Usuario con permisos:**
![Login usuario1](capturas/12-login-usuario1.png)
![Acceso y creación de archivo](capturas/13-acceso-carpeta-usuario1.png)

**Usuario sin permisos:**
![Login usuario2](capturas/14-login-usuario2.png)
![Acceso denegado](capturas/15-acceso-denegado-usuario2.png)

