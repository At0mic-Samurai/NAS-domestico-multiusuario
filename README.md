# NAS-domestico-multiusuario
Guía replicable para convertir un HDD sin usar en un NAS multiusuario: carpetas personales privadas, una carpeta compartida de grupo, firewall restrictivo por origen y administración por SSH con llave.

*Pensada para hardware modesto (8 GB de RAM, sin GPU).*

![Ubuntu Server](https://img.shields.io/badge/Ubuntu%20Server-26.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Samba](https://img.shields.io/badge/Samba-4.23-blue)
![Firewall](https://img.shields.io/badge/Firewall-ufw-orange)
![SSH](https://img.shields.io/badge/SSH-solo%20llave-success)
![Estado](https://img.shields.io/badge/Estado-validado%20en%20entorno%20real-brightgreen)

**Última validación:** noviembre de 2026.
**Nota de privacidad:** todas las direcciones IP, nombres de usuario, identificadores de disco y valores de red de este documento son **ficticios**. Sustitúyelos por los de tu entorno (ver la sección 4).

---

## Tabla de contenido

1. [Resumen](#1-resumen)
2. [Requisitos técnicos](#2-requisitos-técnicos)
3. [Arquitectura](#3-arquitectura)
4. [Variables y convenciones](#4-variables-y-convenciones)
5. [Despliegue paso a paso](#5-despliegue-paso-a-paso)
6. [Validación](#6-validación)
7. [Operación y mantenimiento](#7-operación-y-mantenimiento)
8. [Solución de problemas](#8-solución-de-problemas)
9. [Decisiones de diseño y seguridad](#9-decisiones-de-diseño-y-seguridad)
10. [Roadmap](#10-roadmap)
11. [Competencias demostradas](#11-competencias-demostradas)
12. [Referencias](#12-referencias)

---

## 1. Resumen

**Problema:** un servidor doméstico con un disco de datos sin usar y recursos limitados, que debe servir archivos a varias personas sin que unas vean los archivos de otras.

**Solución:** un NAS sobre Linux con Samba (SMB), con tres capas de control de acceso:

1. **Identidad:** cada persona tiene su usuario (de sistema y de Samba) y pertenece a un grupo.
2. **Permisos del sistema de archivos:** carpetas personales con modo `700` y una carpeta de grupo con `setgid`.
3. **Red:** firewall que solo abre el puerto SMB a las IP autorizadas.

**Resultado:**

- ~458 GB utilizables, montados de forma persistente y tolerante a fallos de arranque.
- Un recurso `personal` que dirige a cada usuario a **su propia carpeta privada**, sin editar `smb.conf` al agregar personas.
- Un recurso `compartido` de lectura y escritura para todo el grupo.
- Acceso administrativo por SSH solo con llave criptográfica.
- Cada paso tiene un comando de verificación y un procedimiento de reversión.

---

## 2. Requisitos técnicos

### 2.1 Hardware

| Componente | Entorno validado | Mínimo sugerido (estimado, no probado) |
|---|---|---|
| CPU | x86_64 | x86_64 de cualquier generación reciente |
| RAM | 8 GB | 2 GB (Samba consume poco) |
| Disco del sistema | SSD SATA | 20 GB libres |
| Disco de datos | HDD de ~500 GB **dedicado** (se formatea) | Cualquier disco dedicado |
| GPU | No requerida | No requerida |
| Red del servidor | Ethernet cableada | Ethernet recomendada |

### 2.2 Software

| Componente | Versión validada | Notas |
|---|---|---|
| Sistema operativo | Ubuntu Server 26.04.1 LTS (sin entorno gráfico) | Otras versiones LTS basadas en Debian/Ubuntu deberían funcionar (no probado) |
| Samba | 4.23.x | Instalado desde los repositorios de Ubuntu |
| ufw | Incluido en Ubuntu | Firewall |
| OpenSSH Server | Incluido en Ubuntu | Administración remota |
| Herramientas | `parted`, `mkfs.ext4`, `lsblk`, `blkid` | Incluidas en Ubuntu Server |
| Clientes | Windows 10/11 | PowerShell y CMD; cliente SSH (OpenSSH, MobaXterm, PuTTY o similar) |

### 2.3 Red

- LAN IPv4 con DHCP en un router doméstico.
- **IP fija** para el servidor y para cada cliente autorizado, mediante reserva DHCP o IP manual. Es necesario porque el firewall filtra por IP de origen.
- **Nunca** expongas el puerto 445/tcp a Internet ni lo reenvíes en el router.

### 2.4 Privilegios y conocimientos previos

- Una cuenta con `sudo` en el servidor.
- Acceso por consola o SSH al servidor.
- Conocimientos básicos de línea de comandos Linux, direccionamiento IP y permisos de archivos.
- Un disco que **pueda ser formateado**: el proceso destruye su contenido.

### 2.5 Tiempo estimado

Entre 60 y 90 minutos para la primera vez.

---

## 3. Arquitectura

```mermaid
flowchart LR
    subgraph LAN["LAN 10.0.50.0/24"]
        ADM["Estación del administrador<br/>10.0.50.20"]
        CLI["Cliente Windows (usuario1)<br/>10.0.50.200"]
        SRV["Servidor NAS (Ubuntu Server)<br/>10.0.50.10"]
    end
    ADM -- "SSH 22/tcp (solo llave)" --> SRV
    ADM -- "SMB 445/tcp" --> SRV
    CLI -- "SMB 445/tcp" --> SRV
    SRV --- DISK[("HDD ext4<br/>/srv/nas")]
```

### 3.1 Recursos de Samba

| Recurso (nombre en Windows) | Carpeta real | Quién entra | Permisos de lo que se crea |
|---|---|---|---|
| `personal` | `/srv/nas/usuarios/<usuario>` | Miembros del grupo `nasusers`, **cada uno solo a la suya** | Archivos `0600`, carpetas `0700` |
| `compartido` | `/srv/nas/compartido` | Miembros del grupo `nasusers` | Archivos `0660`, carpetas `0770`, grupo forzado `nasusers` |

`personal` **no es una carpeta real**: es un nombre en `smb.conf`. La variable `%U` de Samba se sustituye por el usuario que se conecta, así que un solo recurso sirve una carpeta distinta a cada persona.

### 3.2 Estructura en disco

```
/srv/nas/                           (punto de montaje del HDD, ext4)
├── compartido/                     root:nasusers   drwxrws---  (2770)
├── usuarios/
│   ├── admin/                      admin           drwx------  (700)
│   └── usuario1/                   usuario1        drwx------  (700)
└── lost+found/                     (normal de ext4)
```

### 3.3 Matriz de acceso esperada

| Usuario | Shell en el servidor | `personal` | `compartido` | SSH |
|---|---|---|---|---|
| `admin` | `bash` (con `sudo`) | Solo su carpeta | Lectura y escritura | Sí, con llave |
| `usuario1` | `nologin` | Solo su carpeta | Lectura y escritura | No |

### 3.4 Política de firewall

| Puerto | Origen permitido | Propósito |
|---|---|---|
| 22/tcp | Solo la IP del administrador | SSH |
| 445/tcp | Una regla por cada cliente autorizado | SMB |
| Todo lo demás entrante | Denegado por defecto | |

---

## 4. Variables y convenciones

Reemplaza estos marcadores en todos los comandos. Los valores de ejemplo son ficticios.

| Marcador | Significado | Valor de ejemplo |
|---|---|---|
| `<DISCO>` | Disco de datos completo | `/dev/sdb` |
| `<PARTICION>` | Partición creada en el disco de datos | `/dev/sdb1` |
| `<UUID>` | UUID de la partición (se obtiene en el paso 1.4) | `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` |
| `<ADMIN>` | Usuario administrador del servidor | `admin` |
| `<USUARIO>` | Usuario estándar del NAS | `usuario1` |
| `<IP_SERVIDOR>` | IP fija del servidor | `10.0.50.10` |
| `<IP_ADMIN>` | IP fija de la estación del administrador | `10.0.50.20` |
| `<IP_CLIENTE>` | IP fija del equipo de un usuario | `10.0.50.200` |

Convenciones:

- Los comandos que empiezan con `sudo` se ejecutan en el **servidor**.
- Los bloques marcados como PowerShell o CMD se ejecutan en el **cliente Windows**.
- Antes de editar un archivo de configuración se crea una copia de respaldo con `cp`.

---

## 5. Despliegue paso a paso

### Fase 1: almacenamiento

#### 1.1 Identificar el disco de datos

```bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINT
```

El disco de datos es el que coincide en modelo y tamaño, **no tiene puntos de montaje** y no contiene el sistema. El disco del sistema muestra particiones montadas en `/` y `/boot/efi`.

> **Advertencia:** los pasos 1.2 y 1.3 destruyen todo el contenido del disco. Confirma dos veces que `<DISCO>` es el correcto antes de continuar.

#### 1.2 Crear la tabla de particiones y una partición

```bash
sudo parted <DISCO> --script mklabel gpt mkpart primary ext4 0% 100%
lsblk <DISCO>
```

`mklabel gpt` crea una tabla de particiones nueva y `mkpart` genera una única partición con todo el espacio. Si el disco tenía un sistema de archivos anterior, `lsblk` puede seguir mostrándolo (por ejemplo `ntfs`) hasta el formateo.

#### 1.3 Formatear en ext4

```bash
sudo mkfs.ext4 -m 0 -L nas <PARTICION>
lsblk -f <DISCO>
```

- `-m 0` libera el 5 % que ext4 reserva para root, innecesario en un disco de datos.
- `-L nas` asigna una etiqueta legible.
- Si pregunta por una firma anterior, confirma con `y`.

**Resultado esperado:** la partición aparece como `ext4`, con la etiqueta `nas` y un UUID.

#### 1.4 Montaje permanente por UUID

```bash
sudo blkid -s UUID -o value <PARTICION>
sudo mkdir -p /srv/nas
sudo cp /etc/fstab /etc/fstab.bak
echo 'UUID=<UUID> /srv/nas ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload
sudo mount -a
df -h /srv/nas
```

- Se monta por **UUID** y no por `/dev/sdb1`, porque el nombre del dispositivo puede cambiar entre arranques.
- `nofail` evita que el servidor se quede detenido en el arranque si el disco falla.
- `mount -a` monta de inmediato y delata errores de sintaxis en `fstab`.

**Resultado esperado:** `<PARTICION>` con ~458 G y 1 % de uso, montado en `/srv/nas`.

---

### Fase 2: Samba, grupo y usuarios

#### 2.1 Instalar Samba

```bash
sudo apt update && sudo apt install -y samba
smbd --version
```

#### 2.2 Crear el grupo y los usuarios del sistema

```bash
sudo groupadd nasusers
sudo usermod -aG nasusers <ADMIN>
sudo useradd -M -s /usr/sbin/nologin <USUARIO>
sudo usermod -aG nasusers <USUARIO>
```

- `useradd -M` no crea carpeta en `/home`, y `nologin` impide que el usuario abra sesión en el servidor. Samba funciona igual.
- Si el usuario ya existe y tiene shell, ciérrala con `sudo usermod -s /usr/sbin/nologin <USUARIO>`.

#### 2.3 Crear las carpetas y asignar permisos

```bash
sudo mkdir -p /srv/nas/usuarios/<ADMIN> /srv/nas/usuarios/<USUARIO> /srv/nas/compartido

sudo chown <ADMIN>:<ADMIN> /srv/nas/usuarios/<ADMIN>
sudo chown <USUARIO>:<USUARIO> /srv/nas/usuarios/<USUARIO>
sudo chmod 700 /srv/nas/usuarios/<ADMIN> /srv/nas/usuarios/<USUARIO>

sudo chown root:nasusers /srv/nas/compartido
sudo chmod 2770 /srv/nas/compartido
```

- `700` hace privada cada carpeta personal: ni siquiera otro miembro del grupo puede entrar.
- `2770` en la carpeta de grupo incluye el bit **setgid**: lo que se cree dentro hereda el grupo `nasusers`.

#### 2.4 Definir los recursos en Samba

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak
sudo tee -a /etc/samba/smb.conf > /dev/null <<'EOF'

[personal]
   path = /srv/nas/usuarios/%U
   read only = no
   valid users = @nasusers
   create mask = 0600
   directory mask = 0700

[compartido]
   path = /srv/nas/compartido
   read only = no
   valid users = @nasusers
   force group = nasusers
   create mask = 0660
   directory mask = 0770
EOF
```

- `valid users = @nasusers` limita ambos recursos al grupo.
- `force group` asegura que todo archivo nuevo pertenezca al grupo, de modo que nadie quede bloqueado fuera de archivos ajenos.

#### 2.5 Crear las contraseñas de Samba y reiniciar el servicio

```bash
sudo smbpasswd -a <ADMIN>
sudo smbpasswd -a <USUARIO>
sudo systemctl restart smbd
```

La contraseña de Samba es **independiente** de la del sistema y no se sincronizan. Lo ideal es que cada persona escriba la suya directamente.

**Verificación:**

```bash
testparm -s 2>/dev/null | grep '^\['
sudo pdbedit -L
systemctl is-active smbd
```

Deberías ver los recursos `[personal]` y `[compartido]`, a los dos usuarios listados y `active`. El aviso "Weak crypto is allowed" que imprime `testparm` es informativo (compatibilidad con NTLM); se trata en la sección 10.

---

### Fase 3: firewall

> **Importante:** crea la regla de SSH **antes** de habilitar `ufw`; de lo contrario pierdes tu sesión.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from <IP_ADMIN> to any port 22 proto tcp comment 'SSH admin'
sudo ufw allow from <IP_ADMIN> to any port 445 proto tcp comment 'Samba admin'
sudo ufw allow from <IP_CLIENTE> to any port 445 proto tcp comment 'Samba usuario1'
sudo ufw enable
sudo ufw status numbered
```

- Solo se abre **445/tcp** (SMB moderno). Los puertos 137-139 son de NetBIOS antiguo y no hacen falta.
- No se crean reglas para direcciones IPv6 *link-local* (`fe80::`): cambian con facilidad y requieren indicar la interfaz. El acceso se hace por IPv4.
- Para dar acceso a toda la LAN en lugar de equipos concretos, se sustituye la IP por la subred (`10.0.50.0/24`). Es más cómodo, pero menos restrictivo.

---

### Fase 4: clientes Windows

#### 4.1 IP fija del cliente

Si tu router permite **reservas DHCP**, úsalas. Si no, fija la IP manualmente en Windows: Configuración → Red e Internet → propiedades de la red → Asignación de IP → Editar → Manual → IPv4.

| Campo | Valor |
|---|---|
| Dirección IP | `<IP_CLIENTE>` |
| Longitud del prefijo | `24` (equivale a `255.255.255.0`) |
| Puerta de enlace y DNS | Los que ya tenía el equipo (`ipconfig /all`) |

Recomendaciones:

- Elige una IP en el **extremo alto** del rango DHCP (por ejemplo `.200`), porque el router las asigna al final.
- Confirma que esté libre antes de usarla: `ping -c 2 <IP_CLIENTE>` desde el servidor debe dar 100 % de pérdida, y revisa la lista de equipos conectados del router.
- Desactiva las "direcciones de hardware aleatorias" de la red Wi-Fi.

#### 4.2 Probar conectividad (PowerShell)

```powershell
Test-NetConnection <IP_SERVIDOR> -Port 445
```

`TcpTestSucceeded : True` confirma que la red y el firewall están bien.

#### 4.3 Conectar las unidades de red (CMD)

```
net use * /delete /y
net use P: \\<IP_SERVIDOR>\personal /user:<USUARIO> * /persistent:yes
net use F: \\<IP_SERVIDOR>\compartido /user:<USUARIO> * /persistent:yes
net use
```

- `*` solicita la contraseña sin mostrarla en pantalla.
- Se usa `net use` y no el Explorador de archivos porque este último puede intentar autenticarse con la cuenta local de Windows en lugar del usuario de Samba.
- Ambas conexiones deben aparecer como **OK**.

---

### Fase 5 (opcional): SSH solo con llave

Elimina la autenticación por contraseña, el vector más común de fuerza bruta.

#### 5.1 Generar la llave y copiarla al servidor (en el cliente)

```bash
ssh-keygen -t ed25519 -C "admin@estacion"
ssh-copy-id -i ~/.ssh/id_ed25519.pub <ADMIN>@<IP_SERVIDOR>
ssh -i ~/.ssh/id_ed25519 <ADMIN>@<IP_SERVIDOR>
```

- Protege la llave con una **frase de paso**. La frase nunca viaja a la red: solo desbloquea el archivo de la llave en tu equipo.
- En PowerShell, que no incluye `ssh-copy-id`, puedes instalar la llave pública así:
  ```powershell
  type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <ADMIN>@<IP_SERVIDOR> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
  ```
- **Comprueba que entras con la llave antes de continuar.** Deja abierta una sesión como salvavidas.

#### 5.2 Endurecer el servicio SSH (en el servidor)

```bash
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
AllowUsers <ADMIN>
MaxAuthTries 3
LoginGraceTime 30
EOF
sudo sshd -t && sudo systemctl reload ssh
```

- El prefijo `00-` hace que el archivo se lea primero; en OpenSSH, la primera directiva encontrada gana frente a otros archivos de `sshd_config.d`.
- `KbdInteractiveAuthentication no` es necesario: de lo contrario, con PAM activo, la contraseña podría seguir aceptándose.
- `sshd -t` valida la sintaxis y, si falla, no recarga el servicio.
- `reload` aplica los cambios sin cerrar las sesiones abiertas.

**Verificación:**

```bash
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication|allowusers|maxauthtries)'
```

Y desde el cliente, la contraseña debe ser rechazada:

```bash
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password <ADMIN>@<IP_SERVIDOR>
# Resultado correcto: Permission denied (publickey).
```

> **Respalda tu llave privada** en un medio seguro. Si la pierdes con la contraseña ya desactivada, solo podrás recuperar el acceso con teclado y monitor en el servidor.

---

## 6. Validación

| # | Prueba | Cómo | Resultado esperado |
|---|---|---|---|
| 1 | Montaje del disco | `df -h /srv/nas` | Partición de ~458 G montada |
| 2 | Recursos Samba | `testparm -s 2>/dev/null \| grep '^\['` | Aparecen `[personal]` y `[compartido]` |
| 3 | Conectividad SMB | `Test-NetConnection <IP_SERVIDOR> -Port 445` (cliente) | `TcpTestSucceeded : True` |
| 4 | Escritura en `personal` | Crear un archivo en `P:` y ejecutar `sudo ls -l /srv/nas/usuarios/<USUARIO>` | El archivo existe y su dueño es `<USUARIO>` |
| 5 | Escritura en `compartido` | Crear un archivo en `F:` y ejecutar `ls -l /srv/nas/compartido` | Dueño `<USUARIO>`, grupo `nasusers` |
| 6 | Aislamiento | Desde la cuenta de un usuario, buscar archivos de otro en `P:` | No existen: cada quien solo ve su carpeta |
| 7 | Privacidad en el servidor | `ls /srv/nas/usuarios/<OTRO>` sin `sudo` | `Permiso denegado` |
| 8 | Firewall | Conectar desde una IP **no** autorizada | La conexión se agota por tiempo |
| 9 | SSH sin contraseña | Intento con contraseña (ver 5.2) | `Permission denied (publickey).` |

---

## 7. Operación y mantenimiento

### 7.1 Agregar un usuario

1. **Cliente:** fijar su IP (sección 4.1) y comprobar que esté libre.
2. **Servidor:**
   ```bash
   sudo useradd -M -s /usr/sbin/nologin <USUARIO>
   sudo mkdir -p /srv/nas/usuarios/<USUARIO>
   sudo chown <USUARIO>:<USUARIO> /srv/nas/usuarios/<USUARIO>
   sudo chmod 700 /srv/nas/usuarios/<USUARIO>
   sudo smbpasswd -a <USUARIO>
   sudo usermod -aG nasusers <USUARIO>
   sudo ufw allow from <IP_CLIENTE> to any port 445 proto tcp comment 'Samba <USUARIO>'
   ```
3. **Verificar:** `sudo pdbedit -L`, `id <USUARIO>` y `sudo ufw status numbered`.
4. **Cliente:** conectar las unidades (sección 4.3).

No hace falta tocar `smb.conf`: los recursos `personal` y `compartido` ya sirven a cualquier miembro del grupo.

### 7.2 Quitar un usuario

```bash
sudo smbpasswd -x <USUARIO>
sudo gpasswd -d <USUARIO> nasusers
sudo ufw status numbered
sudo ufw delete <número de su regla 445>
sudo userdel <USUARIO>
# Opcional e irreversible: borrar sus datos
sudo rm -rf /srv/nas/usuarios/<USUARIO>
```

### 7.3 Comandos de mantenimiento

| Objetivo | Comando |
|---|---|
| Estado de Samba | `systemctl status smbd` |
| Usuarios de Samba | `sudo pdbedit -L` |
| Miembros del grupo | `getent group nasusers` |
| Quién está conectado | `sudo smbstatus` |
| Validar la configuración | `testparm -s` |
| Cambiar contraseña de Samba | `sudo smbpasswd <USUARIO>` |
| Espacio del disco | `df -h /srv/nas` |
| Reglas del firewall | `sudo ufw status numbered` |
| Restaurar un respaldo de Samba | `sudo cp /etc/samba/smb.conf.bak /etc/samba/smb.conf && sudo systemctl restart smbd` |

### 7.4 Reversión del despliegue

| Qué revertir | Cómo |
|---|---|
| Montaje permanente | `sudo umount /srv/nas`, restaurar `fstab` con `sudo cp /etc/fstab.bak /etc/fstab` y `sudo systemctl daemon-reload` |
| Configuración de Samba | Restaurar `smb.conf.bak` y reiniciar `smbd` |
| Reglas de firewall | `sudo ufw status numbered` y `sudo ufw delete <n>` |
| Hardening de SSH | `sudo rm /etc/ssh/sshd_config.d/00-hardening.conf && sudo systemctl reload ssh` |

### 7.5 Después de un corte de energía o un reinicio

Todo lo configurado es persistente: montaje, Samba, firewall y SSH se levantan solos. Revisión rápida:

```bash
df -h /srv/nas && systemctl is-active smbd
```

Si el disco no montó, el servidor arranca igual (por `nofail`), pero los recursos no funcionarán hasta resolverlo. Conviene que la BIOS tenga activada la opción de encender automáticamente al volver la corriente (*Restore on AC Power Loss*).

---

## 8. Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| El Explorador de Windows no abre `\\<IP_SERVIDOR>\personal` o no autentica | Intenta usar la cuenta local de Windows en lugar del usuario de Samba | `net use * /delete /y` y reconectar con `net use ... /user:<USUARIO>` |
| Error de sistema 1219 al conectar un segundo recurso | Windows no permite dos credenciales distintas hacia el mismo servidor | Limpiar con `net use * /delete /y` y reconectar **ambos** recursos con el mismo usuario; si persiste, reiniciar el equipo |
| `Test-NetConnection` devuelve `False` | La IP del cliente no coincide con la regla de `ufw`, o el firewall está bloqueando | Verifica `ipconfig` en el cliente y `sudo ufw status numbered` en el servidor |
| `smbclient //localhost/personal -U <USUARIO>` funciona pero Windows no | El problema está en el cliente (credenciales en caché) | Misma solución que el primer síntoma |
| `ls /srv/nas/compartido` da `Permiso denegado` por SSH | La sesión se abrió antes de añadir al usuario al grupo; Linux lee los grupos al iniciar sesión | Cerrar y volver a abrir la sesión SSH. Samba sí los lee en cada conexión nueva |
| Un recurso desapareció de `smb.conf` tras editarlo con `sed` | El rango de borrado abarcó más líneas de las previstas | Restaurar el respaldo y repetir con un patrón acotado por encabezados. Mejor aún: editar de forma manual o con un archivo de inclusión |
| El archivo se llama `nombre.txt.txt` | Windows oculta las extensiones conocidas | Cosmético; activa "Extensiones de nombre de archivo" en el Explorador |
| Permisos con un `+` al final (`drwxrws---+`) | Samba añadió una ACL al crear el archivo desde Windows | Es normal y no afecta el funcionamiento |
| El servidor no arranca limpio tras editar `fstab` | Error de sintaxis o UUID incorrecto | `nofail` evita el bloqueo; corrige la línea con `blkid` y `mount -a` |

---

## 9. Decisiones de diseño y seguridad

| Decisión | Razón |
|---|---|
| Montaje por UUID con `nofail` | El nombre `/dev/sdX` puede variar y un disco ausente no debe impedir que el servidor arranque |
| `ext4 -m 0` | En un disco de datos no tiene sentido reservar espacio para root |
| Un único recurso `personal` con `%U` | Escala: agregar una persona no requiere editar `smb.conf` |
| Shell `nologin` para usuarios estándar | Principio de mínimo privilegio: solo necesitan SMB, no una sesión en el servidor |
| Carpetas personales `700` | Aislamiento real a nivel de sistema de archivos, no solo de Samba |
| Grupo único con `setgid` + `force group` | Evita archivos huérfanos o bloqueados en la carpeta compartida |
| Contraseña de Samba separada de la del sistema | Un usuario de NAS no necesita (ni tiene) credenciales del sistema |
| Firewall con denegación por defecto y reglas por IP de origen | Defensa en profundidad: aunque falle la autenticación, el servicio no es alcanzable desde equipos no autorizados |
| Solo 445/tcp, sin NetBIOS | Reduce la superficie de ataque |
| SSH solo con llave, `AllowUsers` y root bloqueado | Elimina la fuerza bruta por contraseña y limita quién puede entrar |
| Respaldo de cada archivo de configuración antes de editarlo | Cada cambio es reversible |
| Un comando de verificación por cada paso | El despliegue se valida mientras se construye, no al final |

### Limitaciones conocidas

- **Un NAS no es un respaldo.** Con un solo disco y sin RAID, un fallo de hardware pierde los datos. Ver el roadmap.
- **No se fuerza todavía SMB3 ni se deshabilita NTLM por compatibilidad.** Samba lo señala con el aviso de "weak crypto". Ver el roadmap.
- **El tráfico SMB no se cifra por defecto.** Aceptable en una LAN doméstica de confianza; no lo uses sin VPN fuera de ella.
- **Las reglas por IP dependen de IP estáticas** y no sustituyen la autenticación: una IP puede suplantarse dentro de la misma LAN.
- **Sin cuotas de disco ni bit *sticky*** en la carpeta compartida: cualquier miembro del grupo puede borrar archivos de los demás. Si se desea evitarlo, `sudo chmod 3770 /srv/nas/compartido`.
- **Sin protección contra cortes de energía.** Un UPS evita corrupción de datos y desgaste del disco.

---

## 10. Roadmap

- [ ] Respaldos automáticos con `rsync` y `cron` (configuración, volúmenes de contenedores y datos críticos) hacia otro disco o ubicación remota.
- [ ] Endurecer Samba: `server min protocol = SMB3`, NTLMv2 únicamente y cifrado SMB.
- [ ] Bit *sticky* en la carpeta compartida (`3770`).
- [ ] Monitoreo de salud del disco con `smartmontools`.
- [ ] Cuotas por usuario.
- [ ] UPS con apagado automático ante batería baja.
- [ ] Actualizaciones de seguridad automáticas (`unattended-upgrades`) y verificación de reinicio pendiente.
- [ ] Monitoreo de disponibilidad y alertas.

---

## 11. Competencias demostradas

| Área | Evidencia en este proyecto |
|---|---|
| Administración de Linux | Particionado GPT, ext4, `fstab` por UUID, gestión de usuarios y grupos, permisos POSIX y `setgid` |
| Servicios de red | Despliegue y configuración de Samba (SMB), recursos dinámicos con `%U`, validación con `testparm`, `smbclient` y `pdbedit` |
| Seguridad (mínimo privilegio) | Cuentas sin shell, carpetas privadas, grupos y control de acceso en tres capas |
| Hardening | Firewall `ufw` con denegación por defecto, reglas por origen y SSH solo con llave (`sshd_config.d`) |
| Redes | Direccionamiento IPv4 y subredes, IP estáticas, diagnóstico de conectividad (`Test-NetConnection`) |
| Entornos mixtos | Integración de clientes Windows con servidor Linux (`net use`, credenciales, errores 1219) |
| Resolución de problemas | Diagnóstico por descarte: red, servidor, cliente; tabla de causas y soluciones |
| Gestión del cambio | Respaldos previos, verificación por paso, reversión documentada |
| Documentación técnica | Procedimiento replicable, parametrizado, con requisitos, validación y limitaciones explícitas |

---

## 12. Referencias

- Documentación de Ubuntu Server: https://ubuntu.com/server/docs
- Wiki de Samba: https://wiki.samba.org
- Páginas de manual: `man smb.conf`, `man ufw`, `man sshd_config`, `man fstab`

---

**Autor:** `@At0mic-Samurai`
