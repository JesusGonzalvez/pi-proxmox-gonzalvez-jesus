# 04-plantilla-linux

## 1. Origen y recursos

Se preparan las dos bases que admite la fase: una VM Linux mínima sin cloud-init (900) y un contenedor LXC no privilegiado (901). KVM está disponible en el nodo, así que las dos rutas son posibles. Las dos usan Debian 13 el usuario administrativo jesus y la red de laboratorio vmbr1.

| Dato | VM base | CT base |
|---|---|---|
| ID y nombre | 900, linux-base-v1 | 901, ct-base-v1 |
| Origen | ISO debian-13.8.0-amd64-netinst.iso, de cdimage.debian.org, en local → Imágenes ISO | Plantilla CT debian-13-standard_13.6-1_amd64, en local → Plantillas de CT |
| Tipo | VM (KVM), Linux 7.x - 2.6 Kernel | Contenedor LXC sin privilegios |
| CPU / RAM | 1 vCPU (1 socket, 1 core, x86-64-v2-AES) / 1 GiB | 1 núcleo / 512 MiB + 512 MiB de swap |
| Disco | scsi0 de 8 GiB en local-lvm, VirtIO SCSI single, con Discard e IO thread | rootfs de 4 GiB en local-lvm |
| Sistema | Máquina i440fx, BIOS SeaBIOS, Qemu Agent activado | Usa el kernel del nodo |
| Red | net0 VirtIO en vmbr1, sin cortafuegos, 192.168.56.80/24 | eth0 en vmbr1, sin cortafuegos, 192.168.56.85/24 |
| Puerta de enlace / DNS | 192.168.56.20 / 10.0.2.3 | 192.168.56.20 / 10.0.2.3, dominio lab |
| Fecha de la versión | 15/12/2026 | 15/12/2026 |
| Nodo | pve-gonzalvez, Proxmox VE 9.3.1 | pve-gonzalvez, Proxmox VE 9.3.1 |

Las IP de las bases (.80 y .85) se eligen fuera de las reservadas a srv-aso (.30) y cli-linux (.40). Los recursos son los orientativos del taller para una base mínima y se ampliarán en la fase 6. Las tarjetas de red se crean sin la opción de cortafuegos de Proxmox, porque el cortafuegos está desactivado en el nodo (fase 4). El sufijo v1 identifica la versión de cada base; si se corrige, se creará una v2.

En el CT, la opción Anidando (nesting) venía marcada por defecto en el asistente para contenedores sin privilegios y se ha mantenido. El contenedor sigue siendo no privilegiado.

### Requisito previo: salida a Internet de los invitados

El instalador netinst y apt necesitan Internet y el nodo no reenviaba el tráfico de vmbr1 (ip_forward valía 0 y no había reglas NAT). Se añadieron al bloque vmbr1 de /etc/network/interfaces:

```
post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
post-up   iptables -t nat -A POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE
post-down iptables -t nat -D POSTROUTING -s 192.168.56.0/24 -o vmbr0 -j MASQUERADE
```

![Configuración del NAT](../evidencias/capturas-o-salidas/s05-nat.png)

Tras `ifreload -a`, ip_forward vale 1 y la regla MASQUERADE de 192.168.56.0/24 sale por vmbr0. Así se cumple el diseño de 02-diagrama-red.md donde los invitados usan el nodo (192.168.56.20) como puerta de enlace.

![Comprobación del NAT](../evidencias/capturas-o-salidas/s05-comprobacion-nat.png)

## 2. Preparación

### VM base (900)

ISO descargada en local:

![ISO de Debian](../evidencias/capturas-o-salidas/s05-iso.png)

Opciones del asistente Crear VM que se cambiaron respecto a los valores por defecto:

![Sistema: Qemu Agent](../evidencias/capturas-o-salidas/s05-vm-sistema.png)

![Disco](../evidencias/capturas-o-salidas/s05-vm-discos.png)

![Red](../evidencias/capturas-o-salidas/s05-vm-red.png)

Instalación mínima de Debian con el instalador en modo texto (Install):

![Instalador](../evidencias/capturas-o-salidas/s05-instalador.png)

**Red.** No hay DHCP en vmbr1, así que se configuró a mano. El instalador proponía como pasarela 192.168.56.1 (el anfitrión) y como DNS 192.168.56.20 (el nodo). Se cambiaron porque el anfitrión no reenvía el tráfico y el nodo no es servidor DNS.

| Campo | Valor |
|---|---|
| IP | 192.168.56.80/24 |
| Pasarela | 192.168.56.20 (el nodo, que hace NAT) |
| DNS | 10.0.2.3 (DNS del NAT de VirtualBox) |
| Hostname / dominio | linux-base-v1 / lab |

![IP](../evidencias/capturas-o-salidas/s05-instalacion-red.png)

![Pasarela](../evidencias/capturas-o-salidas/s05-instalacion-pasarela.png)

![DNS](../evidencias/capturas-o-salidas/s05-instalacion-dns.png)

![Hostname](../evidencias/capturas-o-salidas/s05-hostname.png)

**Cuentas.** La contraseña de root se dejó vacía: el acceso directo de root queda desactivado, se instala sudo y el usuario jesus administra con sudo. Las contraseñas no aparecen en capturas ni en el repositorio.

**Particionado.** Guiado, todo el disco y todos los ficheros en una partición, sin LVM ni cifrado, porque es un disco pequeño de una plantilla mínima:

| Partición | Tamaño | Uso |
|---|---|---|
| sda1 (primaria) | 7,5 GiB | ext4, montada en / |
| sda2 | 1 K | Partición extendida que contiene la swap |
| sda5 (lógica) | 480 MiB | Swap |

![Particionado](../evidencias/capturas-o-salidas/s05-particionado.png)

**Programas.** Sin entorno de escritorio; solo servidor SSH y utilidades estándar del sistema. GRUB se instaló en /dev/sda y la ISO se retiró de la unidad de CD/DVD antes de reiniciar.

![Selección de programas](../evidencias/capturas-o-salidas/s05-software.png)

![Hardware de la VM](../evidencias/capturas-o-salidas/s05-vm-hardware.png)

**Primer arranque.** `sudo apt update` consulta los repositorios de Debian (trixie, trixie-updates y trixie-security) y no hay paquetes pendientes. `timedatectl` muestra Europe/Madrid con el reloj sincronizado por NTP, y `lsblk` confirma las particiones.

![Preparación](../evidencias/capturas-o-salidas/s05-preparacion.png)

```
sudo apt install -y qemu-guest-agent curl nano vim rsync acl python3
sudo systemctl start qemu-guest-agent
systemctl is-active qemu-guest-agent ssh
```

QEMU Guest Agent y SSH quedan activos dentro de la VM:

![Paquetes](../evidencias/capturas-o-salidas/s05-paquetes.png)

Tras apagar y arrancar la VM, en el nodo `qm agent 900 ping` responde sin error y `qm config 900` muestra `agent: 1`. El agente funciona en los dos lados.

![Guest Agent](../evidencias/capturas-o-salidas/s05-guest-agent.png)

**Identidad de la VM antes de limpiar.** Hostname linux-base-v1.lab, ens18 con 192.168.56.80/24, ruta por defecto por 192.168.56.20, machine-id que empieza por 8287c669 y huella SSH ED25519 SHA256:YNqyRKXrrK68rRBfkjMsxRcwxeFNNQ9y3KIVtw5omP0.

![Identidad de la VM](../evidencias/capturas-o-salidas/s05-identidad-base.png)

Desde el anfitrión, la huella que ofrece ssh la primera vez coincide con la de la consola. Se accede con jesus y `sudo -v` funciona:

![Huella SSH de la VM](../evidencias/capturas-o-salidas/s05-ssh-huella.png)

![SSH a la VM](../evidencias/capturas-o-salidas/s05-ssh-base.png)

### CT base (901)

Asistente Crear CT: sin privilegios, plantilla de Debian 13, rootfs en local-lvm, 1 núcleo y 512 MiB, red estática y DNS 10.0.2.3 con dominio lab. La contraseña de root se introdujo en el asistente y no se documenta.

![General](../evidencias/capturas-o-salidas/s05-ct-general.png)

![Plantilla](../evidencias/capturas-o-salidas/s05-ct-plantilla.png)

![Disco](../evidencias/capturas-o-salidas/s05-ct-disco.png)

![CPU](../evidencias/capturas-o-salidas/s05-ct-cpu.png)

![Memoria](../evidencias/capturas-o-salidas/s05-ct-memoria.png)

![Red](../evidencias/capturas-o-salidas/s05-ct-red.png)

![DNS](../evidencias/capturas-o-salidas/s05-ct-dns.png)

Preparación desde la consola del CT, como root:

```
apt update && apt full-upgrade -y
apt install -y openssh-server sudo curl nano vim rsync acl python3
adduser jesus
usermod -aG sudo jesus
timedatectl set-timezone Europe/Madrid
systemctl enable --now ssh
```

`id jesus` muestra el grupo sudo, la zona horaria es Europe/Madrid, SSH está activo y los ocho paquetes aparecen instalados. NTP sale inactivo porque el contenedor usa el reloj del kernel del nodo, y aun así el reloj figura sincronizado. No se instala qemu-guest-agent porque no es una VM.

![Preparación del CT](../evidencias/capturas-o-salidas/s05-ct-preparacion.png)

**Identidad del CT antes de limpiar.** Hostname ct-base-v1.lab, eth0 con 192.168.56.85/24, ruta por defecto por 192.168.56.20, machine-id que empieza por e9232189 y huella SSH ED25519 SHA256:zf7nKAmQXnXyPkY1HEf/mnEORboghhfhkPwv3VONdUU.

![Identidad del CT](../evidencias/capturas-o-salidas/s05-ct-identidad.png)

Desde el anfitrión, la huella que ofrece ssh la primera vez coincide con la de la consola. Se accede con jesus y `sudo -v` funciona:

![Huella SSH del CT](../evidencias/capturas-o-salidas/s05-ct-ssh-huella.png)

![SSH al CT](../evidencias/capturas-o-salidas/s05-ct-ssh.png)

### Comparación de las dos bases

| Aspecto | VM 900 | CT 901 |
|---|---|---|
| Kernel | Propio: 6.12.121+deb13-amd64 | El del nodo: 7.0.14-34-pve |
| Origen | Instalación completa desde ISO | Plantilla CT ya preparada, sin instalador |
| Recursos | 1 GiB de RAM y 8 GiB de disco | 512 MiB de RAM y 4 GiB de disco |
| Agente | qemu-guest-agent, comprobado con qm agent | No lo necesita |
| Reloj | NTP propio activo | Usa el del nodo (NTP inactivo) |
| Aislamiento | Más fuerte: hardware virtual propio | Menor: comparte el kernel del nodo |

### Lo que hereda el clon y lo que se personaliza

| Elemento de la base | En el clon | Por qué |
|---|---|---|
| Debian 13, zona horaria y paquetes comunes | Se conservan | Evitan repetir la preparación |
| Usuario jesus con sudo | Se conserva | Permite administrar con una cuenta no root |
| Claves privadas de host SSH | Propias de cada clon: se borrarán en la base y se regenerarán | Identifican a cada servidor SSH |
| machine-id | Propio de cada clon: se vaciará en la base y se generará en el primer arranque | Identifica la instalación; no cambia al renombrar |
| Hostname e IP | Se asignan a cada clon y se comprueban dentro | Proxmox cambia el nombre del objeto, no siempre el sistema interior |
| MAC | Nueva, la genera Proxmox al clonar | Una MAC nueva no cambia por sí sola la IP ni el nombre |
| Historiales y datos de prueba | No se heredan: se borrarán antes de convertir | No deben distribuirse |
| Datos del servicio Samba | No están en la base | Se configurarán solo en srv-aso (fase 7) |

## 3. Conversión y clon de ensayo

Pendiente: limpieza acordada con el profesor, conversión en plantilla y clon de ensayo (siguiente sesión).

## 4. Pruebas y correcciones

Pendiente: pruebas de aceptación del clon de ensayo.

## Incidencias

**1. El nodo no resolvía nombres.** Descargar desde URL devolvía "500 Can't connect to cdimage.debian.org:443 (Temporary failure in name resolution)". La red del nodo era correcta (vmbr0 10.0.2.30/24, ruta por 10.0.2.2) pero el DNS 8.8.8.8 no respondía desde la red del instituto. *Solución:* se cambió el DNS del nodo (Sistema → DNS) a 10.0.2.3, el DNS del NAT de VirtualBox, que reenvía al DNS del anfitrión. Tras el cambio, `getent hosts deb.debian.org` resuelve y la ISO se descargó correctamente. Las bases usan también 10.0.2.3.

![DNS del nodo](../evidencias/capturas-o-salidas/s05-dns-nodo.png)

**2. Avisos de idioma en el CT.** Al conectar por SSH al CT 901 aparecía "setlocale: LC_CTYPE: cannot change locale (es_ES.UTF-8)": el anfitrión envía su idioma y la plantilla de Debian para contenedores solo trae el inglés. *Solución:* se instaló el paquete locales y se generó es_ES.UTF-8 en la base, para que lo hereden los clones. Tras el cambio, la conexión SSH ya no muestra avisos (ver s05-ct-ssh).

[Volver al índice](../README.md)
