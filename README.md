# Comandos Debian
 
Guía de referencia con 680 comandos para administrar servidores Debian 12 y 13. Es una sola página HTML, en español, con glosario lateral, buscador y botón para copiar cada comando.
 
![Página Comandos Debian en tema oscuro, con el glosario a la izquierda, el buscador y el gráfico de qué está llenando /var](captura.png)
 
## Características
 
- **Glosario lateral** por temas o de la A a la Z.
- **Buscador** que filtra mientras escribís, resalta coincidencias y sugiere el comando correcto si hay un error de tipeo.
- **Nivel de impacto** en cada comando, para saber qué hace antes de ejecutarlo.
- **Calculadora de `chmod`** con permisos en octal y simbólico.
- **Guías paso a paso** para detectar qué llena una partición, qué satura el servidor o cómo reemplazar un disco en RAID.
- **Tema claro y oscuro** según el sistema, y diseño adaptado a celulares.
- **Sin instalación** ni dependencias de JavaScript.
 
## Uso
 
Descargá `index.html` y abrilo en el navegador, o cloná el repositorio:
 
```bash
git clone https://github.com/USUARIO/REPOSITORIO.git
cd REPOSITORIO
xdg-open index.html
```
 
Funciona sin conexión. Solo la tipografía se descarga de Google Fonts; sin internet usa la del sistema.
 
| Atajo | Acción |
|---|---|
| `/` | Ir al buscador |
| `Esc` | Limpiar la búsqueda |
 
### Publicar con GitHub Pages
 
1. En el repositorio, entrá a **Settings > Pages**.
2. En **Source**, elegí **Deploy from a branch**.
3. Seleccioná la rama `main` y la carpeta `/ (root)`, y guardá.
 
La página queda en `https://USUARIO.github.io/REPOSITORIO/`.
 
## Contenido
 
| Área | Temas |
|---|---|
| Diagnóstico | Qué llena una partición, qué satura el servidor, logs |
| Archivos | Carpetas y archivos, copiar y transferir (`cp`, `scp`, `rsync`), comparar (`diff`), buscar y procesar texto |
| Accesos | Permisos y ACL, usuarios, grupos, sudo |
| Almacenamiento | Discos, montaje y LVM, RAID con `mdadm`, compresión y backup |
| Sistema | Procesos, servicios systemd, paquetes APT, tareas programadas, información del sistema, hora y NTP con chrony |
| Servicios | Docker y Compose, MariaDB, PostgreSQL |
| Red y seguridad | Red, nftables, ufw, Fail2ban, SSH, auditoría de seguridad |
 
## Niveles de impacto
 
| Etiqueta | Significado |
|---|---|
| **Consulta** | No cambia la configuración del sistema |
| **Modifica** | Cambia archivos, servicios o configuración |
| **Riesgo** | Puede borrar datos, cortar un servicio o dejarte sin acceso |
 
## Antes de ejecutar
 
- Reemplazá los valores de ejemplo: `juan`, `soporte`, `/srv/datos`, `vg0`, `eth0`, `/dev/sdb`, `192.168.1.0/24`.
- Probá primero en un laboratorio los comandos marcados como **Riesgo**.
- En producción, verificá que tengas un backup restaurable y una forma de volver atrás.
- Algunos comandos requieren paquetes adicionales; la descripción lo indica.
 
Los comandos se ofrecen como referencia, sin garantía. No todos fueron probados en todas las versiones de Debian.
 
## Agregar o corregir comandos
 
Los comandos están en `index.html`, dentro del bloque `<script type="text/plain" id="data">`, con una línea por comando:
 
```text
# id | Título de la sección | Descripción
~ Subtítulo
? comando :: Descripción de un comando de consulta
+ comando :: Descripción de un comando que modifica
! comando :: Descripción de un comando de riesgo
> Nota o advertencia
```
 
El glosario, el índice A–Z y el buscador se actualizan solos.
 
Para colaborar, abrí un *issue* o un *pull request* e indicá en qué versión de Debian probaste el comando.
 
## Autor
 
**Jose M. Salazar G.**
Sysadmin-Tec. Sup. Ciberseguridad-Soporte IT
