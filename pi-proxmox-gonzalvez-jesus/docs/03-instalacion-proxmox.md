# 03-instalacion-proxmox

## Objetivo

Instalar Proxmox VE dentro de una máquina virtual de VirtualBox y configurar su red según el diseño de `02-diagrama-red.md`.

## Entorno

| Elemento | Valor |
|---|---|
| Anfitrión | Linux (PC del instituto), Intel Core i3-12100 (4 núcleos, 8 hilos), 15 GiB de RAM |
| Versión de VirtualBox | VirtualBox 7.2.20 |
| Nombre de la VM | pve-gonzalvez |
| Tipo / versión | Linux / Debian |
| CPU / RAM / disco | 3 CPU / 8 GB (8192 MB) / 80 GB VDI |
| ISO | proxmox-ve_9.2-1.iso |

## Procedimiento

### 1. Registrar la versión de VirtualBox

En **Ayuda → Acerca de VirtualBox**

### 2. Crear la VM Linux de 64 bits

**Máquina → Nueva**: nombre pve-gonzalvez, tipo Linux, versión Debian (64-bit), 3 CPU, 8192 MB de RAM y un disco VDI de 80 GB.

### 3. Reservar recursos para el anfitrión

La VM usa 8 GB de RAM y 3 CPU, y deja el resto de recursos para el sistema anfitrión: 7 GiB de los 15 GiB de RAM y 5 de los 8 hilos.

### 4. Adaptadores de red

Red solo-anfitrión (**Archivo → Herramientas → Red → Redes solo-anfitrión**): IPv4 192.168.56.1, máscara 255.255.255.0, con DHCP desactivado.

| Adaptador | Conectado a | Interfaz en Proxmox | Uso |
|---|---|---|---|
| Adaptador 1 | NAT | nic0 | Salida a Internet (vmbr0) |
| Adaptador 2 | Adaptador solo-anfitrión | nic1 | Red de laboratorio y gestión (vmbr1) |

En el Adaptador 2, *Modo promiscuo = Permitir todo*.

### 5. Virtualización anidada

Con la VM apagada se activó la virtualización anidada en la configuración del procesador.

Comprobación dentro del nodo: egrep -c '(vmx|svm)' /proc/cpuinfo devuelve 6 coincidencias y /dev/kvm existe (ver Evidencias → KVM). KVM está disponible: se pueden crear VM KVM y contenedores LXC.

### 6. Instalar Proxmox en el VDI

Se montó la ISO y se arrancó con *Install Proxmox VE (Graphical)*. El disco de destino es el VDI de 80 GB.

| Campo | Valor |
|---|---|
| País / zona horaria | España / Europe/Madrid |
| Interfaz de gestión | nic0 (NAT) |
| Hostname (FQDN) | pve-gonzalvez.lab.local |
| IP / CIDR | 10.0.2.30/24 |
| Gateway | 10.0.2.2 |
| DNS | 8.8.8.8 |

Al terminar se quitó la ISO y se reinició.

### 7. Configurar IP de gestión, hostname y DNS, y abrir el panel

Se editó /etc/network/interfaces para añadir vmbr1 (red de laboratorio y gestión) junto a vmbr0 (NAT):

```
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 10.0.2.30/24
        gateway 10.0.2.2
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0
        
iface nic1 inet manual

auto vmbr1
iface vmbr1 inet static
        address 192.168.56.20/24
        bridge-ports nic1
        bridge-stp off
        bridge-fd 0

source /etc/network/interfaces.d/*
```

Se reinició y se comprobó con ip -br addr, ip route y hostname -i.

El panel se abre desde el navegador del anfitrión en https://192.168.56.20:8006, con usuario root y dominio **Linux PAM standard authentication**.

## Evidencias

Las siguientes capturas corresponden a la primera instalación (portátil con 6 CPU y 10 GB). La VM actual (3 CPU, 8 GB) se muestra en la captura de KVM y en las de la fase 4.

### Panel de Proxmox

![Panel de Proxmox](../evidencias/capturas-o-salidas/s03-panel-proxmox.png)

### Red

![Red del nodo](../evidencias/capturas-o-salidas/s03-red-proxmox.png)

### Almacenamiento

![Almacenamiento](../evidencias/capturas-o-salidas/s03-almacenamiento-proxmox.png)

### Salida de comandos

Salida de hostnamectl, ip -br addr, pveversion y df -h:

![Salida de comandos](../evidencias/capturas-o-salidas/s03-salida-comandos.png)

### KVM

Comprobación de KVM dentro del nodo con egrep -c '(vmx|svm)' /proc/cpuinfo y ls -l /dev/kvm: existe /dev/kvm, así que KVM está disponible.

![KVM](../evidencias/capturas-o-salidas/s03-KVM.png)

## Incidencias

1. Error 401 en el login del panel. Se intentaba entrar con el dominio Proxmox VE authentication server, donde el usuario no existe. El log de pvedaemon mostraba no such user ('root@pve'). Solución: usar el dominio Linux PAM standard authentication.

2. Error 401 en los repositorios enterprise. apt update fallaba en enterprise.proxmox.com (pve y ceph) porque requieren suscripción de pago. Solución: se deshabilitaron y se añadió el repositorio No-Subscription (ver Fase 4, apartado 2).

## Conclusión

Se instaló Proxmox VE en una VM de VirtualBox con 3 CPU, 8 GB de RAM y 80 GB de disco. La red de gestión está en vmbr1 (192.168.56.20/24) y la salida a Internet en vmbr0 (10.0.2.30/24), según el diseño de 02-diagrama-red.md. El panel es accesible desde el navegador del anfitrión en https://192.168.56.20:8006. La virtualización anidada está disponible: existe /dev/kvm.

## Fase 4. Configuración base del nodo

### 1. Revisa dónde se guardará cada cosa

#### Identificación de discos

En Nodo → Discos localizamos el disco donde está instalado Proxmox: es el VDI de 80 GB de VirtualBox. El disco físico que guarda ese VDI pertenece al anfitrión, así que son dos niveles distintos.

![Nodo → Discos](../evidencias/capturas-o-salidas/s04-nodo.png)

```
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
findmnt /
pvesm status
df -h
```

![Consola: discos y almacenamientos](../evidencias/capturas-o-salidas/s04-discos.png)

La instalación usa LVM con un thin pool, así que se consultan también los volúmenes:

```
pvs
vgs
lvs -o lv_name,vg_name,lv_size,segtype,data_percent,metadata_percent
```

![Volúmenes LVM](../evidencias/capturas-o-salidas/s04-discos-lvm.png)

| Dispositivo | Tamaño | Particiones o volúmenes | Uso | VDI |
|---|---|---|---|---|
| /dev/sda (VBOX_HARDDISK) | 80 GiB (85,90 GB en el panel, que usa GB decimales) | sda1 BIOS boot (1007K), sda2 EFI (512M, vfat) y sda3 (79,5 GiB), volumen físico LVM del grupo pve | Arranque y volumen físico | pve-gonzalvez.vdi (disco base) más el disco diferencial de la instantánea activa (Snapshots/{233149dc-...}.vdi) |
| Grupo pve (sobre sda3) | 79,5 GiB, con 9,88 GiB sin asignar | pve-root 29,9 GiB (ext4, montado en /), pve-swap 7,8 GiB y el thin pool pve-data 29,9 GiB (1 GiB de metadatos) | pve-root usa 4,2 GiB (15 %); el pool, 0,00 % de datos y 1,58 % de metadatos | El mismo disco |
| /dev/sdb (VBOX_HARDDISK), añadido en la ampliación | 20 GiB (21,47 GB en el panel) | sdb1 (ext4, montado en /mnt/pve/copias-disco) | Almacenamiento de copias copias-disco | pve-datos.vdi |

El sistema de archivos raíz está en el volumen lógico pve-root (findmnt /), que depende del grupo pve y este de la partición sda3 del VDI. En el thin pool, Data% y Meta% son porcentajes del pool, no el espacio libre dentro de srv-aso. El grupo conserva además 9,88 GiB sin asignar, que no pertenecen a ningún almacenamiento.

La VM tiene una instantánea: el disco base pve-gonzalvez.vdi queda en solo lectura y las escrituras van al disco diferencial de la carpeta Snapshots. Ambos archivos están en la partición del anfitrión que tiene 116 GB libres, y el espacio que ocupan sigue dependiendo de ese disco físico.

#### Relaciona cada almacenamiento con su contenido

En la conexión del nodo entramos en Datacenter > Storage y revisamos el almacenamiento:


| Almacenamiento | Backend | Ruta o pool real | Disco que lo sostiene | Contenido habilitado | Espacio disponible |
|---|---|---|---|---|---|
| local | Directory | /var/lib/vz | Volumen lógico pve-root (ext4), en el VDI | Backup, Import, ISO image y Container template | 23,6 GiB |
| local-lvm | LVM-thin | Thin pool pve-data del grupo pve | Grupo pve (sobre sda3), en el VDI | Disk image y Container | 29,9 GiB |
| backups | Directory | /srv/backups | Volumen lógico pve-root (el mismo que local), en el VDI | Backup | 23,6 GiB |
| copias-disco | Directory | /mnt/pve/copias-disco | /dev/sdb1 (ext4), en pve-datos.vdi | Backup | 18,5 GiB |


![Almacenamiento](../evidencias/capturas-o-salidas/s04-Almacenamiento.png)

Se ha comprobado cada entrada y no se ha dado por supuesta su configuración. Que haya cuatro almacenamientos no significa que haya cuatro discos: local y backups comparten el volumen pve-root, y local-lvm está en el mismo grupo pve, todo en pve-gonzalvez.vdi. Solo copias-disco está en otro disco virtual (pve-datos.vdi), y los dos VDI están en el mismo disco físico del anfitrión.

Probamos la subida de una ISO. local ofrece ISO Images con el botón Upload, y local-lvm no ofrece esa pestaña:

![ISO en local](../evidencias/capturas-o-salidas/s04-iso-local.png)

![local-lvm sin ISO Images](../evidencias/capturas-o-salidas/s04-iso-local-lvm.png)

Un pool LVM-thin guarda volúmenes de bloques para los discos de las máquinas y no tiene sistema de archivos ni carpetas, y una ISO es un archivo que necesita una ruta donde guardarse. Por eso local-lvm solo admite Disk image y Container.

| Contenido | Destino | Motivo |
|---|---|---|
| ISO de instalación | local | Admite ISO y tiene espacio libre |
| Disco de srv-aso y cli-linux | local-lvm | Admite discos de VM y contenedores |
| Copias de seguridad | backups y copias-disco | Contenido de backup habilitado y disponible en pvesm status; copias-disco está fuera del disco del sistema |

#### Prepara el destino de las copias

local ya admite VZDump backup file, pero se crea un almacenamiento propio para las copias de la fase 9. La ruta /srv/backups es nueva y no corresponde a otro recurso del laboratorio:

```
mkdir -p /srv/backups
pvesm add dir backups --path /srv/backups --content backup
pvesm set backups --nodes pve-gonzalvez
findmnt -T /srv/backups
df -h /srv/backups
pvesm status
```

![Creación de backups](../evidencias/capturas-o-salidas/s04-backup.png)

![Comprobación del destino de copias](../evidencias/capturas-o-salidas/s04-destino-copias.png)

Comprobado: backups admite VZDump backup file, está limitado al nodo pve-gonzalvez, no es compartido y aparece activo en pvesm status. findmnt -T indica que /srv/backups está en /dev/mapper/pve-root, el mismo volumen que el sistema y local, con 24 GiB libres.

Espacio libre en el disco del anfitrión: 116 GB. Los VDI son dinámicos: pve-gonzalvez.vdi (con su disco diferencial) puede crecer hasta unos 80 GB y pve-datos.vdi hasta 20 GB. Los 100 GB máximos caben en los 116 GB libres, aunque Proxmox vea ese espacio como suyo.

Riesgo: el laboratorio y las copias están en el mismo disco físico. Si ese disco falla, se pierden a la vez los VDI, los discos de las máquinas y las copias.

Pendiente: la copia real, que se hará en la fase 9.

#### Ampliación: segundo disco virtual

Se añade un segundo disco virtual al nodo para practicar la incorporación de un disco. Antes de tocar nada:

```
lsblk
```

![lsblk antes](../evidencias/capturas-o-salidas/s04-lsblk-antes.png)

Solo aparece sda. Con Proxmox apagado de forma ordenada, en Configuración → Almacenamiento de la VM se conservó pve-gonzalvez.vdi y se añadió al controlador SATA un VDI nuevo, pve-datos.vdi, de 20 GB:

![Configuración de VirtualBox](../evidencias/capturas-o-salidas/s04-vbox-disco2.png)

Tras arrancar, lsblk muestra el disco nuevo sdb (20G, sin particiones), distinto del disco del sistema, y Nodo → Discos lo muestra sin usar (21,47 GB, serie VBe6abb53f-0f89a254):

![lsblk después](../evidencias/capturas-o-salidas/s04-lsblk-despues.png)

![Nodo → Discos con el disco nuevo](../evidencias/capturas-o-salidas/s04-disco-proxmox.png)

En Discos → Directory → Create: Directory se seleccionó solo /dev/sdb, con ext4, nombre copias-disco y Add Storage activado. Este paso crea un sistema de archivos y borra el contenido del disco elegido, por eso se contrastó antes con las dos salidas de lsblk:

![Create: Directory](../evidencias/capturas-o-salidas/s04-disco-directorio.png)

En Datacenter → Storage se editó copias-disco para dejar solo el contenido Backup (VZDump backup file), limitado al nodo pve-gonzalvez y sin Shared:

![Edición de copias-disco](../evidencias/capturas-o-salidas/s04-storage-copias-disco.png)

```
lsblk -f
findmnt --mountpoint /mnt/pve/copias-disco
df -h /mnt/pve/copias-disco
pvesm status
```

![Montaje de copias-disco](../evidencias/capturas-o-salidas/s04-disco2-montaje.png)

/dev/sdb1 es ext4 y está montado en /mnt/pve/copias-disco, con 20G de tamaño y 19G libres, y copias-disco aparece activo en pvesm status (18,5 GiB disponibles). Tras reiniciar el nodo se repitieron las comprobaciones: el destino sigue montado en el disco nuevo y activo:

![Comprobación tras reiniciar](../evidencias/capturas-o-salidas/s04-disco2-reinicio.png)

Dos VDI guardados en el mismo disco físico siguen dependiendo de ese disco: esta ampliación separa las copias del disco del sistema dentro del nodo, pero no protege frente a la pérdida del ordenador anfitrión. El disco nuevo se añadió después de la instantánea "proxmox y red", así que pertenece al estado actual y se desconectaría si se restaurase esa instantánea.


### 2. Relaciona las interfaces con tu diseño

En Nodo → System → Network identificamos las interfaces, los bridges y la dirección de gestión:

![Red](../evidencias/capturas-o-salidas/s04-red.png)

```
ip -br addr
ip route
apt update
```

![Comandos de red](../evidencias/capturas-o-salidas/s04-comandos.png)

| Bridge | Interfaz | Adaptador de VirtualBox | IP | Gateway |
|---|---|---|---|---|
| vmbr0 | nic0 | Adaptador 1 (NAT) | 10.0.2.30/24 | 10.0.2.2 |
| vmbr1 | nic1 | Adaptador 2 (solo-anfitrión) | 192.168.56.20/24 | |

Comprobamos que la IP, la máscara y el gateway coinciden con 02-diagrama-red.md, y relacionamos cada interfaz con su adaptador de VirtualBox. La dirección de gestión es 192.168.56.20 (vmbr1), y desde el anfitrión se abre el panel en https://192.168.56.20:8006.

Los valores de referencia de la guía del curso (vmbr0 10.0.2.15/24 con gateway 10.0.2.1, vmbr1 192.168.56.10/24 y DNS 10.0.2.3) corresponden a un adaptador Red NAT. Aquí el adaptador 1 es NAT sin red propia, y se compara con el diagrama propio: vmbr0 10.0.2.30/24 con gateway 10.0.2.2, vmbr1 192.168.56.20/24 y DNS 8.8.8.8.

La captura anterior muestra que el nodo resuelve nombres y accede a los repositorios de Debian, pero los repositorios enterprise de Proxmox (pve y ceph) devolvían error 401 porque requieren suscripción de pago. En Nodo → Updates → Repositories se deshabilitaron y se añadió el repositorio No-Subscription. El panel avisa de que no se recomienda para producción, pero es el repositorio de Proxmox para uso sin suscripción y este nodo es un laboratorio:

![Repositorios](../evidencias/capturas-o-salidas/s04-repositorios.png)

Después, apt update descarga de download.proxmox.com (pve-no-subscription) y de Debian, y termina sin errores:

![apt update sin errores](../evidencias/capturas-o-salidas/s04-apt-update.png)

En la fase 5 el DNS del nodo pasó de 8.8.8.8 a 10.0.2.3 porque la red del instituto no deja usar DNS externos, y se activó el NAT para dar salida a los invitados (ver 04-plantilla-linux.md).


### 3. Revisa quién puede administrar el nodo

```
pveum user list
pveum acl list
pve-firewall status
```

![comandos](../evidencias/capturas-o-salidas/s04-pveum.png)

![Usuarios](../evidencias/capturas-o-salidas/s04-usuarios.png)

| Cuenta | Dónde se utiliza | Rol o permisos | Ámbito | Para qué la necesitas |
|---|---|---|---|---|
| root@pam | Panel de Proxmox (https://192.168.56.20:8006) y consola del nodo | Administración completa | Todo el nodo (ruta /) | Preparación, administración y recuperación del nodo |
| alumno-lectura@pve | Panel de Proxmox (ventana privada) | AulaLectura (Sys.Audit), retirado al final del ejercicio | /nodes/pve-gonzalvez, sin propagar | Prueba de acceso limitado |

Para administrar el nodo solo se usa root@pam. No es una cuenta limitada: puede modificar o borrar cualquier recurso del nodo, y pveum acl list no muestra reglas adicionales. Para el ejercicio guiado se crearon la cuenta alumno-lectura@pve y el rol AulaLectura (ver abajo); no se usan para administrar el nodo y no tienen ninguna asignación activa.

El firewall de Proxmox no es obligatorio en esta práctica y se deja desactivado, según pve-firewall status. Aislamiento del laboratorio: la red 192.168.56.0/24 es solo-anfitrión y el panel solo se abre desde el anfitrión. Desde la fase 5, el nodo reenvía el tráfico de vmbr1 hacia Internet (NAT) para que los invitados puedan instalar paquetes.

Pendiente: si se acuerda activar el firewall, preparar antes las reglas y el acceso por la consola de VirtualBox.

#### Ejercicio guiado: acceso limitado

Se crea una cuenta de prueba con un rol de solo lectura sobre el nodo, para comprobar una operación permitida y otra denegada. Todo se hace desde el panel: la sesión de root@pam se mantiene abierta y la cuenta limitada se usa en una ventana privada.

1. Crear la cuenta. En Datacenter → Permissions → Users → Add se creó alumno-lectura en el dominio Proxmox VE authentication server (alumno-lectura@pve), habilitada y sin grupos:

![Crear la cuenta](../evidencias/capturas-o-salidas/s04-crear-usuario.png)

2. Entrar sin rol. En la ventana privada se inició sesión como alumno-lectura@pve. La cuenta se identifica (aparece en la esquina del panel y solo ve su propia cuenta), pero en el nodo solo ofrece Search, Task History y Subscription, sin acceso al estado:

![Sesión de alumno-lectura](../evidencias/capturas-o-salidas/s04-datacenter-usuario-alumno.png)

![Nodo sin rol](../evidencias/capturas-o-salidas/s04-nodo-usuario-alumno.png)

3. Crear el rol. En Datacenter → Permissions → Roles → Create se creó AulaLectura con el privilegio Sys.Audit, sin privilegios de modificación, consola ni apagado:

![Crear el rol](../evidencias/capturas-o-salidas/s04-crear-rol.png)

**4. Asignarlo al nodo.** En Datacenter → Permissions → Add → User Permission:

| Campo | Valor |
|---|---|
| Ruta | /nodes/pve-gonzalvez |
| Usuario | alumno-lectura@pve |
| Rol | AulaLectura |
| Propagar | Desmarcado |

![Asignar el rol](../evidencias/capturas-o-salidas/s04-asignar-rol.png)

Tras volver a iniciar sesión en la ventana privada, el Summary del nodo ya carga:

![Summary con el rol](../evidencias/capturas-o-salidas/s04-usuario-resumen.png)

5. Probar una consulta permitida y otra denegada. En dos pestañas de la misma ventana privada:

```
https://192.168.56.20:8006/api2/json/nodes/pve-gonzalvez/status
https://192.168.56.20:8006/api2/json/nodes/pve-gonzalvez/syslog?limit=1
```

![status permitido](../evidencias/capturas-o-salidas/s04-status.png)

![syslog denegado](../evidencias/capturas-o-salidas/s04-syslog.png)

6. Retirar el permiso y repetir. En Datacenter → Permissions se eliminó solo la asignación de AulaLectura en /nodes/pve-gonzalvez, manteniendo la cuenta, y se recargó status en la ventana privada:

![Retirar el permiso](../evidencias/capturas-o-salidas/s04-retirar-permisos.png)

![status tras retirar el permiso](../evidencias/capturas-o-salidas/s04-status-despues.png)

7. Resultados.

| Cuenta y situación | Prueba | Resultado previsto | Resultado obtenido y explicación |
|---|---|---|---|
| alumno-lectura@pve, sin ACL | Iniciar sesión | Permitido, sin acceso al estado del nodo | Permitido. La sesión se inicia, pero el nodo solo ofrece Search, Task History y Subscription, sin Summary |
| Con AulaLectura en el nodo | Consultar status | Permitido | Permitido. Devuelve JSON con uptime, cpu, memory y el modelo de CPU (i3-12100), y el Summary del nodo carga |
| Con AulaLectura en el nodo | Consultar syslog | Denegado, HTTP 403 | Denegado. Responde "Permission check failed (/nodes/pve-gonzalvez, Sys.Syslog)": el rol no incluye Sys.Syslog |
| Tras retirar la asignación | Consultar status | Denegado, HTTP 403 | Denegado. Responde "Permission check failed (/nodes/pve-gonzalvez, Sys.Audit)": la cuenta ya no tiene ese privilegio en el nodo |

El rol AulaLectura solo tiene Sys.Audit, que permite consultar el estado del nodo pero no leer su registro (Sys.Syslog) ni modificar nada. Al retirar la asignación, la cuenta sigue existiendo y puede iniciar sesión, pero pierde la autorización para consultar el nodo.

Estado final: la cuenta alumno-lectura@pve y el rol AulaLectura se mantienen, sin ninguna asignación.

### 4. Reparto de recursos

Presupuesto de la sesión 01 (equipo físico): 2 GB y 2 vCPU para srv-aso y para cli-linux, con 1,6 GB de RAM de margen. Se actualiza con lo observado tras instalar Proxmox en una VM de 3 vCPU, 8 GB de RAM y VDI de 80 GB, sobre un anfitrión con 8 hilos y 15 GiB de RAM.

```
nproc
free -h
```

![nproc y free -h](../evidencias/capturas-o-salidas/s04-nproc.png)


| Elemento | CPU/vCPU | RAM | Disco o almacenamiento | Motivo del reparto |
|---|---|---|---|---|
| Nodo Proxmox | 3 vCPU (VM) | 8 GB en total (7,8 GiB visibles); el nodo usa 1,6 GiB y se reservan 2 GB | VDI de 80 GB | Poder administrar el nodo con las máquinas en marcha |
| srv-aso | 2 | 2 GB | 10 GB | Servicio principal con carga ligera |
| cli-linux | 2 | 2 GB | 10 GB | Cliente de pruebas, mismo tamaño para clonar de una plantilla |
| Plantillas, ISO, copias y margen |  | 2,2 GiB libres (7,8 − 1,6 − 4) | 9,9 GiB libres en local-lvm (29,9 − 20), 23,6 GiB en local y 18,5 GiB en copias-disco | La plantilla va en local-lvm, las ISO en local y las copias en backups o copias-disco |

Medido con free -h: el nodo usa 1,6 GiB de 7,8 GiB con las máquinas apagadas. Al encender srv-aso y cli-linux (2 GB cada uno), el uso previsto es de unos 5,6 GiB, que deja 2,2 GiB libres.

El disco por máquina baja de los 80 y 50 GiB previstos en el equipo físico a 10 GB cada una, porque local-lvm solo tiene 29,9 GiB y el aprovisionamiento ligero no debe llenarse.

Reserva para el anfitrión: 15 − 8 = 7 GiB de RAM y 5 de los 8 hilos. Los dos invitados suman 4 vCPU sobre las 3 de la VM, aceptable porque no estarán al máximo a la vez.

Comprobado: el reparto permite administrar el nodo con servidor y cliente encendidos.

Pendiente: ajustar el reparto si el rendimiento no es suficiente (fase 10).


[Volver al índice](../README.md)
