# infraestructura-red-segura-vpn

Proyecto de ASIR – Curso 2026/202
Daniel Espinal Parajón

1. Descripción del proyecto

Este proyecto consiste en diseñar e implementar una infraestructura de red segura para una pequeña empresa, utilizando máquinas virtuales y herramientas de administración de sistemas. La infraestructura permitirá establecer conexiones remotas seguras mediante una VPN, proteger los servicios internos mediante un cortafuegos y controlar el estado de los servidores mediante un sistema centralizado de monitorización.

2. Objetivos

- Diseñar una infraestructura de red virtualizada.
- Configurar una VPN mediante OpenVPN y certificados digitales.
- Separar la red externa de la red interna.
- Implementar reglas de seguridad mediante UFW.
- Proteger el acceso SSH utilizando Fail2ban.
- Desplegar un servidor web interno con Apache.
- Instalar y configurar Zabbix para monitorizar los servidores.
- Realizar pruebas de conectividad, seguridad y monitorización.

3. Tecnologías utilizadas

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

4. Funcionalidades principales

- Acceso remoto seguro mediante VPN.
- Autenticación de clientes mediante certificados individuales.
- Protección de los servicios mediante reglas de firewall.
- Bloqueo de intentos de acceso SSH sospechosos.
- Acceso controlado a los recursos de la red interna.
- Monitorización del estado de los servidores y servicios.

5. Arquitectura prevista

El proyecto estará compuesto por cuatro máquinas virtuales:
- Servidor VPN y seguridad: Ubuntu Server, OpenVPN, UFW, Fail2ban y SSH.
- Servidor interno: Ubuntu Server y Apache.
- Servidor de monitorización: Ubuntu Server, Zabbix y MariaDB.
- Cliente remoto: Ubuntu Desktop con cliente OpenVPN.

6. Estado actual del proyecto

La fase actual del proyecto es la de planificación y diseño.
Porque ha definido la propuesta, sus objetivos, las tecnologías y la arquitectura inicial.
