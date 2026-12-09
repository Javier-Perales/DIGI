---
title: Sprint 1.3 Conectividad. Redes y Dispositivos Móviles
sda: Misión 1. Infraestructura
tags:
criterios_evaluacion:
entregable:
---
> [!abstract] Reto
> En este sprint aprenderemos cómo funcionan las redes informáticas y las principales tecnologías de conectividad, tanto por cable como inalámbricas (Ethernet, Wi-Fi, 4G/5G, Bluetooth y NFC). También descubriremos cómo se identifican los dispositivos mediante direcciones IP, cómo configurar conexiones y cómo diagnosticar problemas habituales.
>
>Nuestro reto será diseñar una **solución de conectividad eficiente y segura para el negocio de nuestro cliente**, aplicando los conocimientos adquiridos a situaciones reales.

# 1. Fundamentos de la conectividad

>[!example] Anatomía de la conectividad cableada
>Inspecciona el ordenador de clase y resuelve las siguientes cuestiones:
>- ¿Qué cable sale de la parte trasera del ordenador para daros Internet?
>- ¿Cómo es el conector que tiene en los extremos?
>- ¿A dónde va a parar en la pared?

La **conectividad** es la capacidad que tienen los dispositivos electrónicos para establecer conexiones e intercambiar información con otros dispositivos o redes.

![[recursos/conectividad.png]]

Podemos distinguir dos formas principales de conexión:

- **Conexiones cableadas**: utilizan un medio físico, como un cable Ethernet, para transmitir información. Suelen proporcionar una conexión estable.
- **Conexiones inalámbrica**s: transmiten información mediante ondas electromagnéticas, sin necesidad de un cable entre los dispositivos. Por ejemplo, Wi-Fi y Bluetooth.

## 1.1 ¿Qué es una red informática?

Una **red informática** es un conjunto de dispositivos interconectados que pueden comunicarse entre sí y compartir información o recursos.

En una pequeña empresa, una red permite:

- Compartir una impresora entre varios ordenadores.
- Acceder a documentos almacenados en otro equipo o servidor.
- Utilizar una misma conexión a Internet.
- Conectar teléfonos móviles, tabletas y otros dispositivos.
- Acceder a servicios internos del negocio.

![[recursos/red_informática.png]]

### 1.1.1 Tipos de redes según su extensión

|Tipo|Significado|Características y ejemplo|
|---|---|---|
|LAN|Local Area Network|Red local de una oficina, vivienda o instituto.|
|WLAN|Wireless Local Area Network|Red local inalámbrica, normalmente mediante Wi-Fi.|
|WAN|Wide Area Network|Red extensa que conecta redes situadas en diferentes ubicaciones geográficas.|

**¿Y qué es Internet?**

Internet es una red mundial formada por numerosas redes interconectadas. Permite acceder a servicios como páginas web, correo electrónico, almacenamiento en la nube y aplicaciones de mensajería.

Una LAN puede funcionar perfectamente sin Internet.

# 2. Elementos de una red informática

Para conectar los dispositivos de una empresa necesitamos conocer qué función desempeña cada componente.

- **Tarjeta de red (NIC)**. Es el componente que permite que un dispositivo se conecte a una red. Puede ser Ethernet o Wi-Fi. Los ordenadores suelen incorporar una o varias interfaces de red.
![[recursos/nic.png|300]]

- **Switch o conmutador**. Permite conectar varios dispositivos mediante cables Ethernet dentro de una red local. Por ejemplo, los ordenadores y la impresora de la empresa.
![[recursos/switch.png|350]]

- **Router o enrutador.** Permite comunicar redes diferentes. En una oficina, suele conectar la red local con Internet. Muchos routers domésticos incorporan también funciones de switch y Wi-Fi.
![[recursos/router.png|350]]

- **Punto de acceso inalámbrico (AP)**. Permite conectar dispositivos mediante Wi-Fi a una red local. Es especialmente útil para teléfonos móviles, tabletas y portátiles.
![[recursos/punto_acceso.png|350]]

- **Cable Ethernet**. Es uno de los medios físicos más utilizados en redes locales. Los cables de pares trenzados, como Cat 5e y Cat 6, suelen utilizar conectores conocidos como RJ45.

![[recursos/cable rj45.png|300]]
## 2.1 Diferencia entre switch y router

Aunque ambos conectan dispositivos, tienen funciones distintas.

| Switch                                                 | Router                                              |
| ------------------------------------------------------ | --------------------------------------------------- |
| Conecta dispositivos dentro de una red local Ethernet. | Interconecta redes.                                 |
| Utiliza principalmente direcciones MAC.                | Utiliza direcciones IP para encaminar paquetes.     |
| Permite conectar los PC e impresoras de una oficina.   | Permite conectar la red de la oficina con Internet. |
 
## 2.2 ¿Cómo se conectan los dispositivos de nuestro negocio?

Imaginemos que nuestro cliente dispone de los siguientes equipos:

| Dispositivo                 | Tecnología recomendada | Motivo                                  |
| --------------------------- | ---------------------- | --------------------------------------- |
| Ordenador de administración | Ethernet               | Conexión estable para el puesto fijo    |
| Ordenador de caja           | Ethernet               | Conexión estable para las operaciones   |
| Impresora de red            | Ethernet               | Compartirla entre varios empleados      |
| Portátil del gerente        | Wi-Fi                  | Permite desplazarse por el negocio      |
| Teléfono móvil              | Wi-Fi / 4G / 5G        | Acceso inalámbrico y conectividad móvil |
| Auriculares inalámbricos    | Bluetooth              | Comunicación de corto alcance           |

![[recursos/esquema_red.png]]

>[!question] A107.1 (CE1) Diseña la conectividad de tu negocio
>Identifica los dispositivos que necesitan conectividad y representar gráficamente cómo se conectarían dentro de la empresa asignada.
>
>**Fase 1. Recupera el briefing del cliente**. Completa una tabla similar a esta:
>
> |Dispositivo|Cantidad|Tipo de conexión|
> |---|---|---|
> |Ordenadores de escritorio|2|Ethernet|
> |Impresora de red|1|Ethernet|
> |Portátil|1|Wi-Fi|
> |Smartphones|2|Wi-Fi / 4G/5G|
> 
>Adapta la tabla a las necesidades de tu cliente.
>
>**Fase 2. Diseña el esquema de conectividad**
>
>Utiliza una herramienta de diagramas, como [diagrams.net](https://app.diagrams.net/?utm_source=chatgpt.com), para representar cómo conectarías todos los dispositivos.
>
>Tu esquema debe incluir:
>- Conexión a Internet y router.
>- Switch, si necesitas conectar varios dispositivos por Ethernet.
>- Ordenadores e impresora.
>- Punto de acceso Wi-Fi, integrado en el router o independiente.
>- Dispositivos móviles y portátiles.
>- Leyenda en donde se indique las características de la simbología para el cable Ethernet y conexión inalámbrica.
> **Entrega**
>Esta actividad consta de varias partes. Guarda el esquema en local para poder completar las siguientes actividades. Posteriormente deberá ser incluido en un archivo con el nombre `P1_Esquema_Conectividad.docx` en la carpeta `03_Redes` de DigiLab Solutions.

## 2.3 Direcciones MAC

Hasta ahora hemos visto que un **switch** permite conectar los ordenadores, impresoras y otros equipos de una red local Ethernet. Pero ¿cómo sabe el switch por qué puerto debe enviar la información para que llegue al destinatario correcto?

Para responder, necesitamos conocer las **direcciones MAC**.

Una **dirección MAC** (_Media Access Control_) es un identificador que utiliza una interfaz de red para comunicarse dentro de una red local, como Ethernet o Wi-Fi. En una comunicación Ethernet, las tramas incluyen una **MAC de origen** y una **MAC de destino**.

Por tanto, **cada interfaz que envía y recibe tramas Ethernet como equipo de origen o destino necesita utilizar una dirección MAC**. Un ordenador con tarjeta Ethernet y Wi-Fi puede tener **dos direcciones MAC distintas**, una por cada interfaz.

> [!info] ¿Cómo es una MAC?  
> Las direcciones MAC habituales de Ethernet están formadas por **48 bits = 6 bytes**, representados mediante **12 dígitos hexadecimales** (del `0` al `9` y de la `A` a la `F`).
> 
> Por ejemplo: `0C:1A:2B:3C:4D:5E`
> 
> `0C` · `1A` · `2B` · `3C` · `4D` · `5E` → **6 grupos de 2 dígitos hexadecimales**.

**¿Por qué se dice que las MAC son únicas?** Las direcciones MAC **asignadas universalmente por los fabricantes** se administran para que sean únicas a escala mundial. Tradicionalmente, una parte identifica a la organización fabricante y otra parte se asigna a la interfaz concreta. **Sin embargo, esta unicidad no es una garantía absoluta**: una dirección MAC puede modificarse por software, ser administrada localmente o generarse aleatoriamente, como ocurre en algunos móviles para proteger la privacidad.

> [!tip] No confundas MAC con IP
> 
> - **MAC:** identifica una interfaz en las comunicaciones de una red local Ethernet o Wi-Fi. El switch Ethernet utiliza las MAC para decidir por qué puerto enviar las tramas.
> - **IP:** es una dirección lógica que permite identificar y localizar interfaces y enviar paquetes entre redes. Los routers utilizan direcciones IP para encaminar esos paquetes.
> 
> Un mismo ordenador puede tener, al mismo tiempo, una dirección MAC y una dirección IP.

>[!question] Consulta la dirección MAC de tu equipo
> Abre el terminal y ejecuta `ip link`
> 1. ¿Cuál es tu dirección MAC? 
> 2. ¿Cuántos bytes y cuántos bits representan?
> 3. ¿Qué diferencia hay entre una dirección MAC y una dirección IP?
> 4. Si un ordenador tiene conexión Ethernet y Wi-Fi, ¿puede tener más de una MAC?
> 5. ¿Por qué necesita un switch consultar las MAC de destino?

# 3. Direccionamiento y servicios de red

>[!question] ¿Cómo funciona Internet?
> Internet es una red mundial formado por numerosas redes informáticas interconectadas. Estas redes pertenecen a empresas, universidades, administraciones públicas y proveedores de servicios. 
> Visualiza el siguiente video [¿Cómo funciona Internet](https://www.youtube.com/watch?v=rw41W8crZ_Y) y responde a las siguientes preguntas:
> 1. ¿Cómo se denomina la dirección única que identifica a cada dispositivo conectado a Internet? ¿Cuál es su estructura básica?
> 2. ¿Qué es un servidor DNS y cuál es su funcionamiento en la navegación por Internet?
> 3. Ejecuta el comando `ipconfig` (en Windows) o `ifconfig` (en Linux/Mac) en tu terminal y anota la dirección IP asignada a tu dispositivo. ¿Comparala con la dirección IP de tus compañeros de clase. ¿Son iguales o diferentes? ¿En qué se diferencian?

**Recurso adicional:** [The Internet: IP and DNS](https://www.youtube.com/watch?v=5o8CwafCxnU)

## 3.1 Direcciones IP

La dirección IP es el identificador de cada equipo/dispositivo dentro de un conjunto de redes (Internet). Cada dispositivo conectado a Internet debe tener una dirección IP asignada.

Las **direcciones IP están formadas por 4 bytes (32 bits)**. Se suelen representar de la forma `a.b.c.d` donde cada una de estas letras representa un byte (8 bits) y su valor puede ir de `0` a `255`. ()

>[!question] Clases de direcciones IP
>Las direcciones IP se clasifican en **clases A, B, C, D y E**, según el rango de direcciones que abarcan. **Las clases A, B y C son las utilizadas para direccionar redes privadas y públicas**.
>
>Para identificar a qué clase pertenece una IP, nos debemos fijar en que los primeros bits del primer byte.
>![[recursos/clasesIP.png]]
>
>Recurso: [IP Decimal a binario](https://www.youtube.com/watch?v=-AsYSB8QOEQ&list=PLKwGLCp8O0jHi26RByHWd0-JOapWk-aH0)
>
>1. **Identifica la clase a la que pertenecen las siguientes direcciones IP:**
 >   a. 12.168.14.255  
 >   b. 80.58.12.68  
 >   c. 172.67.14.92  
 >   d. 200.255.192.64  
 >   e. 190.72.90.0
>    
>2. **Completa la siguiente tabla indicando el rango de direcciones IP disponibles para cada una de las clases A, B y C:**
>
> | Clase   | Desde | Hasta |
>| ------- | ----- | ----- |
>| Clase A |       |       |
>| Clase B |       |       |
>| Clase C |       |       |
>
 
## 3.2 Identificador de red y de equipo

En cada IP tiene codificada la red a la que pertenece el equipo y al propio equipo dentro de esa red. A cada una de estas partes se denomina identificador de red e identificador de equipo (host). 

**La separación entre ambas partes viene dada por la mascara de red**. La máscara de subred es una dirección IP que indica qué parte de la dirección IP corresponde a la red y qué parte corresponde al host.

>[!info] Por cada dirección IP, existen dos partes diferenciadas:
>
>- **Identificador de red**: Permite identificar a la red a la que pertenece el dispositivo.
>- **Identificador de host**: Permite identificar al dispositivo dentro de la red.

La máscara de red se representa de la misma forma que una dirección IP, es decir, con 4 bytes separados por puntos. Los bits de la máscara que están en `1` indican la parte de la dirección IP que corresponde a la red, mientras que los bits en `0` indican la parte que corresponde al host.

Normalmente, podemos encontrarla representada de dos formas:

- **Notación decimal con puntos**: `255.255.255.0` En este caso los primeros 3 bytes están en `1` y el último en `0`, por lo que los primeros 24 bits corresponden a la red y los últimos 8 bits al host.
- **Notación CIDR (Classless Inter-Domain Routing)**: `/24` En este caso, el número indica la cantidad de bits que corresponden a la red. En este caso, los primeros 24 bits corresponden a la red y los últimos 8 bits al host.

**Recurso**: - [Red vs Host](https://www.youtube.com/watch?v=W_dTBb03oJQ&list=PLKwGLCp8O0jHi26RByHWd0-JOapWk-aH0&index=3)

>[!question] Identificador de red e identificador de host
>Dadas las siguientes direcciones IP y sus respectivas máscaras, indica cuál es el identificador de red y cuál es el identificador de host:
> 
> | #   | Dirección IP  | Máscara de Red | Identificador de Red (Net ID) | Identificador de Host (Host ID) |
>| --- | ------------- | -------------- | ----------------------------- | ------------------------------- |
>| 1   | 192.168.1.15  | 255.255.255.0  |                               |                                 |
>| 2   | 10.0.0.42     | 255.0.0.0      |                               |                                 |
>| 3   | 172.16.5.100  | 255.255.0.0    |                               |                                 |
>| 4   | 192.168.100.2 | 255.255.255.0  |                               |                                 |
>| 5   | 8.8.8.8       | 255.0.0.0      |                               |                                 |
>| 6   | 172.31.0.1    | /16            |                               |                                 |
>| 7   | 192.168.0.254 | /24            |                               |                                 |
>| 8   | 10.25.50.75   | /8             |                               |                                 |
>| 9   | 172.20.200.10 | /16            |                               |                                 |
>| 10  | 192.0.2.1     | /24            |                               |                                 |
>

>[!question] Direccionamiento de equipos de red
>Relaciona cada dirección IP con la red a la que pertenece. Habrá direcciones IP que no pertenezcan a ninguna de las redes indicadas, en cuyo caso habrá que obtener el identificador de red correspondiente.
>
>| Columna A: Direcciones IP (Dispositivos) | Columna B: Identificadores de Red |
>| ---------------------------------------- | --------------------------------- |
>| 1. 192.168.1.15 /24                      | A. 10.0.0.0 /8                    |
>| 2. 172.16.50.4 /16                       | B. 192.168.1.0 /24                |
>| 3. 10.1.1.100 /8                         | C. 172.16.0.0/16                  |
>| 4. 192.168.1.200 /16                     | D. 192.168.50.0 /24               |
>| 5. 172.16.1.25 /24                       | E. 172.20.0.0                     |
>| 6. 10.254.254.254 /16                    | F. 10.0.0.0 /16                   |
>| 7. 192.168.1.45 /24                      |                                   |
>| 8. 172.16.100.1 /24                      |                                   |
>| 9. 10.0.0.5 /16                          |                                   |
>| 10. 192.168.2.1 /24                      |                                   |
>

>[!question] Direcciones públicas vs direcciones privadas
>Investiga y responde a las siguientes preguntas ([IP Pública vs Privada: ¡Descubre la Diferencia!](https://youtu.be/42j3i3N2_4U?si=pdZAZXtHgfrwRxIK)):
>
>- ¿Con qué tipos de IPs, publica o privada, utilizan los diferentes servicios de Internet?
>- Por tanto, ¿Cuál es la diferencia entre una dirección IP pública y una dirección IP privada?

## 3.3 Configuración del entorno de red

Para que un equipo/dispositivo pueda conectarse a la red de Internet, no solo vale con una IP y su máscara, necesita también conocer la puerta de enlace y el servidor de nombres.

#### Puerta de enlace

En una red de área local (LAN), la **puerta de enlace predeterminada** es la dirección IP local del dispositivo al que los equipos envían los datos destinados a otras redes, como Internet. En redes domésticas y de pequeñas oficinas (SOHO, _Small Office/Home Office_), ese dispositivo suele ser el router que proporciona el proveedor de servicios de Internet (ISP, _Internet Service Provider_).

El router tiene una dirección IP en cada una de sus dos interfaces principales:

- **Interfaz LAN (red local).** Su dirección IP pertenece a nuestra red y se puede configurar en el router. Por ejemplo, si la IP local del router es `192.168.1.1`, esa será la puerta de enlace que utilizarán los equipos de la red.
- **Interfaz WAN (conexión con el proveedor).** Su dirección IP la asigna el proveedor y permite al router comunicarse con la red de este para acceder a Internet.

![[recursos/Diagrama de red de oficina.png]]
#### NAT (*Network Address Translation*)

Las **direcciones IP privadas** pueden reutilizarse en distintas redes locales. Por ejemplo, un ordenador de casa y otro del instituto pueden tener la misma dirección IPv4, `192.168.1.20`, porque cada dirección identifica al equipo dentro de su propia red.

Como las direcciones privadas no se enrutan por Internet, el router realiza una **traducción de direcciones de red (NAT)**. En una red SOHO típica, cuando un equipo envía una petición a un servidor de Internet, el router sustituye la **dirección IP privada de origen** por su **dirección IP pública**. Así, el servidor envía la respuesta a la dirección pública del router.

Para que **varios equipos puedan compartir una misma IP pública**, el router utiliza números denominados puerto para identificar cada comunicación y guarda la correspondencia de cada conexión en una tabla. Cuando llega una respuesta, consulta esa tabla y la reenvía al equipo que inició la comunicación.
#### DNS (*Domain Name Server*)

Cuando escribimos `www.ua.es` en el navegador para visitar la web de la Universidad de Alicante, utilizamos un **nombre de dominio**. Este nombre está formado por varias partes, llamadas _etiquetas_, separadas por puntos. El **sistema de nombres de dominio** (DNS, _Domain Name System_) permite al equipo obtener la dirección IP que necesita para conectarse al servidor web. 

En una red doméstica, lo habitual es utilizar los servidores DNS del proveedor de Internet. También podemos configurar un **servicio DNS público y gratuito**, como Google Public DNS, cuyas direcciones IPv4 son `8.8.8.8` y `8.8.4.4`.

>[!question] A107.2 (CE1) Direccionamiento de equipos
>1. Configura únicamente los **equipos conectados por cable** en el esquema de red que diseñaste en la actividad A107.1. Asigna a cada uno una **dirección IP distinta** dentro de la red `192.168.X.0/24`, con la **máscara de red** correspondiente, **puerta de enlace** y **DNS**. Sustituye `X` por el número del ordenador del aula que estás utilizando y emplea ese mismo valor en todo el esquema.
>2. Configura la **IP LAN del router ISP**.
>3. Añade la etiqueta `NAT` junto al dispositivo del esquema que realiza la **traducción de direcciones de red**.

### 3.1 DHCP (_Dynamic Host Configuration Protocol_)

Cuando un portátil pasa de la red wifi de casa a la del instituto, puede necesitar una dirección IP, una máscara de subred y una puerta de enlace distintas. El **protocolo de configuración dinámica de equipos (DHCP)** permite obtener estos datos automáticamente, sin tener que introducirlos a mano cada vez que el dispositivo cambia de red.

En este proceso intervienen un **cliente DHCP** y un **servidor DHCP**. Al conectarse a la red, el cliente solicita una configuración. El servidor le asigna una dirección IP durante un tiempo determinado y le proporciona otros datos, como la máscara de subred, la puerta de enlace predeterminada y las direcciones de los servidores DNS.

En una red doméstica o de pequeña oficina (SOHO), el **router** que suministra el proveedor de Internet suele actuar como servidor DHCP. Un punto de acceso wifi que se limita a conectar los dispositivos inalámbricos a la red local permite que estos utilicen el servidor DHCP del router.

| Parámetro del servidor DHCP            | ¿Para qué sirve?                                                                                                                                                                                                                                                                                                                     |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Dirección IP inicial**               | Indica la primera dirección del rango que el servidor puede asignar.                                                                                                                                                                                                                                                                 |
| **Número de direcciones**              | Determina el tamaño del rango. Por ejemplo, si la dirección inicial es `192.168.1.100` y se habilitan 50 direcciones, el rango va de `192.168.1.100` a `192.168.1.149`, ambas incluidas. Algunos routers permiten indicar directamente la dirección final. En algunos casos, este parámetro se especifica por la dirección IP final. |
| **Tiempo de concesión** (_lease time_) | Indica durante cuánto tiempo puede utilizar el cliente la dirección IP asignada. El cliente suele solicitar la renovación antes de que venza la concesión.                                                                                                                                                                           |
| **Reservas por dirección MAC**         | Permiten que un dispositivo concreto, como una impresora, reciba siempre la misma dirección IP mediante DHCP.                                                                                                                                                                                                                        |

Para evitar **conflictos de direcciones IP**, las direcciones configuradas manualmente en los equipos deben quedar fuera del rango de asignación dinámica o excluirse de él en el servidor DHCP. Por ejemplo, si el router reparte direcciones entre `192.168.1.100` y `192.168.1.149`, se puede configurar una impresora con `192.168.1.20`, siempre que esa dirección pertenezca a la misma subred y esté libre.

>[!question] A107.3 Configuración servidor DHCP
>1. En el esquema de red de la actividad A107.2, añade la etiqueta `DHCP` debajo de cada dispositivo que obtenga su configuración de red automáticamente.
>2. Identifica en el esquema el dispositivo que actúa como servidor DHCP. Escribe debajo del dispositivo **Servidor DHCP**. Configura el servicio y anota los valores de estos parámetros:
   > 	- **Dirección IP inicial** del rango de asignación.
   > 	- **Número de direcciones IP** que puede asignar el servidor.
   > 	- **Tiempo de concesión** (_lease time_), con su unidad.
   > 	- **Puerta de enlace.**
   > 	- **DNS**
   > 	- **Reservas por dirección MAC**, si las hay. Para cada reserva, indica el dispositivo, su dirección MAC y la dirección IP reservada.
>

# 4. Router suministrado por el ISP

Los proveedores de servicios de Internet (ISP) suelen proporcionar un enrutador que se conecta a la red del cliente para permitir el acceso a Internet. Este elemento incluye en un único dispositivo las funciones de enrutamiento entre la red local e Internet, las funciones de conmutación (switch) por cable (_eth_) para conectar los dispositivos cableados a la red local, y las funciones de punto de acceso inalámbrico para conectar los dispositivos inalámbricos a la red local.

![[recursos/routerISP.png]]

La **ONT (Optical Network Terminal)**, o terminal de red óptica, es el dispositivo encargado de convertir las señales ópticas que circulan por el cable de fibra óptica en señales eléctricas que pueden ser utilizadas por el router a través de una conexión Ethernet, y viceversa.

Es interesante destacar que lo que habitualmente denominamos _router_ doméstico (SOHO) es, en realidad, un dispositivo que integra las funcionalidades de varios equipos de comunicaciones:

|Componente|Función|
|---|---|
|**ONT**|Convierte las señales ópticas en eléctricas y viceversa.|
|**Router**|Interconecta redes diferentes.|
|**Switch**|Interconecta dispositivos de la red local mediante Ethernet.|
|**Punto de acceso WiFi**|Permite la conexión inalámbrica a la red local.|

Además, suele incorporar servicios como DHCP, retransmisión DNS, NAT y cortafuegos.

>[!question] A107.4 Configuración del router ISP
> 1. Crea el archivo `P1_Esquema_Conectividad.docx` en la carpeta `03_Redes` de DigiLab Solutions. El contenido del documento deberá se organizará con las siguientes secciones (formato título):
> 	- 1.Diagrama lógico de red.
> 	- 2.Configuración de red del equipo PC1.
> 	- 3.Configuración de red del portátil.
> 	- 4.Configuración de red del Router ISP.
> 	- 5.Configuración del servicio DHCP.
> 	- 6.Configuración de la red inalámbrica.
> 2. Inserta debajo del título 1. Diagrama lógico de red, el esquema realizado en las actividades 107.1, 107.2 y 107.3
> 3. En el apartado de Configuración de red del equipo PC1, inserta una captura con la configuración estática **correspondiente a tu esquema**. Haz uso de esta [[recursos/simuladorREDETH/ipv4.html|web]]
> 4. En el apartado de configuración de la red portátil, haz lo correspondiente utilizando nuevamente la web anterior.
> 5. Para la configuración del router accede al simulador del [TP-Link XC220-G3v](https://emulator.tp-link.com/Emulator_0515/index.htm)
> 	- **IP LAN del router** (apartado 4 del documento). Configura la IP y máscara.
> 	- **Servicio DHCP** (apartado 5 del documento). Configura la ip inicial y final del intervalo. Tiempo de concesión, puerta de enlace y DNSs.
>
> **OJO: Los datos de configuración deben coincidir con los indicados en el esquema**

# 5. Infraestructura de una red inalámbrica

Una **WLAN (Wireless Local Area Network)** es una red de área local inalámbrica en la que los dispositivos se comunican mediante ondas electromagnéticas, en lugar de utilizar cables de red.

El dispositivo de interconexión que permite conectar dispositivos inalámbricos a una red local se denomina **punto de acceso inalámbrico (Access Point o AP)**. Habitualmente, el punto de acceso se conecta mediante un cable Ethernet a un switch de la red local y se comunica con los dispositivos inalámbricos mediante ondas de radio.

>[!info] Redes SOHO y router ISP
>Como ya hemos visto, en redes domésticas y pequeñas oficinas (SOHO), el router que nos proporciona nuestro proveedor de Internet (ISP) suele incorporar uno o varios módulos de radio que realizan las funciones de punto de acceso inalámbrico.
>
>Por tanto, no es necesario disponer de un punto de acceso independiente si el propio router proporciona suficiente cobertura inalámbrica.

### 5.1.1 Otras características físicas de los AP
**Interfaz Ethernet.** Velocidad de conexión del punto de acceso con la red cableada: 100 Mbps, 1 Gbps, 2,5 Gbps, etc. Puede convertirse en un cuello de botella.
![[recursos/PA_ethernet.png|300]]
**PoE (Power over Ethernet).** Permite alimentar eléctricamente un dispositivo utilizando el mismo cable Ethernet por el que se transmiten los datos.

![[recursos/PA_poe.png|300]]

**Tipo de instalación.** Interior, exterior, montaje en techo, montaje en pared y resistencia a condiciones ambientales.

**Antenas**. Número de antenas, internas o externas.

### 5.1.2  Identificación de las redes inalámbricas: SSID, ESSID y BSSID
Cuando queremos conectarnos a una red inalámbrica, nuestro dispositivo realiza una búsqueda de las redes Wi-Fi disponibles en su entorno.

Los puntos de acceso anuncian periódicamente información sobre las redes inalámbricas que proporcionan, permitiendo que otros dispositivos puedan detectarlas.

**SSID (Service Set Identifier)**
El **SSID** es el nombre que identifica una red inalámbrica. Es el nombre que visualizamos cuando buscamos las redes Wi-Fi disponibles desde un ordenador, teléfono móvil o tablet.

**El SSID puede tener una longitud máxima de 32 caracteres.**

Por ejemplo:
- `DigiLab_Oficina`
- `DigiLab_Invitados`
- `DigiLab_Almacen`

>[!info] Diferentes SSID con un mismo PA
>Un mismo punto de acceso puede proporcionar varias redes inalámbricas, cada una de ellas identificada mediante un SSID diferente.

**ESSID (Extended Service Set Identifier)**
Cuando necesitamos proporcionar cobertura inalámbrica en instalaciones de gran tamaño, podemos utilizar varios puntos de acceso que forman parte de una misma red inalámbrica.

Estos puntos de acceso pueden configurarse con el mismo SSID y los mismos parámetros de seguridad, permitiendo que los usuarios se desplacen por las instalaciones sin tener que seleccionar manualmente otra red.

En este contexto, se utiliza el término **ESSID** para hacer referencia al nombre común de la red inalámbrica proporcionada por varios puntos de acceso que forman un conjunto de servicios extendido (ESS).

>[!info]
>En la práctica, los términos SSID y ESSID suelen utilizarse indistintamente. No son dos parámetros de configuración diferentes.

**BSSID (Basic Service Set Identifier)**
El **BSSID** es un identificador de **48 bits** que permite identificar de forma individual cada conjunto básico de servicios inalámbricos (BSS).

En una red Wi-Fi con infraestructura, tiene formato de dirección MAC y está asociado a una interfaz inalámbrica física o virtual de un punto de acceso.

A diferencia del SSID, que puede ser compartido por varios puntos de acceso, cada BSS dispone normalmente de su propio BSSID.
![[recursos/essid.png]]

**Roaming inalámbrico**
El **roaming** es el proceso mediante el cual un dispositivo inalámbrico cambia su conexión de un punto de acceso a otro perteneciente a la misma infraestructura inalámbrica.

Por ejemplo, cuando un empleado se desplaza desde la recepción hasta el almacén, su teléfono móvil puede cambiar de punto de acceso en función de las condiciones de la señal.

Durante este proceso:
- El SSID permanece constante.
- El BSSID cambia al conectarnos a otro BSS.
- La dirección IP puede mantenerse si los puntos de acceso pertenecen a la misma red IP.
- No es necesario introducir nuevamente la contraseña si la configuración es compatible.

**Un punto de acceso con varios BSSID**
También puede darse la situación inversa: que un único punto de acceso físico proporcione varios BSSID.

Por ejemplo, un router que proporciona conectividad en las bandas de 2,4 GHz y 5 GHz, utilizando el mismo SSID.

![[recursos/multiplesBSSID.png|450]]

Otra de las aplicaciones más habituales de esta funcionalidad es la creación de una **red de invitados**, cuya finalidad es proporcionar acceso a Internet a visitantes o clientes sin permitirles acceder a los recursos privados de la empresa.

![[recursos/redInvitados.png|450]]
## 5.2 Cobertura y rendimiento de las comunicaciones
A diferencia de las redes cableadas, en las comunicaciones inalámbricas las condiciones de transmisión pueden variar considerablemente dependiendo de la ubicación de los dispositivos, la distancia al punto de acceso y los obstáculos existentes.

Para valorar la calidad de una conexión inalámbrica debemos conocer los siguientes conceptos:
- Intensidad de la señal recibida.
- Atenuación de la señal.
- Cobertura inalámbrica.
- Velocidad de transmisión.

>[!warning] ¿Una mayor intensidad de señal implica siempre una mayor velocidad de conexión?
>No necesariamente. Podemos recibir una señal muy intensa de un punto de acceso y, sin embargo, tener una conexión lenta debido a la congestión del canal, las interferencias o las limitaciones de acceso a Internet.

### 5.2.2 Atenuación de la señal
La **atenuación** es la pérdida de potencia que experimenta una señal durante su propagación desde el dispositivo emisor hasta el dispositivo receptor.

Cuando un punto de acceso emite una señal inalámbrica, esta se propaga por el entorno. A medida que aumenta la distancia recorrida o la señal atraviesa diferentes obstáculos, la potencia recibida generalmente disminuye.

La cobertura de un punto de acceso no es uniforme ni ilimitada, sino que depende de diferentes factores.

**Distancia al punto de acceso**
A medida que aumenta la distancia entre el punto de acceso y el dispositivo inalámbrico, generalmente disminuye la potencia de la señal recibida.

**Obstáculos y materiales**
Cuando una señal inalámbrica atraviesa un obstáculo, parte de su energía puede ser absorbida o reflejada.
La atenuación provocada por un obstáculo depende fundamentalmente del material del que está construido, de su grosor y de la frecuencia de la señal.

![[recursos/atenuacion.png|400]]

**Banda de frecuencia utilizada**
Las señales de mayor frecuencia suelen experimentar una mayor pérdida de potencia durante su propagación. Por este motivo, la banda de 2,4 GHz suele proporcionar una mayor cobertura que las bandas de 5 GHz y 6 GHz.

**Ruido e interferencias**
En el entorno pueden existir otras señales electromagnéticas que dificulten la interpretación de la información recibida.

Para valorar esta situación se utiliza un parámetro denominado **SNR (Signal-to-Noise Ratio)** o relación señal-ruido.

El SNR indica la diferencia entre la potencia de la señal recibida y la potencia del ruido de fondo. Se expresa en dB.
### 5.2.3 Bandas de frecuencia
Las comunicaciones inalámbricas utilizan ondas electromagnéticas para transmitir información entre los dispositivos.

Una de las características de estas ondas es su **frecuencia**, que indica el número de oscilaciones que realiza una onda en un segundo. **Se mide en hercios (Hz)**.

En las comunicaciones Wi-Fi se utilizan frecuencias del orden de los gigahercios (GHz). Un gigahercio equivale a mil millones de hercios.

Las redes Wi-Fi utilizan principalmente tres bandas de frecuencia.

**Banda de 2,4 GHz**
- Es una banda ampliamente utilizada, no solo por dispositivos Wi-Fi, sino también por otros dispositivos que utilizan comunicaciones inalámbricas, como Bluetooth.
- Sus principales características son un **mayor alcance**, **mayor capacidad para atravesar obstáculos** y una **mayor probabilidad de sufrir interferencias** debido a la cantidad de dispositivos que la utilizan.

**Banda de 5 GHz**
- Permite **alcanzar mayores velocidades de transmisión** en muchas configuraciones y dispone de más canales que la banda de 2,4 GHz.
- Sin embargo, generalmente presenta un **menor alcance y una mayor dificultad para atravesar paredes y otros obstáculos**.

**Banda de 6 GHz**
- Proporciona espectro adicional para las comunicaciones Wi-Fi, lo que permite disponer de más canales y reducir la congestión.
- Requiere que tanto el punto de acceso como el dispositivo inalámbrico sean compatibles con esta banda.

| Característica            | 2,4 GHz  | 5 GHz | 6 GHz             |
| ------------------------- | -------- | ----- | ----------------- |
| Alcance habitual          | Alto     | Medio | Menor             |
| Penetración de obstáculos | Buena    | Media | Menor             |
| Velocidad potencial       | Menor    | Alta  | Alta              |
| Congestión habitual       | Alta     | Menor | Generalmente baja |
| Compatibilidad            | Muy alta | Alta  | Más limitada      |
## 5.3 Seguridad de las comunicaciones inalámbricas
A diferencia de las redes cableadas, en las que generalmente necesitamos acceder físicamente a la infraestructura de red, las señales de una red inalámbrica pueden propagarse fuera de las instalaciones.

Por ejemplo, una persona situada en la calle podría detectar la red Wi-Fi de una empresa e intentar conectarse a ella.

Por este motivo, los puntos de acceso inalámbricos incorporan mecanismos de seguridad que permiten controlar el acceso a la red y proteger la información transmitida.

### 5.3.1 Autenticación y cifrado
En la seguridad de las comunicaciones inalámbricas debemos diferenciar dos conceptos:

- **Autenticación:** permite verificar que un dispositivo o usuario está autorizado para acceder a la red inalámbrica. En redes domésticas y pequeñas empresas se realiza habitualmente mediante una contraseña compartida.
- **Cifrado:** permite proteger la información transmitida, transformándola de manera que no pueda ser interpretada por personas no autorizadas.

### 5.3.2 Protocolos de seguridad Wi-Fi
A lo largo del tiempo se han desarrollado diferentes protocolos para proteger las comunicaciones inalámbricas.

Cuando accedemos al panel de configuración de un punto de acceso, podemos encontrar las siguientes opciones de seguridad:

|Protocolo|Descripción|Seguridad|
|---|---|---|
|Open|Red abierta, sin contraseña ni cifrado convencional.|Insegura|
|WEP|Primer protocolo de seguridad Wi-Fi.|Obsoleto|
|WPA|Sustituto inicial de WEP.|Obsoleto|
|WPA2|Protocolo ampliamente utilizado.|Seguro utilizando AES y una contraseña robusta|
|WPA3|Evolución de WPA2 que incorpora mejoras de seguridad.|Recomendado|

Los protocolos WPA2 y WPA3 disponen de dos modalidades de funcionamiento:
- **Personal:** utiliza una contraseña compartida por los usuarios de la red. Es la modalidad habitual en viviendas y pequeñas empresas.
- **Enterprise:** utiliza un sistema de autenticación individualizado para cada usuario. Es habitual en grandes empresas y centros educativos.

>[!warning] Configuración de seguridad WiFi en redes SOHO
>Para la configuración de redes domésticas y pequeñas oficinas utilizaremos preferentemente **WPA3-Personal** o, si existen problemas de compatibilidad, **WPA2-Personal con cifrado AES**.

En el panel de administración de un punto de acceso encontraremos habitualmente un apartado denominado _Wireless Security_, donde podremos configurar los parámetros de seguridad de la red inalámbrica.

**WPS (Wi-Fi Protected Setup)**
WPS es una funcionalidad que facilita la conexión de dispositivos a una red inalámbrica sin necesidad de introducir manualmente la contraseña.

Generalmente, se realiza mediante la pulsación de un botón del punto de acceso o mediante un código PIN.

Debido a los problemas de seguridad asociados a algunos métodos de WPS, especialmente los basados en PIN, es recomendable mantener esta funcionalidad desactivada.

## 5.4 Estándares y canales de comunicación

### 5.4.1 Estándares Wi-Fi

A lo largo del tiempo, la tecnología Wi-Fi ha ido evolucionando, mejorando la velocidad de transmisión, la eficiencia de las comunicaciones y la capacidad para gestionar múltiples dispositivos conectados simultáneamente.

Estas mejoras se encuentran recogidas en los estándares desarrollados por el IEEE (_Institute of Electrical and Electronics Engineers_), concretamente en la familia de estándares IEEE 802.11.

Para facilitar su identificación comercial, se utilizan denominaciones como Wi-Fi 5, Wi-Fi 6 o Wi-Fi 7.

| Denominación | Estándar IEEE | Bandas de frecuencia   |                                              |
| ------------ | ------------- | ---------------------- | -------------------------------------------- |
| Wi-Fi 4      | 802.11n       | 2,4 y 5 GHz            | Generalización de las redes de doble banda   |
| Wi-Fi 5      | 802.11ac      | 5 GHz                  | Mayor velocidad de transmisión en 5 GHz.     |
| Wi-Fi 6      | 802.11ax      | 2,4 y 5 GHz            | Mayor eficiencia con múltiples dispositivos. |
| Wi-Fi 6E     | 802.11ax      | Amplía Wi-Fi 6 a 6 GHz | Incorporación de 6 GHz en Wi-Fi 6E.          |
| Wi-Fi 7      | 802.11be      | 2,4, 5 y 6 GHz         | Incorporación de 6 GHz en Wi-Fi 6E.          |
Para aprovechar las ventajas de un determinado estándar, tanto el punto de acceso como el adaptador inalámbrico deben ser compatibles con él.

Por ejemplo, si disponemos de un router Wi-Fi 7 y un ordenador portátil Wi-Fi 5, la comunicación podrá establecerse utilizando un estándar compatible con ambos, pero no se podrán aprovechar todas las ventajas de Wi-Fi 7.

>[!info] Recurso
>En el siguiente [enlace](https://www.netspotapp.com/es/blog/wifi-standards/#IEEE_802_11_y_The_Standards_Body) puedes encontrar una tabla comparativa de los principales estándares de redes inalámbricas, incluyendo sus características técnicas, velocidades máximas de transmisión de datos y frecuencias de operación

### 5.4.1 Canales de comunicación
Dentro de cada banda de frecuencia existen diferentes **canales de comunicación**.
Un canal es una porción de la banda de frecuencia que utiliza un punto de acceso para comunicarse con los dispositivos inalámbricos.
Podemos utilizar como símil una carretera con varios carriles. Todos los vehículos circulan por la misma carretera, pero distribuirlos entre diferentes carriles permite organizar mejor el tráfico.
En la banda de 2,4 GHz, en España se pueden utilizar habitualmente 13 canales.
Sin embargo, estos canales no son completamente independientes, ya que las frecuencias utilizadas por algunos de ellos se solapan.

![[recursos/canales wifi.png]]

El ancho de banda de las **redes WiFi de 5GHz** es mucho más amplio que el de las de 2,4GHz, lo que permite tener hasta 24 canales que no se solapan entre sí.

Otra característica de las redes wifi de 5GHz, es la posibilidad de **combinar canales en 40, 80 y 160MHz**, lo que permite aumentar la velocidad de transmisión de datos, aunque a costa de reducir el alcance de la señal.
### 5.4.2 Intensidad de la señal
Cuando un punto de acceso transmite una señal inalámbrica, los dispositivos que se encuentran dentro de su cobertura reciben dicha señal con mayor o menor intensidad.

El **RSSI (Received Signal Strength Indicator)** es un indicador de la intensidad de la señal recibida por un dispositivo inalámbrico.

La intensidad de la señal recibida suele expresarse en **dBm (decibelios referidos a un milivatio)**.

En las comunicaciones Wi-Fi, los valores de intensidad de señal que recibimos habitualmente son negativos.

Debemos tener en cuenta que cuanto más próximo a cero sea el valor, mayor será la potencia de la señal recibida.

![[recursos/intensidadseñal.png]]

Una señal inferior a −80 dBm puede resultar insuficiente para mantener una conexión estable, mientras que una señal próxima a −50 dBm suele proporcionar buenas condiciones de comunicación.
### 5.4.2 Interferencias y congestión
Cuando varios puntos de acceso cercanos utilizan el mismo canal, deben compartir el medio de comunicación. Si utilizan canales parcialmente solapados, también pueden producirse interferencias.

Esta situación puede provocar una disminución de la velocidad de transmisión, un aumento del tiempo de respuesta e incluso interrupciones en la comunicación.

![[recursos/wifianalyzer.png|350]]

### 5.4.3 Selección y configuración del canal
Los puntos de acceso permiten configurar el canal de comunicación de dos formas:
- **Automática (Auto):** el punto de acceso selecciona el canal en función de las condiciones del entorno. 
- **Manual:** el administrador selecciona un canal concreto, normalmente después de realizar un análisis del entorno inalámbrico.
![[../../../Pasted image 20261209165555.png]]

>[!question] A107.5 Configuración de la red inalámbrica
>Utilizando el siguiente enlace [TP-Link XC220-G3v](https://emulator.tp-link.com/Emulator_0515/index.htm). Realiza las siguientes acciones y aporta capturas de forma ordenada, de cada una de las siguientes cuestiones, en el documento 'P1_Esquema_Conectividad.docx'
>1. Configura dos redes inalámbricas para tu empresa. Una en el ancho de banda de 2.4Ghz y otra en el de 5GHz. El nombre del SSID deberá ser `NOMBRE_EMPRESA2.4` y `NOMBRE_EMPRESA5`. Las redes deberán estar configuradas en el estándar 802.11n y 802.11ac respectivamente, y con una configuración de seguridad robusta. La selección del canal se realizará de forma automática y con un ancho de 20MHz(2,4GHz) y Auto(5GHz).
>   **OJO: Desactiva el slider de `Dirección de banda`**
>2. Crea una segunda red inalámbrica para invitados con el SSID `NOMBRE EMPRESA GUEST`. Con la misma configuración de seguridad que la principal.
>3. Verifica la desactivación de `WPS`

