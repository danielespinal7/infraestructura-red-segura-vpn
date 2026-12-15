# infraestructura-red-segura-vpn

Proyecto de ASIR
Daniel Espinal Parajón

1. Descripción del proyecto

Este proyecto consiste en diseñar e implementar una infraestructura de red segura para una pequeña empresa, utilizando máquinas virtuales y herramientas de administración de sistemas. La infraestructura permitirá establecer conexiones remotas seguras mediante una VPN, proteger los servicios internos mediante un cortafuegos y controlar el estado de los servidores mediante un sistema centralizado de monitorización.

2. Justificación

Las empresas necesitan proteger sus redes y permitir que sus trabajadores accedan a los recursos internos de forma segura desde ubicaciones externas.
Este proyecto pretende dar respuesta a esa necesidad mediante tecnologías de código abierto que permitan mejorar la seguridad, controlar los accesos y detectar posibles incidencias.

3. Objetivos

- Diseñar una infraestructura de red virtualizada.
- Configurar una VPN mediante OpenVPN y certificados digitales.
- Separar la red externa de la red interna.
- Implementar reglas de seguridad mediante UFW.
- Proteger el acceso SSH utilizando Fail2ban.
- Desplegar un servidor web interno con Apache.
- Instalar y configurar Zabbix para monitorizar los servidores.
- Realizar pruebas de conectividad, seguridad y monitorización.

4. Tecnologías utilizadas

VirtualBox --> Virtualización de los equipos

Ubuntu Server 24.04 --> Sistemas operativos de servidores

Ubuntu Desktop 24.04 --> Cliente remoto

OpenVPN --> Conexiones VPN seguras

Easy-RSA --> Gestión de certificados digitales

UFW --> Configuración del cortafuegos

Fail2ban --> Protección frente a intentos de acceso repetidos

OpenSSH --> Administración remota

Apache --> Servidor web interno

Zabbix --> Monitorización centralizada

MariaDB --> Base de datos de Zabbix

GitHub --> Control y almacenamiento de documentación

5. Funcionalidades principales

- Acceso remoto seguro mediante VPN.
- Autenticación de clientes mediante certificados individuales.
- Protección de los servicios mediante reglas de firewall.
- Bloqueo de intentos de acceso SSH sospechosos.
- Acceso controlado a los recursos de la red interna.
- Monitorización del estado de los servidores y servicios.

6. Arquitectura prevista

El proyecto estará compuesto por cuatro máquinas virtuales:
- Servidor VPN y seguridad: Ubuntu Server, OpenVPN, UFW, Fail2ban y SSH.
- Servidor interno: Ubuntu Server y Apache.
- Servidor de monitorización: Ubuntu Server, Zabbix y MariaDB.
- Cliente remoto: Ubuntu Desktop con cliente OpenVPN.

7. Planificación

- Análisis y planificación.
- Diseño de la arquitectura de red.
- Preparación de las máquinas virtuales.
- Instalación y configuración de VPN y seguridad.
- Despliegue de servicios internos y monitorización.
- Pruebas y validación.
- Documentación y presentación final.

8. Estado actual del proyecto

La fase actual del proyecto es la de planificación y diseño.
Porque ha definido la propuesta, sus objetivos, las tecnologías y la arquitectura inicial.

9. Diseño técnico

<img width="655" height="569" alt="image" src="https://github.com/user-attachments/assets/18b33549-a896-4c3a-9d77-dfd31478f054" />

VM1 - Gateway VPN | Ubuntu Server 24.04 | 2 GB | DHCP / Red Interna: 10.10.10.1 | OpenVPN, UFW, Fail2ban y SSH
VM2 - Servidor web | Ubuntu Server 24.04  |2 GB | IP 10.10.10.10 | Apache
VM3 - Monitorización | Ubuntu Server 24.04 | 3 GB | IP 10.10.10.20 | Zabbix, MariaDB y agente Zabbix
VM4 - Cliente remoto | Ubuntu Desktop 24.04 | 2 GB | DHCP / VPN: 10.8.0.2 | Cliente OpenVPN

Redes virtuales:
Red externa: NAT Network de VirtualBox, con asignación de direcciones mediante DHCP.
Red interna: Internal Network de VirtualBox, con direccionamiento 10.10.10.0/24.
Red VPN: 10.8.0.0/24, utilizada para las conexiones remotas mediante OpenVPN.

La máquina VM1 tendrá dos interfaces de red y actuará como puerta de enlace entre la red externa y la red interna. El cliente remoto VM4 se conectará mediante un túnel VPN para acceder de forma segura a los recursos internos.
(las ips son orientativas y la ram de las maquinas tambien)

10. Enlaces del proyecto

Tablero Jira: https://danielespinalparajon.atlassian.net/jira/software/projects/KAN/boards/1?filter=&groupBy=none&atlOrigin=eyJpIjoiOTEzZDdjNGFhNjg5NDRiYWFmZmFlZmVlNjEzMDg0MzMiLCJwIjoiaiJ9

Página web GitHub Pages: https://danielespinal7.github.io/infraestructura-red-segura-vpn/

Coste presupuestos del proyecto: https://docs.google.com/spreadsheets/d/1ZnAewcCPUSbLg4D5FMgnlEukjYsdJKQrZ6FjN0mI_Wc/edit?usp=sharing
