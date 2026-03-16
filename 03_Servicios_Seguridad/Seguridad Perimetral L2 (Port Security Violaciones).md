---
tags: [CCNA, Seguridad, L2, Port Security, MAC]
alias: [Bloqueo de Puertos, MAC Address Sticky, Violaciones de Puerto]
category: Servicios de Red
---
# Port Security (Avanzado y Recuperación)

**TL;DR:** [[Seguridad de Capa 2 y Mitigacion]] comienza en su cara física limitando cuántas Direcciones MAC únicas pueden enlazarse detrás de un cable de red de un Switch, previniendo ataques de "inundación CAM" (CAM Overflow/Macof) o que el usuario enchufen un switch TP-Link no autorizado en su cubículo.

**Desarrollo:**

### 1. Topología del Ataque Macof
La [[Memoria de Red CAM vs TCAM y Hardware CEF|Tabla CAM]] del switch L2 almacena MACs para saber por dónde despachar frames rápidos. Pero su memoria es finita (ej. 8,000 entradas máximas). Un agresor arranca la heramienta de Kali Linux `macof` y genera literalmente miles de MAC Addresses origen aleatorias por segundo inundando el puerto local. La tabla CAM del switch se llena al 100% en segundos. Como no caben MACs nuevas legales, el switch entra a un estado de pánico "Fail-Open" donde empieza a transmitir TODO todo el tráfico corporativo en *Broadcast* (Hub Mode) a todos los puertos. El atacante levanta *Wireshark* y empieza a ller todos los correos e hilos de red de la empresa.

### 2. Mecánica de Port Security
Se configura por puerto. Definis:
- **Maximo de MACs permitidas:** (Ej. Solo 2).
- **Cómo aprende:** Dinámicamente o guardándolas en memoria con el método *Sticky*.
- **La Penalización (El Modo de Violación):** Qué hacer cuando detecta la MAC número 3 atacando.

### 3. Los 3 Modos de Violación (Penalizaciones)
1. **Protect (Proteger):** El Switch ignora al tramposo (silenciosamente destruye toda trama que venga de la MAC excedente No Autorizada), pero deja navegar feliz al usuario con la MAC #1 y #2 que sí estaban autorizadas. NO manda alarmas SNMP. No sube el contador log. (Muy mal visto en diseño seguro corporativo).
2. **Restrict (Restringir):** Igual que Protect (bloquea la MAC #3, permite la #1 y #2), PERO empieza a gritar a los cuatro vientos: Envía un Trap a Syslog/[[Protocolo SNMP (MIB, OIDs y Versiones)]] para alertar al Centro de Seguridad, y aumenta el número rojo del contador interno de violación.
3. **Shutdown (Apagar - EL DEFAULT MORTAL):** En mili-segundos de detectar la MAC #3, desactiva por completo el puerto entero a nivel eléctrico de hardware. Lo arroja a un Estado legendario llamado `err-disabled`. Ninguna MAC (ni la del atacante, ni las 2 legales) podrá utilizar la red. Grita alarmas severas (Syslog Nivel 3).

**Comandos de Configuración (Desde consola CLI):**
```ios
interface FastEthernet0/10
 ! 1. M-DEBE-SER puesto como Access. Port-Security colapsa si el puerto está en 'Dynamic Desirable (DTP)'
 switchport mode access
 
 ! 2. Despertar el Port-Security (Mucha gente se le olvida esto)
 switchport port-security
 
 ! 3. El límite (Por si quiere enchufar un Teléfono VoIP y su PC en cascada tras este puerto único)
 switchport port-security maximum 2
 
 ! 4. Que guarde las dos primeras MACs en RAM para que tras un reinicio queden quemadas
 switchport port-security mac-address sticky
 
 ! 5. Definir Penalidad (Shutdown es Defecto, ponemos Restrict para ejemplo educativo)
 switchport port-security violation restrict

! Ver listado de violadores
show port-security
! Ver el historial atado a tu interfaz en particular
show port-security interface FastEthernet0/10
```

**Notas de Laboratorio/Casos de Uso:** 
### Recuperar un puerto Erro-Disabled por Seguridad ("La Manzana Maldita"):
Cuando Port Security 'Shutdown' mata un puerto por detectar MACs extras, el Link LED se pone Naranja/Ámbar oscuro.
Si ves un `show interfaces fa0/10` te dirá espantosamente `FastEthernet0/10 is down, line protocol is down (err-disabled)`.
**Solución Manual:** El administrador debe entrar puerto afectado, mandar `shutdown` (reiniciando el circuito) y luego `no shutdown`.
**Solución Automática (Auto-Recovery):** Puedes programar el switch globalmente para que pasados 5 minutos perdone y reintente encender, usando los comandos: `errdisable recovery cause psecure-violation` seguido de `errdisable recovery interval 300`.
