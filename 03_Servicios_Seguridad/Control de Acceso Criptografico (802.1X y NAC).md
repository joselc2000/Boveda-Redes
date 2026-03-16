---
tags: [CCNP, Seguridad, 802.1X, EAP, RADIUS, NAC]
alias: [Control de Acceso Basado en Puertos, Suplicante, Autenticador L2]
category: Servicios de Red
---
# Control de Acceso Criptográfico (IEEE 802.1X)

**TL;DR:** [[Seguridad Perimetral L2 (Port Security Violaciones)]] basa su filtro en MAC Addresses, lo cual es prehistórico y engañable (MAC Spoofing de 3 segundos con software gratuito). El estándar internacional **802.1X** exige al usuario presentar unas **Credenciales Válidas (Usuario+Clave o Certificado SSL)** *M-ANTES* de que el Switch siquiera le asigne IP o lo deje mandar el primer byte de tráfico L2 de red, integrándose con el [[Modelo AAA (RADIUS y TACACS+)]].

**Desarrollo:**

### 1. La Trinidad de Componentes 802.1X
Cuando configuras una solución corporativa como Cisco ISE (Identity Services Engine), hay tres actores en la novela:
1. **El Suplicante (Supplicant):** El dispositivo asqueroso que pide o ruega entrar a la red corporativa. No es hardware, usualmente es el "Servicio de Integración" en tu laptop con Windows/Linux o celular Android (Que solicita ingresar el User de dominio Empresarial y el Password cuando te enchufas tu cable o te conectas a la WLAN Corporativa).
2. **El Autenticador (Authenticator):** Tu Switch Perimetral Cisco de Acceso / o Access Point Inalámbrico local. Él es el gorila / guardia en la puerta. No sabe nada de contraseñas. Escucha el ruego, bloquea el tráfico base, y simplemente reenvía el sobre de credenciales "al jefe arriba" (el Servidor Central).
3. **El Servidor de Autenticación (Authentication Server):** El Cerebro RADUS/Cisco ISE en el Centro de Datos, conectándose la Base de Datos central del Active Directory (AD). Recibe la credencial, chequea el AD, y le manda el decreto al Autenticador: "Es Juan Pérez, de Finanzas; Abrele el puerto pero, además... *dinámicamente oblígalo a saltar y encasíllalo a la VLAN 30*".

### 2. EAP (Extensible Authentication Protocol)
El Suplicante (Tu PC) y el Servidor ISE se tienen que hablar muy al interior a través de tu pobre Switch. El lenguaje/sobre criptográfico que usan es EAP, permitiéndoles transmitir tarjetas inteligentes, PINs o Cifrados PKI Seguros:
- Tu PC Envía un sobre **EAP** hacia delante -> Lo inyectan temporalmente como MAC Payload (L2 llamado EAPoL) -> Llega al Switch (Autenticador).
- El Switch abre el EAPoL de Capa 2 local, extrae la gema EAP, y la mete en un sobre RADIUS profundo hacia la red ruteada.
- El Servidor abre RADIUS, extrae el EAP, analiza y manda su Aceptación EAP inversa.
- El Autenticador pasa tu puerto de "No Autorizado" al codiciado estado **"Autorizado L2"** dejando fluir a tu computadora.

**Normas/Estándares:** 
- IEEE 802.1X (Port-Based Network Access Control).
- RFC 3748 (Extensible Authentication Protocol - EAP).

**Comandos de Concepto (Configurando tu Switch para ser M-Autenticador):**
```ios
! 1) Activar el modelo de triple A primero generalizado
aaa new-model

! 2) Apuntar al Servidor Maestro Cisco ISE/Radius
radius-server host 10.10.1.100 key SECRET_RAD_123

! 3) Asociar que el Control 802.1X lo manejará RADIUS
aaa authentication dot1x default group radius

! 4) Activar formalmente el protocolo global 802.1x The Guard
dot1x system-auth-control

! 5) Ir al puerto del cubículo de usuario en Ventas
interface GigabitEthernet0/15
 switchport mode access
 ! Forzar modo de control estricto (no se rinde bajo timeout automáticos)
 dot1x port-control auto
```

**Notas de Laboratorio/Casos de Uso:** 
El Cisco Identity Services Engine (ISE) revoluciona el Network Access Control (NAC) en las empresas no solo diciéndole a tu Gorila (Autenticador Switch) que le abras el acceso `dot1x port-control auto`. Además de decirle al empleado si su clave es buena, Cisco ISE le pide un "Posture Check" silencioso a la PC: "Eres Windows 11. ¿Tienes instalado el Agente Antivirus Corporativo? Sí. ¿Tienes el Firewall Encedido y parches subidos? Sí. ESTADO: CUMPLIMIENTO.". Si el Posture Check falla, Cisco ISE obliga al Switch Perimetral a botar o patear al empleado temporalmente hacia una VLAN "Restringida/Cuarentena", sin internet, en lugar de su VLAN normal.
