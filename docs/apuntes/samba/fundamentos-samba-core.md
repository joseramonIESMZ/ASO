# Fundamentos de la compartición de recursos con Samba

## 🎯 Relación con el currículo (RA y CE)

> **RA6. Integra sistemas libres y propietarios, justificando y garantizando su interoperabilidad.**

Este documento establece la base conceptual para comprender el papel de **Samba** en redes heterogéneas y preparar los despliegues prácticos posteriores del bloque. En particular, sienta las bases para:

- identificar la necesidad de compartir recursos en red entre sistemas operativos diferentes (Windows y GNU/Linux);
- comparar protocolos y estrategias de compartición de archivos y justificar la elección de SMB/Samba;
- comprender la arquitectura de Samba, sus servicios, su modelo de permisos en dos capas y sus modos de integración con Active Directory.

!!! info "Objetivo de estos apuntes"
    El objetivo de este tema no es todavía instalar ni configurar el servicio paso a paso, sino entender **qué problema resuelve Samba en un entorno híbrido Windows–Linux**, cómo funciona internamente el acceso a los recursos compartidos y qué modelo de despliegue conviene elegir en cada escenario empresarial.

---

## 🌐 1. El reto de los entornos híbridos (Windows y Linux)

En la mayoría de las organizaciones actuales no existe un único sistema operativo. Lo habitual es encontrar **infraestructuras híbridas** en las que conviven:

- **Estaciones de trabajo Windows** (y en ocasiones macOS o Linux) para los usuarios finales.
- **Active Directory (Windows Server)** como servicio centralizado de identidades, autenticación y políticas de grupo (GPO).
- **Servidores GNU/Linux** desplegados en máquinas virtuales o contenedores (por ejemplo, sobre Proxmox VE) para ofrecer servicios de red, almacenamiento compartido, aplicaciones web o automatización, aprovechando su estabilidad, bajo consumo de recursos y ausencia de costes de licencia por servidor o por acceso de cliente (CAL).

### Por qué compartir recursos entre ambos mundos no es trivial

Windows y Linux resuelven de forma diferente tres piezas fundamentales de cualquier servidor de archivos:

| Aspecto | Ecosistema Windows | Ecosistema GNU/Linux |
| :--- | :--- | :--- |
| **Protocolo nativo de red** | **SMB** (Server Message Block), rutas UNC (`\\servidor\recurso`). | **NFS** (Network File System), puntos de montaje en el árbol POSIX (`/mnt/...`). |
| **Identidades y autenticación** | Cuentas locales SAM o **Active Directory** (SID, Kerberos, NTLMv2). | Cuentas locales (`/etc/passwd`, `/etc/shadow`, UID/GID) o integración LDAP/AD. |
| **Permisos de archivos** | **NTFS** con listas de control de acceso (**ACL**) granulares y herencia. | Permisos **POSIX** clásicos (`rwx` para propietario, grupo y otros) ampliables con **POSIX ACL** y atributos extendidos (`xattr`). |

Sin una capa de interoperabilidad, un equipo cliente Windows no podría abrir de manera nativa una carpeta alojada en un servidor Linux ni utilizar sus credenciales de dominio para autenticarse frente a ella. **Samba actúa precisamente como ese puente.**

```mermaid
graph LR
    WIN["Clientes Windows 11<br>Explorador / Unidades P:, Z:"]
    LIN["Clientes Linux<br>mount -t cifs / smbclient"]
    DC["DC01 · Active Directory<br>DNS / LDAP / Kerberos"]
    SMB["FS-LINUX · Servidor Samba<br>Linux + smbd / winbindd"]
    DISK["Almacenamiento Linux<br>ext4 / XFS + permisos POSIX/ACL"]

    WIN == "SMB 2/3 · TCP 445" ==> SMB
    LIN == "SMB 2/3 · TCP 445" ==> SMB
    SMB -. "Autenticación e identidades<br>(en modo miembro de dominio)" .-> DC
    SMB --> DISK
```

---

## 🔄 2. Estrategias y protocolos para compartir recursos en red

Antes de desplegar un servidor de archivos conviene comparar las principales alternativas disponibles y valorar cuándo tiene sentido cada una:

| Protocolo / Tecnología | Entorno ideal | Ventajas principales | Limitaciones en entornos híbridos |
| :--- | :--- | :--- | :--- |
| **SMB (Samba en Linux / File Server en Windows)** | Redes Windows y **entornos híbridos** Windows–Linux–macOS. | Soporte nativo en Windows sin software adicional; integración con Active Directory, Kerberos y GPO de unidades de red; cifrado y firma en SMB 3.x; compartición de archivos e impresoras. | Requiere entender la interacción entre permisos del recurso Samba y permisos del sistema de archivos Linux. |
| **NFS (Network File System)** | Redes **Linux/Unix** puras y almacenamiento para hipervisores (ej. Proxmox). | Muy eficiente y ligero entre sistemas Linux; preserva directamente la semántica POSIX (`UID`/`GID`). | Soporte limitado o secundario en clientes Windows de escritorio; no se integra de forma natural con el flujo habitual de rutas UNC y GPO en Windows. |
| **SFTP / SSHFS / WebDAV** | Transferencias puntuales o acceso remoto a través de redes externas (WAN). | Cifrado sobre SSH o HTTPS; fácil de publicar en escenarios concretos sin abrir SMB a Internet. | No está pensado como sistema corporativo principal de carpetas compartidas, bloqueos concurrentes de documentos ni mapeo transparente de unidades en dominio. |

!!! tip "Criterio de elección"
    - Entre servidores Linux o para almacenamiento de infraestructura (como datastores en Proxmox), **NFS** suele ser una opción excelente.
    - Cuando los usuarios finales trabajan desde **Windows** —o conviven puestos Windows y Linux en la misma red corporativa—, **SMB mediante Samba** es el estándar de facto.

---

## 🧩 3. ¿Qué es Samba y qué problema resuelve?

**Samba** es una suite de software libre (licencia GNU GPL) que implementa el protocolo de red **SMB (Server Message Block)** y los servicios de interoperabilidad asociados en sistemas operativos Unix y GNU/Linux.

Gracias a Samba, un servidor Linux puede presentarse en la red exactamente igual que un servidor Windows y ofrecer:

- **Compartición de archivos y carpetas:** accesibles desde Windows mediante rutas UNC (`\\fs01\material`) o asignadas a letras de unidad (`P:`, `Z:`), y montables igualmente desde clientes Linux o macOS.
- **Compartición de impresoras:** integración con el sistema de impresión de Linux (**CUPS**) para publicar colas de impresión a clientes Windows.
- **Autenticación y control de acceso:** validación de usuarios mediante cuentas locales del propio servidor Samba o delegando la autenticación en un dominio **Active Directory**.
- **Interoperabilidad de identidades en dominio:** integración del sistema Linux con usuarios y grupos de Active Directory, evitando duplicar contraseñas en cada servidor.

### Aclaración técnica: SMB frente a CIFS

Es muy frecuente encontrar los términos **SMB** y **CIFS** usados como sinónimos, pero conviene distinguirlos con rigor:

- **SMB (Server Message Block)** es el nombre real del protocolo de red. A lo largo del tiempo ha evolucionado desde **SMB1** hasta las versiones modernas **SMB2** y **SMB3** (3.0, 3.0.2 y 3.1.1), que aportan mejoras críticas en rendimiento, negociación segura, firma de paquetes y cifrado de extremo a extremo.
- **CIFS (Common Internet File System)** fue un dialecto concreto basado en la antigua versión **SMB1**. Hoy se considera **obsoleto e inseguro** (asociado históricamente a vulnerabilidades graves como *EternalBlue / WannaCry*) y está deshabilitado por defecto tanto en Windows modernos como en las versiones actuales de Samba.

!!! warning "Por qué sigue apareciendo el nombre «cifs» en Linux"
    En sistemas Linux el paquete cliente y el tipo de montaje conservan por motivos históricos el nombre `cifs` (por ejemplo, `cifs-utils` o `mount -t cifs`). Sin embargo, al conectarse con opciones actuales, el cliente negocia **SMB 2.x o SMB 3.x**, nunca el antiguo CIFS/SMB1 salvo que se fuerce explícitamente (algo que debe evitarse en producción).

---

## ⚙️ 4. Arquitectura básica de Samba

Desde el punto de vista de un administrador de sistemas, Samba no es un único programa monolítico, sino un conjunto de **demonios (servicios)** gestionados por `systemd` y gobernados por un archivo de configuración central.

### 4.1. Demonios principales

| Demonio | Servicio `systemd` habitual | Función principal |
| :--- | :--- | :--- |
| **`smbd`** | `smbd.service` | **Núcleo del servicio de archivos e impresión.** Atiende las conexiones SMB de los clientes, autentica sesiones y aplica los permisos de acceso sobre carpetas e impresoras compartidas. |
| **`nmbd`** | `nmbd.service` | Implementa el servicio clásico de **nombres NetBIOS** y la exploración antigua de red (*Network Browsing*). En redes modernas basadas en DNS y Active Directory suele ser prescindible y con frecuencia se deshabilita para reducir la superficie de exposición. |
| **`winbindd`** | `winbind.service` | **Puente con Active Directory.** Cuando el servidor Linux se une a un dominio Windows, traduce los identificadores de seguridad (**SID**) de AD en identificadores Unix (**UID/GID**) mediante *ID Mapping* y permite que Linux reconozca usuarios y grupos del dominio. |

!!! note "Descubrimiento de equipos en redes modernas"
    Windows moderno deshabilita SMB1 y el antiguo servicio de exploración NetBIOS. Por ello, los servidores Samba no aparecen automáticamente en el apartado «Red» del Explorador salvo que se despliegue un servicio adicional basado en **WSD (Web Services for Devices)** como `wsdd`. En entornos profesionales, la práctica recomendada es acceder siempre mediante **nombre DNS** (`\\fs01.int.empresa.asix\recurso`) o mediante **unidades asignadas por GPO**, sin depender del descubrimiento por difusión (*broadcast*).

### 4.2. El archivo de configuración `/etc/samba/smb.conf`

Toda la configuración del servidor Samba se centraliza en el fichero de texto plano `/etc/samba/smb.conf`, organizado en secciones tipo INI:

- **`[global]`:** define el comportamiento general del servidor (nombre del grupo de trabajo o dominio, rol de seguridad, versiones mínimas de SMB permitidas, registro de eventos y parámetros de integración con AD).
- **Secciones de recurso (por ejemplo, `[MaterialAula]` o `[Comun]`):** cada bloque define un recurso compartido concreto, indicando la ruta real en el sistema de archivos Linux (`path`), quién puede acceder, si es de solo lectura o escritura y las máscaras de permisos aplicadas a los nuevos archivos.

Antes de recargar el servicio tras un cambio, Samba proporciona la utilidad `testparm` para validar la sintaxis de `smb.conf` y detectar errores de configuración.

### 4.3. Puertos de red implicados

| Puerto y protocolo | Uso en Samba | Situación actual |
| :--- | :--- | :--- |
| **TCP 445** | Tráfico SMB directo sobre TCP/IP (`smbd`). | **Imprescindible.** Es el único puerto SMB necesario en redes modernas. |
| **TCP 139** | SMB sobre NetBIOS (`smbd`). | Heredado; solo necesario por compatibilidad con clientes muy antiguos. |
| **UDP 137 / 138** | Resolución de nombres y datagramas NetBIOS (`nmbd`). | Heredado; prescindible cuando se trabaja con DNS. |

Cuando Samba se integra como miembro de Active Directory, el servidor Linux necesita además conectividad saliente hacia el Controlador de Dominio en los servicios propios del dominio (**DNS UDP/TCP 53**, **Kerberos TCP/UDP 88**, **LDAP TCP 389 / LDAPS 636** y **NTP UDP 123** para sincronización horaria).

---

## 🔐 5. Dos capas de permisos: recurso compartido y sistema de archivos

Uno de los errores más frecuentes al administrar servidores de archivos —tanto en Windows Server como en Samba— consiste en configurar únicamente los permisos del recurso compartido y olvidar los permisos reales de la carpeta en disco.

En Samba, cada operación de un usuario atraviesa **dos filtros consecutivos**:

```mermaid
flowchart LR
    C["Cliente<br>Windows / Linux"] --> A["1. Autenticación<br>Cuenta Samba local o AD"]
    A --> S["2. Permisos de Samba<br>smb.conf (recurso compartido)"]
    S --> F["3. Permisos de Linux<br>POSIX (rwx) / ACLs en disco"]
    F --> D["Acceso efectivo<br>al archivo o carpeta"]
```

1. **Permisos del recurso en Samba (`smb.conf`):** controlan el acceso *a través de la red* (por ejemplo, qué usuarios o grupos tienen permitido conectarse al recurso y si el recurso admite escritura o es de solo lectura).
2. **Permisos del sistema de archivos Linux:** una vez que `smbd` acepta la petición de red, actúa en el sistema operativo **bajo la identidad del usuario Linux correspondiente** (o la identidad mapeada del dominio). El kernel Linux comprueba entonces los permisos reales del directorio y del archivo (propietario, grupo, permisos `rwx` o **ACLs POSIX / extendidas**).

!!! warning "Regla de oro del permiso efectivo"
    El acceso final que obtiene un usuario es siempre **el más restrictivo de las dos capas**.
    - Si en `smb.conf` un recurso es de escritura (`read only = no`), pero el usuario no tiene permiso `w` en la carpeta Linux, **no podrá guardar archivos**.
    - Si el usuario tiene permisos totales (`rwx`) en Linux, pero en `smb.conf` el recurso está en solo lectura (`read only = yes`), **tampoco podrá modificar nada a través de la red**.

### Permisos POSIX frente a ACLs avanzadas

- En escenarios sencillos con usuarios y grupos locales, suele bastar con combinar `chown`, `chmod` y los permisos de `smb.conf` (junto con el bit `SGID` para heredar el grupo en carpetas compartidas).
- En escenarios empresariales integrados con Active Directory —donde varios grupos necesitan niveles de acceso distintos sobre una misma jerarquía de carpetas—, el modelo POSIX básico (un único propietario y un único grupo) se queda corto. En esos casos Samba permite trabajar con **POSIX ACLs** (`setfacl`/`getfacl`) o almacenar **ACLs estilo Windows en atributos extendidos (`vfs_acl_xattr`)**, lo que permite incluso gestionar permisos desde la pestaña *Seguridad* de Windows.

---

## 🏗️ 6. Roles y modelos de despliegue de Samba

Samba es una herramienta muy versátil que puede adoptar diferentes roles según la arquitectura de la organización. En la administración de sistemas distinguimos tres modelos principales:

### 6.1. Servidor independiente (*Standalone Server*)

El servidor Linux funciona de forma autónoma, sin formar parte de un dominio Windows.

- Los usuarios y contraseñas se gestionan localmente en el propio servidor Linux y se registran en la base de datos de credenciales de Samba (por ejemplo, mediante `smbpasswd` o `pdbedit`).
- Cada usuario Samba se corresponde con una cuenta de usuario del sistema Linux.
- Es sencillo de desplegar y adecuado para redes pequeñas, grupos de trabajo o pruebas iniciales de compartición.
- Su principal limitación es la **duplicación de identidades**: si hay 200 usuarios en la empresa, habría que crearlos y mantener sus contraseñas manualmente en cada servidor independiente.

### 6.2. Servidor miembro de dominio (*Domain Member*)

El servidor Linux con Samba se une a un dominio de **Active Directory** ya existente (administrado por uno o varios controladores Windows Server).

- **No se crean cuentas locales** para cada usuario en el servidor Linux: la autenticación se delega en Active Directory mediante **Kerberos** (con soporte de **Single Sign-On / SSO**).
- Un usuario que ya ha iniciado sesión en su equipo Windows del dominio accede a las carpetas del servidor Linux de forma transparente, sin volver a introducir su contraseña.
- Los permisos de los recursos compartidos se asignan directamente a **grupos de seguridad de Active Directory** (por ejemplo, `GG_Laboratorio` o `GG_Profesorado`).
- Las carpetas servidas por Samba pueden mapearse automáticamente como unidades de red en los puestos Windows mediante las **GPO de Preferencias** vistas en el bloque de Active Directory.

!!! info "Escenario estándar en infraestructuras híbridas"
    El modelo de **servidor miembro de dominio** es el más utilizado en empresas y centros educativos que ya cuentan con Active Directory: combina la gestión centralizada de identidades y políticas de Windows Server con la eficiencia y flexibilidad de Linux como servidor de archivos.

### 6.3. Controlador de Dominio Active Directory (*Samba AD DC*)

Desde Samba 4, la suite también es capaz de actuar como **Controlador de Dominio compatible con Active Directory**, proporcionando servicios LDAP, Kerberos, DNS interno y soporte básico de políticas de grupo sin necesidad de licencias de Windows Server.

Conviene conocer su existencia como alternativa de software libre en organizaciones que buscan prescindir de Windows Server en la capa de directorio. No obstante, en nuestro laboratorio el rol de Controlador de Dominio lo desempeña **Windows Server**, y utilizaremos Samba en sus dos papeles más habituales como servidor de archivos: primero en modo **independiente** y después como **miembro del dominio**.

### Comparativa: servidor independiente frente a miembro de dominio

| Característica | Servidor independiente (*Standalone*) | Miembro de dominio (*Domain Member*) |
| :--- | :--- | :--- |
| **Base de datos de usuarios** | Local en el servidor Samba. | Centralizada en Active Directory. |
| **Autenticación habitual** | NTLMv2 contra la base local de Samba. | **Kerberos (SSO)** y NTLMv2 validados por el DC. |
| **Escalabilidad** | Baja (gestión manual por servidor). | Alta (gestión centralizada para cientos o miles de usuarios). |
| **Asignación de permisos** | Usuarios y grupos locales de Linux. | Usuarios y grupos de seguridad de Active Directory. |
| **Integración con GPO de unidades** | Requiere credenciales separadas o sincronizadas. | Transparente mediante el ticket Kerberos de la sesión del dominio. |
| **Uso típico** | Redes domésticas, pequeños equipos o laboratorios base. | Infraestructuras corporativas híbridas con Windows Server AD. |

---

## 🧭 7. Hoja de ruta del bloque de Samba

Con estos fundamentos claros, los siguientes apartados del bloque desarrollan la puesta en marcha progresiva de Samba en nuestro laboratorio:

1. **Instalación y configuración básica:** instalación de paquetes en Linux, estructura inicial de `/etc/samba/smb.conf`, validación con `testparm`, apertura del cortafuegos (TCP 445) y comprobación del servicio `smbd`.
2. **Compartición de recursos con usuarios locales:** configuración en modo *Standalone*, creación de cuentas locales y credenciales Samba, ajuste de permisos en dos capas y pruebas de acceso desde clientes Windows y Linux.
3. **Integración con Active Directory:** requisitos previos de red (DNS del dominio y sincronización horaria NTP), configuración de Kerberos y Winbind, y unión del servidor Linux al dominio Windows.
4. **Compartición de recursos con usuarios del dominio Windows:** publicación de carpetas corporativas con permisos basados en grupos de Active Directory, uso de ACLs y acceso transparente desde puestos Windows del dominio.
