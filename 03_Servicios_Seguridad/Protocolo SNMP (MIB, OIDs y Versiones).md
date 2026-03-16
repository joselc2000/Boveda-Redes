---
tags: [CCNA, Servicios, Monitoreo, SNMP, NMS]
alias: [Simple Network Management Protocol, MIB, OID, Agente SNMP]
category: Servicios de Red
---
# Protocolo SNMP (MIB, OIDs y Versiones)

**TL;DR:** [[SNMP]] es el estándar dorado (UDP 161/162) para monitorear el rendimiento en vivo del hardware de red (Agentes) desde un Servidor Central (NMS), leyendo variables de temperatura, interfaces y CPU estructuradas en árboles llamados MIBs.

**Desarrollo:** 
**Arquitectura base:**
1. **NMS (Network Management System):** El servidor policial central que "pregunta" o grafica (Ej. PRTG, SolarWinds, Zabbix).
2. **Agentes SNMP:** Los routers y switches que "responden" las preguntas o envían advertencias urgentes llamadas **Traps**.
3. **MIB (Management Information Base):** Una inmensa base de datos jerárquica en forma de árbol inverso (tipo carpetas de Windows) que reside dentro del Router/Switch. Todo hardware/tecnología tiene un rama en ese árbol.
4. **OID (Object Identifier):** Es la "dirección" numérica exacta para llegar a una hoja del árbol MIB. Ejemplo ficticio: Si el MIB es el árbol de Sistemas Cisco, el OID `.1.3.6.1.4.1.9.2.1.56` podría significar "Dime la Temperatura actual del procesador en grados".

**Evolución de Versiones:**
- **SNMPv1:** *Legacy.* Prehistórico. Usa texto plano ("Community Strings" como `public` o `private`) para autenticar. Cero seguridad.
- **SNMPv2c:** *Más común pero inseguro.* Mantiene los "Community Strings" en texto plano, pero introduce los "Inform Requests" (Traps que requieren confirmación de recepción) y descargas masivas rápidas (GetBulk). **NUNCA usarlo en interfaces expuestas a Internet**.
- **SNMPv3:** *Estándar Moderno.* Introduce total seguridad criptográfica (Autenticación con SHA/MD5 y Cifrado de datos (Privacy) con AES/DES).

**Normas/Estándares:** 
- RFC 3411 - 3418 (SNMPv3 Framework).

**Comandos de Configuración (SNMPv2c Básico vs SNMPv3 Seguro):**
```ios
! ------- Inseguro (SNMPv2c) --------
! Creando la comunidad 'LECTURA' (RO = Read-Only) permitiendo solo IPs de la ACL '20'
snmp-server community LECTURA RO 20
snmp-server host 10.10.10.100 version 2c LECTURA

! ------- Seguro (SNMPv3) --------
! 1. Crear Vistas (Restringir qué OIDs pueden ver)
snmp-server view VISTA_LIMITADA iso included

! 2. Crear Grupo (Asociar la Vista, dar permisos Read/Write y Forzar Privacidad criptográfica)
snmp-server group GRUPO_ADMINS v3 priv read VISTA_LIMITADA

! 3. Crear el Usuario final (Con clave de autenticación SHA y clave de encriptación AES)
snmp-server user administrador GRUPO_ADMINS v3 auth sha ClaveFuerte123 priv aes 128 ClaveCifrado123
```

**Notas de Laboratorio/Casos de Uso:** 
En los simuladores SNMP es difícil de ver. Pero conceptualmente en el mundo corporativo, si escaneas una red con Wireshark y atrapas un paquete SNMPv2c, puedes leer la palabra secreta `public` (comunidad por defecto). Si esa comunidad es de tipo `RW` (Read-Write), cualquier persona en la red puede mandar un OID para reiniciar o borrar el Router sin pedirte la clave SSH.
