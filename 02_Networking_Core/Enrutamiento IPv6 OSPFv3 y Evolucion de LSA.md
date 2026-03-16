---
tags: [CCNP, Enrutamiento, IPv6, OSPFv3, Routing]
alias: [OSPF para IPv6, Link-State v3, LSA de Link-Local]
category: Networking Core
---
# Enrutamiento IPv6: OSPFv3

**TL;DR:** [[OSPF Single-Area (Protocolo de Estado de Enlace)]] (v2) fue diseñado a finales de los 80s asumiendo que el universo entero se manejaría bajo números subredes puras (IPv4). Para modernizarse al colosal IPv6, no pudieron emparcharlo. La IETF construyó **OSPFv3**, abandonando la idea de inyectar "redes" y cambiando su cerebro para operar atado directamente a las "Interfaces/Cables Físicos", revolucionando la base de datos de los [[OSPF LSA Types (Tipos de Anuncios y Areas)|LSAs]].

**Desarrollo:**

### Diferencias Vitales entre OSPFv2 (IPv4) y OSPFv3 (IPv6)

1. **Adyacencias (Vecindad):** 
   - OSPFv2 entabla amistad con la IP pública vecina (`10.1.1.2`).
   - OSPFv3 entabla amistad OBLIGATORIAMENTE usando la dirección [[Tipos de Direcciones IPv6 (GUA, LLA y Multicast)|Link-Local Address (LLA - FE80::)]]. No usa direcciones globales para saludarse, independizando la estructura topológica respecto de cómo estructuremos el direccionamiento Global Corporativo. 
2. **Método de Habilitación y el Comando 'Network':**
   - OSPFv2 se configuraba dentro del cerebro global: `network 192.168.1.0 0.0.0.255 area 0`.
   - OSPFv3 **eliminó por completo el comando 'network'**. Literalmente no existe. Vas directamente al cable matriz (Ej. `/interface gigabit 0/0`) y allí mismo corres el comando que lo matricula a la fuerza en el ruteo: `ipv6 ospf 1 area 0`. Es infinitamente más limpio y causa menos errores de diseño.
3. **Múltiples Instancias por Interfaz:**
   - En OSPFv3, un mismo cable físico único puede pertenecer simultáneamente a dos Áreas o a dos Bases de Datos distintas ("Link-State Instances").
4. **El Impacto en el Router-ID (La Identidad):**
   - OSPFv3 es puro protocolo IPv6 de 128 bits. *SIN EMBARGO*, el Router-ID (El nombre del equipo) sigue siendo históricamente forzado a un formato IPv4 de 32 bits (Ej. `1.1.1.1`). Si en tu red entera NO has configurado ni una sola dirección IPv4 estática de loopback e intentas prender OSPFv3... **fallará al iniciar**. Deberás establecer la identidad manualmente. 

### Evolución de los LSA en v3
- **LSA Tipo 1 (Router):** Ya NO carga con las largas direcciones de red de la empresa. En OSPFv3, el LSA 1 solo describe al propio router L2 desnudo.
- **LSA Tipo 8 (Link LSA - Novedad de v3):** Exclusivo para su pata local sin cruzar cables. Anuncia su IP FE80:: específica al otro router en el segmento L2 para poder charlar.
- **LSA Tipo 9 (Intra-Area Prefix - Novedad de v3):** Él es el verdadero nuevo "cargador". Agarra las inmensas IP Guas Globales de 128 Bits, y es este LSA el que inunda toda la empresa adentro diciéndoles cómo rutear hasta esas terminales.

**Normas/Estándares:** 
- RFC 5340 (OSPF for IPv6). Usa protocolo IP número 89 (El mismo que v2).
- Se envía Multicast hacia `FF02::5` y `FF02::6`.

**Comandos de Configuración:**

```ios
! 1) Activar el procesamiento universal del cerebro IPv6 en todo el chasis Router
ipv6 unicast-routing

! 2) Crear el proceso global (Pero fallará en crear el ID automáticamente en una red IPv6-Only pura)
ipv6 router ospf 10
 router-id 1.1.1.1
 exit

! 3) Meterse directamente a las sub-interfaces y declararlas activas hacia el Área Cero
interface GigabitEthernet0/0
 ipv6 ospf 10 area 0

interface Serial0/1/0
 ipv6 ospf 10 area 0

! Ver las adyacencias recién formadas (Notarás que todos son FE80)
show ipv6 ospf neighbor
```

**Notas de Laboratorio/Casos de Uso:** 
Un error de pesadilla para los novatos es olvidar escribir `ipv6 unicast-routing` antes de configurar IPv6. Aunque configures IPs FE80/Globales en los puertos libremente sin error sintáctico, todo pings cruzará al vacío porque internamente el router actuará como un simple Host PC incapaz de trasladar paquetes entre dos VLans/Redes distintas.
