---
tags: [CCNA, Servicios, Log, Monitoreo]
alias: [System Logging Protocol, Logs del Sistema]
category: Servicios de Red
---
# Syslog

**TL;DR:** **Syslog** es el "Diario Íntimo" de todos los aparatos del ecosistema de IT (Routers, Switches, Firewalls, Servidores Linux/Windows). Es el protocolo estándar para enviar constantemente mensajes de texto (Logs) sobre errores, advertencias o cambios de estado hacia un único monitor central en Pantalla gigante llamado **Syslog Server**.

**Desarrollo:**

### El Problema de la Ceguera del Administrador
Los equipos de Cisco constantemente gritan y escupen textos en la consola cuando algo pasa (Ej: `*Mar  1 00:01:45.326: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down`).
- Si tú NO estás sentado físicamente ahí viendo la pantallita negra en ese preciso instante con tu cable de consola, no te enterarás de que la interfaz murió y tus usuarios ya no tienen internet sino hasta 2 horas más tarde que lleguen los gritos del Gerente porque, por defecto, toda la pantallita se borró (La RAM de Buffer del equipo es sumamente diminuta).

### La Solución Servidor Syslog (El Recolector)
Levantas una gran base de datos/servidor (Usando cosas complejas como Splunk o simples como Kiwi Syslog Server).
Todos tus equipos de red de todo el país se configuran para "Lanzarle copias en crudo vía puerto UDP 514" de absolutamente todos los textos, reportes, advertencias que vean. 
- Así, el Centro de Operaciones (NOC/SOC) tiene una súper pantalla de monitoreo leyendo el Syslog centralizado universal. Pueden encontrar el desastre buscando fácilmente texto.

*(Para ver los severos 8 Niveles Lógicos de emergencia 0-7 y cómo filtrar, revisa profundamente [[Syslog Detallado (Niveles y Severidades)]]).*
