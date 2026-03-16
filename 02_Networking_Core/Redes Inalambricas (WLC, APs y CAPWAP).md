---
tags: [CCNA, Wireless, WLAN, WLC, CAPWAP, AP]
alias: [Redes Inalámbricas, Controlador Wireless, Lightweight Access Point]
category: Networking Core
---
# Redes Inalámbricas (WLC, APs y CAPWAP)

**TL;DR:** La evolución del Wi-Fi Corporativo. Pasamos de usar APs "Autónomos" (configurables uno por uno localmente) a la revolucionaria arquitectura Centralizada, donde cientos de **APs Ligeros (LAP)** son manejados desde un solo Cerebro Maestro: el **WLC (Wireless LAN Controller)**.

**Desarrollo:** 
Las redes WLAN se rigen por estándares 802.11 de la IEEE usando Radio Frecuencia (RF) en el espectro de 2.4 GHz (Abarrotado de ruido, mayor alcance pero menos megas) y 5 GHz (Limpio, rapidísimo, pero menos alcance y penetración de paredes).

- **AP Autónomo:** Una "caja negra" que contiene toda la inteligencia (Capa MAC en vivo + Cifrado WPA + Autenticación de Usuarios). Su escalabilidad es un infierno operacional si la empresa crece.
- **Split-MAC Architecture:** La revolución WLC parte el cerebro del Access Point por la mitad:
  - **LAP (Access Point Ligero):** Se queda con "tiempo real" (Avisar a quién le toca hablar de manera estricta mediante CSMA/CA). Se enchufa en la empresa y descarga sus instrucciones del Controller automáticamente.
  - **WLC (Wireless LAN Controller):** El cerebro central. Oculto en el Data Center. Gestiona todas las políticas, contraseñas, listados de Roaming (Que los celulares puedan cambiar de punto de acceso caminando por el pasillo sin perder la llamada VoIP) y mitigación de intrusiones corporativas.

**El Túnel CAPWAP (Control and Provisioning of Wireless Access Points):**
Cuando tú enchufas un AP Ligero, él rastrea por DHCP el WLC y levanta un doble túnel virtual (como la VPN IPSec pero para Wi-Fi): un túnel UDP encriptado solo para órdenes secretas del "management" WLC hacia el dispositivo y otro túnel de Datos sueltos que envía el tráfico sin cifrar de las redes de usuarios hasta el núcleo.

**Normas/Estándares:** 
- IEEE 802.11 (a/b/g/n/ac/ax) - Wi-Fi Protocol.
- Encapsulación Inalámbrica Nativa a Capa 2 IEEE 802.3 Ethernet via the AP.

**Comandos de Configuración (Desde consola CLI WLC - Típicamente hoy en día se operan por GUI Dashboard Web):**
```ios
! Revisar el inventariado de APs atados a tu control
show ap summary

! Revisar el estatus de las subredes y clientes conectados 
show client summary
```

**Notas de Laboratorio/Casos de Uso:** 
El *Roaming Fluido* funciona porque el WLC centraliza las sesiones WPA2/WPA3 (Pre-Shared Keys o integraciones ISE DOT1x). Cuando el Controller ve que la señal RSSI de una tablet empieza a fallecer en un AP, pero nota en la cuadrícula que detectó esa misma MAC con fuerza alta escuchando en otro sector lateral de la empresa, silenciosamente realiza un *handover* de las credenciales al próximo AP, de manera que el dispositivo móvil no sufra tiempo de silencio criptográfico de reconexión de segundos y sea instantáneo (Microsegundos).
