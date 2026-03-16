---
tags: [CCNA, Seguridad, Autenticación, RADIUS, TACACS+]
alias: [Authentication Authorization Accounting, Control de Acceso Central]
category: Servicios de Red
---
# AAA (Authentication, Authorization, Accounting)

**TL;DR:** **AAA** no es un protocolo, sino un **Marco de Trabajo (Framework)** de Seguridad Arquitectónica. Erradica la terrible y peligrosa práctica de ponerle una misma contraseña local tonta (`cisco123`) a todos los switches del edificio. AAA fuerza a que todo ser humano o computadora que intente conectarse a tus equipos de red sea validado y auditado minuto a minuto por un poderoso "Cerebro Servidor Central" (Por ejemplo, usando Active Directory).

**Desarrollo:**

La filosofía AAA se divide en tres pilares de hierro para lograr "Zerotrust" (Cero Confianza) básico corporativo:

### 1. Autenticación (Authentication) - "¿Quién eres?"
En lugar de que el Router te pregunte "Escribe la contraseña local del aparato", el Router te exige "Dame tu Usuario de la Empresa y tu Clave Personal". 
El router no sabe quién eres. Simplemente guarda el Usuario en un sobre, se lo manda al Servidor Maestro AAA, y el servidor decide si eres legítimo o un impostor.
- Si despides a tu Administrador de Redes, ya no tienes que entrar como loco a cambiar la clave ruteador por ruteador (`line vty 0...`). Simplemente borras su usuario de la base central, y le cortas el acceso a los 5,000 equipos del país en medio segundo.

### 2. Autorización (Authorization) - "¿Qué tienes permitido hacer?"
Ya pasaste el primer guardia, estás dentro del Router L3. Ahora intentas teclear el comando para borrarlo: `erase startup-config`. 
La fase de Autorización detiene el teclado, y le pregunta en vivo nuevamente al Servidor Maestro: *"Oye, el Analista Junior Pedro quiere borrar el router, ¿lo dejo?"*. 
El Servidor contesta: *"No. A Pedro tienes que darle Nivel de Privilegio 5. Solo puede teclear `Show ip route` pero está vetado de tocar configuración de interfaces"*.

### 3. Contabilización / Auditoría (Accounting) - "¿Qué hiciste y cuánto tiempo?"
Alguien apagó equivocadamente la interfaz Core L3 principal en la madrugada matando el enlace a Brasil. ¿Quién fue? El pilar *"Accounting"* registra de forma indeleble todo lo que el usuario hizo.
El Servidor Central AAA tendrá un Log de texto masivo que dirá: `"El Usuario PEDRO inició sesión a las 2:00 AM, estuvo 5 minutos conectado, y ejecutó el comando 'Shutdown' sobre la G0/0. Terminó sesión a las 2:05"`. Pruebas incuestionables ante auditorías legales.

**(Implementaciones Técnicas Críticas):** Para que los routers se comuniquen con este Dios Central (AAA), usan dos lenguajes de protocolo opuestos: [[Modelo AAA (RADIUS y TACACS+)|RADIUS (Estándar abierto para Wi-Fi y usuarios puros) o TACACS+ (El Estricto protocolo propietario interno de Cisco para Administradores de TI)]].
