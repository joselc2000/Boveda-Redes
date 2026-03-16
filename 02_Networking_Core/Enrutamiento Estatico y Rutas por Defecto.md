---
tags: [CCNA, Routing, Capa3, Enrutamiento Estatico, DefaultRoute]
alias: [Ruta Estática, IP Route, Floating Static Route, Administrative Distance]
category: Networking Core
---
# Enrutamiento Estático y Rutas por Defecto

**TL;DR:** Configuración manual de destinos en la tabla de enrutamiento. Una variante especial es la Ruta por Defecto (Gateway of Last Resort), que envía el tráfico desconocido hacia Internet.

**Desarrollo:** 
Al encender un router, este solo conoce explícitamente las redes "Directamente Conectadas" (Redes C y L en la tabla). Para llegar a redes lejanas, se debe inyectar inteligencia manual (Rutas Estáticas) o usar protocolos dinámicos (OSPF, EIGRP).
- **Ruta Estática Básica:** Destino + Máscara + IP de Siguiente Salto (Next-Hop) o Interfaz de Salida.
- **Ruta por Defecto (Default Route):** Usa `0.0.0.0 0.0.0.0` para englobar "Cualquier destino que no tenga una regla específica en la tabla". 
- **Ruta Flotante (Floating Static Route):** Manipula la **[[Distancia Administrativa]]** (A.D.). Por defecto, una ruta estática tiene una A.D. de 1 (es preferida ante todo). Si cambias esa A.D. a 120, se convertirá en un "backup" oculto que solo aparecerá si OSPF (A.D. 110) falla.

**Normas/Estándares:** N/A

**Comandos de Configuración y Verificación:**
```ios
! Configurando una Ruta Estática normal hacia una sucursal
ip route 172.16.1.0 255.255.255.0 10.0.0.2

! Configurando el Gateway de Último Recurso (hacia el ISP)
ip route 0.0.0.0 0.0.0.0 Serial0/1/0

! Ruta estática Flotante (Backup de emergencia con A.D. de 130)
ip route 172.16.1.0 255.255.255.0 10.5.5.5 130

! Verificar tabla completa y buscar las letras "S" y "S*"
show ip route
```

**Notas de Laboratorio/Casos de Uso:** 
El error #1 en labs de redes es olvidar el enrutamiento de retorno. Si R1 tiene una ruta estática para alcanzar la LAN de R2, R2 también DEBE tener una ruta estática de regreso a la LAN de R1, o el ping fallará irremediablemente.
