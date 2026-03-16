---
tags: [CCNA, L3, Redes Privadas, IPv4, Traducción]
alias: [Network Address Translation, NAT Estático, NAT Dinámico]
category: Servicios de Red
---
# NAT (Network Address Translation)

**TL;DR:** **NAT** es el parche ingenioso (y a veces odiado) de ingeniería que salvó temporalmente a Internet del colapso inminente de quedarse sin direcciones [[Clases de Direcciones IPv4|IPv4]]. NAT permite que miles de PCs dentro de una empresa usen IPs "Falsas/Privadas" (`192.168.x.x`) para hablar entre ellas, y que al salir a Internet, el Router "traduzca" o enmascare todos esos miles de rostros bajo una única y valiosa IP "Verdadera/Pública" oficial (Ej. `200.1.1.1`).

**Desarrollo:**

### 1. El Problema Original
A fines de los 90s, el mundo se dio cuenta de que las 4 mil millones de IPs de IPv4 se acabarían en meses. Si cada computadora en la Tierra necesitaba una IP Global Única para navegar, colapsaríamos.
- **La Solución RFC 1918:** Crear "Direcciones Privadas" gratis que cualquiera puede usar en su casa o empresa (Ej. `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`).
- **El Defecto:** Internet (los Routers de tu ISP) tienen terminantemente prohibido rutear Direcciones Privadas. Si mandas un paquete con origen `192.168.1.5` hacia Google, el ISP lo quemará en la frontera.

### 2. NAT entra al campo (El Traductor Oficial)
Tu router corporativo Cisco (O tu Módulo TP-Link Casero) se para en la frontera L3 entre Tu Empresa y El Internet Agresivo.
1. PC1 (`192.168.1.10`) envía una carta a `youtube.com`.
2. El Router L3 atrapa la carta antes de lanzarla al abismo. Ve el *"Remitente: 192.168.1.10"*. 
3. El Router dice: *"Si lanzo esto a la calle, el ISP lo botará, porque eres privado"*.
4. **Traducción Mágica:** Arranca la etiqueta del Remitente "192.168", y le pega su propia y valiosa IP Pública Globalmente Ruteable (Ej. `8.8.4.15`).
5. Abre su libreta de **"Tabla NAT"** y anota celosamente: *"Le presté mi cara pública a la PC 192.168.1.10 para su viaje temporal a YouTube"*.
6. YouTube recibe el sobre desde `8.8.4.15` y contesta de regreso.
7. El Router recibe la respuesta de YouTube, revisa su Tabla NAT secreta, dice *"¡Ah! Esto era para 192.168.1.10"*, le arranca su propia IP pública de destino temporal de regreso al sobre original, y se lo avienta de regreso al pobre PC Privado engañado que cree que acaba de navegar por internet nativamente.

### 3. Los Tres Sabores de NAT 
1. **NAT Estático (1-a-1 Fijo):** Traducción brutal e inamovible. 1 IP Privada X de mi servidor web en el Cuarto de Site siempre, matemáticamente siempre, se robará/usará la IP Pública Y oficial de mi Bloque del ISP. (Muy costoso, solo útil para publicar Servidores Críticos hacia el mundo para que clientes externos entren en ellos).
2. **NAT Dinámico:** Tengo 1000 Empleados, pero soy tacaño y el ISP solo me alquiló 20 IPs Públicas Verdaderas (Un Pool). El Router L3 formará un Club VIP de Prestamistas de IP Públicas al mejor postor ("First-Come, First-Served"). Las primeras 20 PCs en conectarse en la mañana saldrán a internet. La PC Número #21 Llorará (Denegación de Internet total) porque el Pool está vacío, hasta que alguien más de las otras 20 cierre e inicie sesión y devuelva la cara prestada. (Desastroso para la era moderna).
3. **NAT con Sobrecarga ([[PAT]]):** El Santo Grial moderno y la razón por la que tenemos Internet en 2026. 

**Normas/Estándares:** 
- RFC 1631 (The IP Network Address Translator - NAT).

**Comandos Críticos:**
```ios
! Ver la "Libreta de Préstamos" mágica del router en pleno funcionamiento de cruce de paquetes
show ip nat translations
```
