---
tags: [CCNA, L4, IP Públicas, Ahorro de IPs, PAT]
alias: [Port Address Translation, NAT con Sobrecarga, NAT Overload]
category: Servicios de Red
---
# PAT (Port Address Translation) o NAT Overload

**TL;DR:** **PAT** es la magia negra definitiva que salvó la vida de Internet (Capa 3). Es la evolución super cargada del [[NAT]] estúpido original. En lugar de cambiar solo la "IP de Origen" por una IP Pública `1 a 1`, **PAT se mete descaradamente a masticar la Capa 4 de Transporte ([[TCP]] o [[UDP]])** para usar un número de "Puerto Aleatorio Ficticio" y lograr que *MILES* de computadoras locales privadas compartan felizmente UNA SOLA dirección IP Pública hacia Internet sin colisiones.

**Desarrollo:**

### 1. El Abismo del NAT Dinámico (IP 1-a-1)
Si usas NAT normal, necesitas una IP Pública (Pagada carísima a tu ISP de Claro/Movistar) por cada empleado que esté navegando en ese preciso milisegundo. Si tienes 4,000 empleados en el call-center, necesitas robarle a un ISP 4,000 IPs Públicas de golpe, cosa matemáticamente imposible hoy (IPv4 se agotó).
**La genialidad de PAT ("El NAT con Sobrecarga"):** 
Si tienes UNA SOLA IP Pública triste instalada localmente en la interfaz G0/1 salida de tu Router principal de la empresa... ¿Cómo dejas salir a 4,000 personas con una sola cara si colisionarían? 

### 2. El Proceso (Hackeando los Puertos)
1. Analista 1 (PC A - `192.168.1.10`) entra a Google. 
2. Analista 2 (PC B - `192.168.1.20`) entra a Google *exactamente al mismo milisegundo*.
3. El Router Cisco intercepta a ambos. 
4. A los dos les arranca su nombre de remitente privado (La IP origen), y a LOS DOS les pega su propia única y solitaria IP Pública `200.1.1.1` como remitente.
5. **El Truco PAT Maestro:** El Router no solo cambió IPs. Leyó veloz y furiosamente la Capa 4 del interior ([[TCP]] Puerto Source #4055 de la PC A, y TCP Puerto Source #6000 de la PC B).
6. El Router inventa y reemplaza temporal y dictatorialmente esos Puertos TCP de origen de los chicos por Puertos Ficticios creados por él mismo internamente. Le pone el "Puerto 12000" a los paquetes de A, y el "Puerto 12001" a los de B. (Por eso se llama **Port** Address Translation).
7. Cuando Google manda los videos de regreso a la triste IP Pública `200.1.1.1`, **los manda etiquetados y dirigidos ciega pero metódicamente hacia los puertos rarísimos ocultos 12000 y 12001**.
8. El Router los cacha todos, respira y revisa el puerto de destino. Dice: "Oh diablos... el 12000, yo me acuerdo internamente que ese puerto loco número 12000 se lo robé, inventé y asigné sin piedad a la pobre PC Analista 1 (192.168.1.10)". 
9. El Router des-traduce en reversa al Analista 1, y le despacha el paquete sano a su escritorio interno, ignorando al Analista 2. 

**Capacidad Límite:**
Dado que los puertos de Capa 4 TCP/UDP son de 16-bits (O sea un límite matemático de `65,535` puertos posibles), **una sola IP Pública física PAT puede albergar hipotéticamente a más de 64,000 conexiones lógicas/computadoras corporativas fluyendo por la fibra óptica al mismo tiempo**.

**Normas/Estándares:** 
- RFC 3022 (Traditional NAT / NAPT).

**Comandos de Configuración Expreso (En router Cisco CLi):**
```ios
! 1) Le decimos al Router quién entra y quién sale del traductor PAT
interface Gi0/0
 ip nat inside
interface Gi0/1
 ip nat outside

! 2) Autorizamos a que SOLO mi Red Corporativa (y no hackers vecinos oscuros) pueda ser traducida
access-list 1 permit 192.168.1.0 0.0.0.255

! 3) La Magia final PAT de Comando maestro Overload (Toma la Lista 1 interna L2, y oblígalo a usar violentamente y prestada la interface G0/1 oficial y colgarla de Capa 4 a tope)
ip nat inside source list 1 interface Gi0/1 overload
```
