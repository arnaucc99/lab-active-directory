# Laboratorio: Active Directory con Windows Server

Laboratorio práctico en el que monto un dominio, creo usuarios y grupos, comparto una carpeta con permisos y compruebo que el control de acceso funciona. Todos los nombres son ficticios.

## Entorno
- VirtualBox con dos máquinas virtuales: Windows Server (evaluación) y Windows 11 (evaluación)
- Dominio: [homelab.local] | Servidor: [nombre] | Cliente: [nombre]
- Usuarios: Usuario1 [Ana Lopez, alopez] | Usuario2 [Carlos Ruiz, cruiz]

| Equipo | IP | Función |
|---|---|---|
| Servidor | [192.168.10.10] | Controlador de dominio y DNS |
| Cliente | [192.168.10.20] | Equipo unido al dominio |

## Pasos
### 1. Configuración de red del servidor
