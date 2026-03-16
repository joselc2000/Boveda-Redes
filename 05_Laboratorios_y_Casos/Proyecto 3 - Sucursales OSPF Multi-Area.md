---
tags: [CCNA, Laboratorio, OSPF, NAT, ACL]
alias: [Lab 3, WAN y Enrutamiento Avanzado, Área Cero]
category: Laboratorios y Casos
---
# Proyecto 3 - Sucursales OSPF Multi-Área

**TL;DR:** Despliegue de Enrutamiento Dinámico Jerárquico. Integración de [[OSPF Single-Area (Protocolo de Estado de Enlace)]] evolucionado a Multi-Área, protegiendo los bordes con [[Listas de Control de Acceso (ACL)]] y dando salida a la nube con [[Traduccion de Direcciones NAT y PAT]].

**Objetivos del Laboratorio:**
1. Conectar una *Oficina Matriz* (Área 0) con dos *Sucursales* (Área 10 y Área 20).
2. Configurar OSPF de tal manera que las redes locales se conozcan automáticamente.
3. El Router de la Matriz tendrá una conexión a un "ISP Estático" y debe traducir las IPs internas para salir a Internet (NAT Overload/PAT).
4. El Router de la Matriz debe inyectar dinámicamente esa Ruta por Defecto hacia Internet a todos los routers OSPF internos.
5. Crear una ACL para bloquear que las sucursales hagan ping a los Servidores Financieros de la Matriz, pero sí permitir navegación Web (HTTP/TCP 80).

**Topología Propuesta:**
- R1 (Matriz, Area 0, ISP Edge)
- R2 (Sucursal Norte, Area 10, ABR)
- R3 (Sucursal Sur, Area 20, ABR)

**Paso a Paso de Configuración Crítica:**

### Fase 1: OSPF Multi-Área e Inyección de Ruta por Defecto
```ios
! ----- En R1 (Matriz - Borde a Internet) -----
! 1. Crear la Ruta Estática hacia el ISP (Simulando IP de ISP 200.0.0.1)
ip route 0.0.0.0 0.0.0.0 200.0.0.1

! 2. Configurar OSPF
router ospf 1
 router-id 1.1.1.1
 ! Red interna conectada hacia R2
 network 10.1.12.0 0.0.0.3 area 0
 ! Red interna conectada hacia R3
 network 10.1.13.0 0.0.0.3 area 0
 
 ! [COMANDO ESTRELLA] Propagar la Ruta '0.0.0.0' al resto de la empresa
 default-information originate
```

### Fase 2: NAT con Sobrecarga (PAT)
```ios
! En R1 (Matriz)
! Definir qué redes de las sucursales y la matriz tienen derecho a salir a internet
access-list 1 permit 10.0.0.0 0.255.255.255

! Aplicar el NAT Overload hacia la interfaz pública G0/0 (La que mira al ISP)
ip nat inside source list 1 interface gigabitEthernet0/0 overload

interface gigabitEthernet0/0
 ip nat outside
interface serial0/1/0
 ip nat inside
interface serial0/1/1
 ip nat inside
```

### Fase 3: Seguridad con Listas de Control de Acceso (ACL Extendidas)
```ios
! En R1 (Matriz), protegiendo la Subred de Servidores (192.168.100.0/24)
ip access-list extended PROTEGER_FINANZAS
 ! Bloquear Pings (ICMP) desde cualquier origen hacia los servidores
 deny icmp any 192.168.100.0 0.0.0.255
 ! Permitir el tráfico Web
 permit tcp any 192.168.100.0 0.0.0.255 eq 80
 ! Regla de oro: Permitir el resto del tráfico general
 permit ip any any

! Aplicarlo en la interfaz de la Matriz que conecta hacia el Switch de los Servidores
interface gigabitEthernet0/1
 ip access-group PROTEGER_FINANZAS out
```

**Criterios de Éxito y Verificación:**
1. En R2 y R3, hacer un `show ip route`. Debes ver rutas marcadas con `O` (de su propia área), rutas marcadas con `O IA` (*OSPF Inter-Area*, desde la otra sucursal) y una **Ruta Mágica `O*E2`** diciéndoles cómo salir a Internet gracias a R1.
2. Hacer ping desde la Sucursal Norte al Servidor Financiero. El ping *debe fallar* mandando puntos `....` (bloqueado por la ACL).
3. Abrir el Navegador Web en la PC de la Sucursal Norte y entrar a la IP del Servidor Financiero. La página HTML *debe cargar* a la perfección.
