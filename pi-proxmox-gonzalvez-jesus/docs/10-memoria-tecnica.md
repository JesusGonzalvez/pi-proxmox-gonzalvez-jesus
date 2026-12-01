# Memoria tecnica: nodo Proxmox individual

La memoria presenta el resultado tecnico por temas. Debe explicar como esta
construido el laboratorio, por que se tomaron las decisiones y con que pruebas
se demostro su funcionamiento. Usa la bitacora como fuente, pero no copies el
diario completo: resume la configuracion final, los resultados y las
limitaciones que sigan abiertas.

## Resumen

Laboratorio de virtualización con Proxmox VE 9.2 instalado en una máquina virtual de VirtualBox sobre el equipo del instituto, para el Proyecto Intermodular de ASIR. El nodo pve-gonzalvez está instalado y configurado: es accesible desde el anfitrión, tiene una red de laboratorio propia, almacenamientos preparados para discos, ISO y copias, cuentas de administración revisadas y un reparto de recursos con margen.

## Necesidad y objetivos

Necesidad que atiende el laboratorio: disponer de un entorno aislado y controlado donde practicar la administración de un nodo de virtualización sin depender de un equipo físico dedicado ni afectar a la red del instituto.

- Objetivo comprobable 1: el nodo Proxmox es accesible en https://192.168.56.20:8006 desde el anfitrión, con la red del diseño.
- Objetivo comprobable 2: los almacenamientos del nodo están identificados, con su contenido y espacio, y hay un destino de copias activo.
- Objetivo comprobable 3: las cuentas de administración y sus permisos están revisados y el reparto de recursos deja margen para el nodo y el anfitrión.

## Alcance y criterios de aceptacion

Incluye: inventario y viabilidad, diseño de red, instalación de Proxmox en VirtualBox y configuración base del nodo (almacenamiento, red, accesos y recursos). Queda fuera: clúster de varios nodos, alta disponibilidad, Ceph e instalación en un equipo físico dedicado.

| Resultado | Prueba que lo acepta | Estado |
|---|---|---|
| Nodo instalado | Panel accesible desde el anfitrión, hostnamectl, ip -br addr y pveversion coinciden con la instalación | Aceptado |
| Red | ip -br addr e ip route coinciden con 02-diagrama-red.md, apt update termina sin errores | Aceptado |
| Almacenamiento | lsblk, lvs y pvesm status identifican discos y almacenamientos, backups y copias-disco aparecen activos | Aceptado |
| Accesos | pveum user list y pveum acl list revisados, ejercicio de acceso limitado con una consulta permitida y otra denegada | Aceptado |
| Recursos | nproc y free -h confirman la VM de 3 vCPU y 7,8 GiB, con margen para el nodo y el anfitrión | Aceptado |

## Modalidad e inventario

[Inventario](01-inventario-hardware.md)

Se evaluó primero un equipo físico (Pentium G4560, 7,6 GiB de RAM y HDD de 465,8 GiB), apto con condiciones. Finalmente el proyecto se realiza virtualizado: Proxmox en una VM de VirtualBox 7.2.20 con 3 vCPU, 8 GB de RAM y un VDI de 80 GB, sobre un anfitrión Linux del instituto (Intel Core i3-12100, 4 núcleos y 8 hilos, 15 GiB de RAM). Al anfitrión le quedan 7 GiB de RAM y 5 hilos para su propio uso.

Limitación abierta: todo el laboratorio depende de un único disco físico del anfitrión.

## Diseño de red

[Diagrama y direccionamiento](02-diagrama-red.md)

El nodo tiene dos bridges. vmbr0 (nic0, adaptador NAT de VirtualBox, 10.0.2.30/24 con gateway 10.0.2.2) da salida a Internet al nodo. vmbr1 (nic1, adaptador solo-anfitrión, 192.168.56.20/24) es la red de laboratorio y de gestión, desde la que se abre el panel. Se eligió una red solo-anfitrión para que el laboratorio quede aislado de la red del aula.

## Instalacion y configuracion de Proxmox

[Procedimiento](03-instalacion-proxmox.md)

Proxmox VE 9.2 se instaló en el VDI de 80 GB con hostname pve-gonzalvez.lab.local. La virtualización anidada está disponible (existe /dev/kvm). Se usa el repositorio No-Subscription, porque los repositorios enterprise requieren suscripción de pago, Proxmox no lo recomienda para producción, pero es adecuado para un laboratorio.

Almacenamiento. El VDI del sistema usa LVM (grupo pve: pve-root de 29,9 GiB, pve-swap de 7,8 GiB y thin pool pve-data de 29,9 GiB). local (23,6 GiB libres) guarda ISO y plantillas, local-lvm (29,9 GiB) guarda discos de máquinas y contenedores, porque un thin pool no admite archivos como las ISO. Para las copias se prepararon backups (/srv/backups, en pve-root) y, como ampliación, un segundo VDI de 20 GB con el almacenamiento copias-disco (/mnt/pve/copias-disco, 18,5 GiB), que se mantiene montado tras reiniciar. Limitación abierta: los dos VDI están en el mismo disco físico del anfitrión, que tiene 116 GB libres, y un fallo de ese disco afectaría al laboratorio y a sus copias.

Accesos. La cuenta de administración es root@pam, que no es una cuenta limitada. Se comprobó el modelo de permisos con la cuenta alumno-lectura@pve y el rol AulaLectura (solo Sys.Audit) en /nodes/pve-gonzalvez: con el rol pudo consultar el estado del nodo pero no su registro, y al retirar la asignación perdió también el acceso al estado. El firewall de Proxmox queda desactivado, al no ser obligatorio, y el aislamiento se basa en la red solo-anfitrión.

Recursos. Se reservan 2 vCPU, 2 GB de RAM y 10 GB de disco por invitado. El disco se reduce respecto al inventario inicial porque local-lvm solo tiene 29,9 GiB. El nodo usa 1,6 GiB de 7,8 GiB de RAM, y con ese reparto quedan unos 2,2 GiB libres.


## Plantilla Linux y despliegue

[Plantilla](04-plantilla-linux.md) y [VMs/LXC](05-vms-lxc.md)

## Servicio ASO

[Instalacion y pruebas](06-servicio-aso.md)

## Automatizacion con Bash y Ansible

[Automatizacion](07-automatizacion.md)

## Copias y restauracion

[Procedimiento y validacion](08-copias-restauracion.md)

## Rendimiento y seguridad

[Resultados](09-rendimiento-seguridad.md)

## Incidencias y decisiones

[Bitacora](00-bitacora.md)

Decisiones principales: instalar Proxmox virtualizado en VirtualBox en lugar de en un equipo físico; usar ext4/LVM en lugar de ZFS para no gastar RAM; red de laboratorio solo-anfitrión; repositorio No-Subscription; almacenamientos de copias propios (backups y copias-disco); y 10 GB de disco por invitado. El detalle cronológico está en la bitácora.

## Presupuesto y sostenibilidad

## Conclusiones

## Fuentes y anexos

[Evidencias](../evidencias/README.md) y [volver al indice](../README.md)
