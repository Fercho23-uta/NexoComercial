# Manual de operación y recuperación
## Proyecto NexoComercial

### 1. Introducción
Este manual explica los procedimientos básicos para administrar el servidor NexoComercial, revisar sus servicios y recuperar información cuando sea necesario.

### 2. Servicios principales
El servidor cuenta con los siguientes servicios:

- Apache: administra el sitio web.
- MariaDB: administra la base de datos.
- Samba: permite compartir archivos.
- CUPS: administra los servicios de impresión.
- Docker: ejecuta el contenedor web Nginx.
- UFW: controla las conexiones de red.

### 3. Consulta de servicios
Para revisar el estado de los servicios se utiliza:

```bash
sudo systemctl status apache2 mariadb smbd cups docker

### 4. Reinicio de servidores
sudo systemctl restart apache2
sudo systemctl restart mariadb
sudo systemctl restart smbd
sudo systemctl restart cups
sudo systemctl restart docker

### 5. Administración de Docker
sudo docker ps -a

### 6.Para iniciar contenedor web
sudo docker start nexo-web

### 7. Para detener contenedor Web
sudo docker stop nexo-web

### 8. Recuperación de respaldos
Los respaldos se almacenan en:

/backup/nexocomercial/

Se realizan respaldos de la base de datos y de los archivos importantes. Antes de recuperar información se debe identificar el respaldo correcto y verificar su contenido.

La restauración de la base de datos debe realizarse con autorización y después de comprobar que el archivo de respaldo sea válido.

### 9. Mantenimiento preventivo
- Revisar periódicamente el estado de los servicios.
- Comprobar que los respaldos se generen correctamente.
- Revisar el espacio disponible en disco.
- Consultar los registros del sistema.
- Mantener actualizado el servidor.

### 10. Consideraciones de seguridad
No se deben compartir contraseñas, llaves privadas ni archivos sensibles. Los cambios en la configuración deben realizarse únicamente por personal autorizado.

### 11.Conclusión
Este manual reúne los procedimientos básicos para mantener y administrar la infraestructura de NexoComercial, facilitando la supervisión de los servicios y la recuperación de información.
