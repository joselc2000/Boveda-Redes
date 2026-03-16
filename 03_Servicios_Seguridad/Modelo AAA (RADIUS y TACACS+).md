---
tags: [CCNA, Seguridad, AAA, RADIUS, TACACS+]
alias: [Autenticación Autorización y Auditoría, Control de Acceso, TACACS]
category: Seguridad de Red
---
# Modelo AAA (Authentication, Authorization, Accounting)

**TL;DR:** Framework fundamental de seguridad para el control de acceso en redes. Determina quién eres (**Authentication**), qué tienes permitido hacer (**Authorization**) y mantiene un registro de lo que hiciste (**Accounting**).

**Desarrollo:** 
Un router o switch puede autenticar usuarios localmente (con `username/password` en su propia configuración), pero en redes empresariales esto no escala. El modelo **[[AAA]]** centraliza estas políticas en servidores especializados. Existen dos protocolos principales para comunicarse con estos servidores:
- **[[TACACS+]] (Terminal Access Controller Access-Control System Plus):** Propietario de Cisco, usa **TCP (puerto 49)**. Separa completamente la autenticación de la autorización (permite dar control ultra-fino de qué comandos CLI puede ejecutar un usuario) y encripta TODO el payload del paquete de autenticación. Ideal para administradores de red (Device Management).
- **[[RADIUS]] (Remote Authentication Dial-In User Service):** Estándar abierto, usa **UDP (puertos 1812/1813 o 1645/1646)**. Combina Autenticación y Autorización en el mismo paquete, y SOLO encripta el campo del Password en la transmisión. Ideal para autenticación de usuarios finales de red (Network Access, ej. 802.1X/VPNs).

**Normas/Estándares:** 
- RFC 2865 (RADIUs).
- Protocolo Original Cisco ISE.

**Comandos de Configuración y Verificación:**
```ios
! ------- Activando AAA globalmente en el Equipo ---------
aaa new-model

! Configurando el Servidor Central Integrado TACACS+ corporativo
tacacs server ISE_CORPORATIVO
 address ipv4 10.1.1.100
 key SecretPass_AAA123
exit

! 1. Definir lista de Autenticación para Consola/VTY ("Comienza por ISE, si falla, usa Local")
aaa authentication login default group tacacs+ local

! 2. Aplicar la condición por defecto a las líneas VTY de SSH
line vty 0 4
 login authentication default
```

**Notas de Laboratorio/Casos de Uso:** 
El "Bloqueo Fatal": Si habilitas `aaa new-model` y configuras que la autenticación apunte puramente a un servidor TACACS+ (`aaa authentication login default group tacacs+`), si tu router pierde ping/conectividad con ese servidor TACACS+, literalmente nadie (ni tú) podrá loguearse al router nunca más. Siempre usa el fallback `local` al final de la línea.
