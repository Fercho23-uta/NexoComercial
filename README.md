# Proyecto NexoComercial

## Descripción
NexoComercial es un proyecto de infraestructura y administración de servidores desarrollado en Ubuntu Server. Su objetivo es implementar y administrar servicios que permitan compartir recursos, gestionar información y ofrecer servicios web dentro de una organización.

## Tecnologías utilizadas
- Ubuntu Server 26.04.1 LTS
- VirtualBox
- Apache
- MariaDB
- Samba
- CUPS
- Docker y Nginx
- UFW
- WireGuard (configuración en proceso de validación)
- Git

## Servicios implementados
- Servidor web mediante Apache.
- Base de datos mediante MariaDB.
- Compartición de archivos mediante Samba.
- Administración de impresión mediante CUPS.
- Contenedor web mediante Docker y Nginx.
- Firewall para controlar el acceso a los servicios.
- Respaldos automatizados mediante Cron.

## Estructura del proyecto
- documentacion/: reportes y manuales.
- configuracion/: archivos y ejemplos de configuración.
- respaldos/: información sobre los procedimientos de respaldo.

## Administración
Los servicios se administran mediante systemctl y Docker. Los respaldos se almacenan en /backup/nexocomercial/.

## Pruebas
Se realizaron pruebas de conectividad, permisos, acceso a servicios, funcionamiento de la base de datos, respaldos y ejecución de contenedores.

## Nota
La conexión VPN mediante WireGuard quedó pendiente de validación.
