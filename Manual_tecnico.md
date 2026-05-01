# MANUAL TÉCNICO DE INFRAESTRUCTURA DE RED
**Proyecto 2: Interconexión Nacional de ISPs**

**Elaborado por:** Luis Pablo Manuel García López
**Carné:** 202200129


---

## 1. Introducción y Arquitectura General
El presente documento detalla el diseño, configuración e implementación de una red a escala nacional que interconecta a tres Proveedores de Servicios de Internet (ISP): Telecom Uno, Redes Nacionales y Conexiones Futuras. 

La arquitectura se fundamenta en un núcleo central enrutado mediante el protocolo BGP, el cual permite el intercambio de rutas externas entre los tres dominios. Internamente, cada ISP utiliza un diseño de topología específico (Árbol, Jerárquico y Hub-and-Spoke) y protocolos de enrutamiento dinámico interno (OSPF y EIGRP) para garantizar la convergencia y alta disponibilidad de los servicios.

---

## 2. Inventario y Función de Equipos
La infraestructura está compuesta por equipos operando en diferentes capas del modelo OSI para garantizar escalabilidad:

*   **Switches Multicapa (Cisco Catalyst 3650):** Actúan como los routers fronterizos (Border Routers) del núcleo nacional. Su única función es ejecutar BGP para interconectar los tres ISPs a través de enlaces troncales de fibra óptica.
*   **Routers de Distribución y Hubs (Cisco ISR 2911):** Son los directores de tráfico interno. Procesan OSPF y EIGRP, consolidan las subredes de cada ISP y aplican políticas de seguridad (Listas de Control de Acceso - ACLs) para restringir la comunicación entre departamentos.
*   **Routers de Acceso / Nodos HSRP (Cisco ISR 2911):** Ubicados en la capa inferior, proveen redundancia de pasarela predeterminada (HSRP) y actúan como servidores o *relays* de DHCP para los usuarios finales.
*   **Switches de Capa 2 (Cisco Catalyst 2960):** Encargados de la conectividad de los dispositivos finales. Utilizan el protocolo LACP (EtherChannel) para agrupar múltiples enlaces físicos, duplicando el ancho de banda y ofreciendo tolerancia a fallos a nivel de cableado.
*   **Access Point (Linksys WRT300N):** Funciona como un puente inalámbrico transparente en el departamento de Seguridad, permitiendo la movilidad de los usuarios sin interferir con el enrutamiento principal.

---

## 3. Tablas de Direccionamiento IP (Subnetting)
El direccionamiento se planificó utilizando la técnica VLSM (Variable Length Subnet Mask) partiendo de las direcciones base asignadas según los lineamientos del proyecto.

### 3.1. ISP 1: Telecom Uno (Base: `172.16.19.0/24`)
| Departamento / Zona | Dirección de Red | Máscara de Subred | Default Gateway |
| :--- | :--- | :--- | :--- |
| Administración | 172.16.19.0 | 255.255.255.192 (/26) | 172.16.19.1 |
| Atención al Cliente | 172.16.19.64 | 255.255.255.192 (/26) | 172.16.19.65 |
| Zona DMZ (Servidores) | 172.16.19.128 | 255.255.255.240 (/28) | 172.16.19.129 |

### 3.2. ISP 2: Redes Nacionales (Base: `172.16.29.0/24`)
| Departamento / Zona | Dirección de Red | Máscara de Subred | Default Gateway (HSRP) |
| :--- | :--- | :--- | :--- |
| Ventas | 172.16.29.0 | 255.255.255.192 (/26) | 172.16.29.1 |
| Facturación | 172.16.29.64 | 255.255.255.192 (/26) | 172.16.29.65 |

### 3.3. ISP 3: Conexiones Futuras (Base: `172.16.32.0/24`)
| Departamento / Zona | Dirección de Red | Máscara de Subred | Default Gateway |
| :--- | :--- | :--- | :--- |
| Soporte | 172.16.32.0 | 255.255.255.192 (/26) | 172.16.32.1 |
| Seguridad | 172.16.32.64 | 255.255.255.192 (/26) | 172.16.32.65 |

---

## 4. Cumplimiento de Requisitos Obligatorios (Derecho a Calificación)
A continuación, se detalla la ubicación y demostración técnica de los requerimientos críticos exigidos para la validación del proyecto.

### 4.1. Direccionamiento por medio de DHCP
*   **Requisito:** Todos los dispositivos finales deben obtener direccionamiento IP por medio de DHCP.
*   **Implementación:** Se configuró un **Servidor DHCP Centralizado** ubicado en el router `R9-HSRP1` del ISP Redes Nacionales. Este equipo aloja los "pools" de direcciones IP para todos los departamentos a nivel nacional.
*   **Funcionamiento:** Para que las PCs de los otros ISPs (Telecom Uno y Conexiones Futuras) pudieran alcanzar este servidor, se implementó el comando `ip helper-address 172.16.29.2` en los routers de acceso correspondientes (ej. `R4-Admin`, `R14-SpokeWifi`). Esto convierte las peticiones *broadcast* locales en tráfico *unicast* dirigido directamente al servidor, asegurando que no exista direccionamiento estático en ninguna PC.

### 4.2. Funcionalidad de Servidor DNS y HTTP
*   **Requisito:** Proporcionar direccionamiento DNS para todos los dispositivos y desplegar una página web estática bajo el dominio `www.proyecto2_202200129.com`.
*   **Implementación:** Se instaló el servidor físico (`Server0`) en una Zona DMZ dedicada en Telecom Uno, conectado directamente al puerto `Gig0/2` del router `R5-Atencion`. 
    *   **IP del Servidor (Web y DNS):** `172.16.19.130`.
*   **Funcionamiento:** El servicio HTTP se activó configurando el archivo `index.html` con los datos del estudiante. El servicio DNS se configuró con un registro tipo "A" enlazando el dominio solicitado con la IP local. BGP y OSPF fueron configurados para inyectar la red de la DMZ (`172.16.19.128/28`) hacia el resto del país, permitiendo que cualquier departamento, a pesar de las políticas de seguridad restrictivas, pueda resolver el dominio y cargar la página.

### 4.3. Redundancia Funcional con HSRP
*   **Requisito:** Demostrar al menos una sección funcional con HSRP (Redundancia de Capa 3).
*   **Implementación:** Se configuró un clúster de alta disponibilidad en el ISP Redes Nacionales entre los routers `R9-HSRP1` (Activo) y `R10-HSRP2` (Standby) para los departamentos críticos de Ventas y Facturación.
*   **Funcionamiento:** Se crearon interfaces virtuales (VIP). Para Ventas, la IP virtual es `172.16.29.1` y para Facturación es `172.16.29.65`. Si el router `R9` sufre una caída de energía o desconexión de cable, `R10` detecta la pérdida de los paquetes "Hello" y asume el control del tráfico en cuestión de segundos, garantizando que el motor comercial del país no se detenga.

---

## 5. Políticas de Seguridad (ACLs)
Se implementaron Listas de Control de Acceso (ACL Extendidas) para cumplir con las reglas estrictas de comunicación bidireccional. 

*   **Aislamiento Comercial (`ACL_VENTAS`, `ACL_FACTURACION`, `ACL_ATENCION`):** Se configuraron permisos explícitos para permitir el tráfico web (`host 172.16.19.130` y `172.16.19.129`) y permitir la comunicación exclusiva entre Ventas, Facturación y Atención al Cliente. Al final de la lista, un bloque `deny ip` filtra el tráfico hacia el resto de las redes corporativas, seguido de un `permit ip any any` para permitir la salida hacia internet/otros servicios no clasificados.
*   **Escudo Inmune de Seguridad (`ESCUDO_SEGURIDAD`):** Se aplicó una regla en la interfaz de entrada del router `R14-SpokeWifi` que bloquea los paquetes `icmp echo` entrantes (`deny icmp any 172.16.32.64 0.0.0.63 echo`). Esto permite que el personal de Seguridad inicie sesiones hacia cualquier departamento, pero rechaza automáticamente cualquier intento de "ping" originado desde el exterior, volviéndolos invisibles en la red.