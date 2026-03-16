---
tags: [CCNA, Seguridad, Criptografía, IPSec, IKE, VPN, DH]
alias: [DH, Intercambio de claves seguro, Diffie Hellman Groups]
category: Servicios de Red
---
# Criptografía: Diffie-Hellman (DH)

**TL;DR:** **Diffie-Hellman (DH)** no es un algoritmo para encriptar los datos de los usuarios (para eso usamos AES). Es un método genial y cuasi-mágico de las matemáticas que permite que dos Routers, a través del caótico y público Internet, generen una **misma Clave Secreta Compartida** sin tener que enviarse nunca la clave por el cable.

**Desarrollo:**

### 1. El Problema del Huevo y la Gallina
Cuando configuras una [[VPNs Avanzadas IPSec (Fases IKE e ISAKMP)|VPN IPSec]], los routers necesitan una llave simétrica (como AES-256) para encriptar rápido los terabytes de datos corporativos. Pero, ¿cómo le pasas esa "llave maestra AES" al otro router sin que los hackers de tu ISP la lean mientras viaja por el cable por primera vez? DH soluciona esto en la *Fase 1 (ISAKMP)*.

### 2. La Metáfora de los Colores (La Matemática de DH)
1. **Paso Público:** Router A (Matriz) y Router B (Sucursal) acuerdan públicamente por internet usar un color Base (Ej. *Amarillo*). Los hackers ven el "Amarillo".
2. **Paso Privado:** Cada Router elige un color secreto que nunca cruza el cable. Router A elige *Rojo*. Router B elige *Azul*.
3. **Paso de Mezcla:** El Router A mezcla su Rojo Secreto + Amarillo = *Naranja*. El Router B mezcla su Azul Secreto + Amarillo = *Verde*.
4. **El Intercambio (Cruza la Red):** Intercambian los colores mezclados públicamente. Los hackers interceptan el *Naranja* y el *Verde*, pero la matemática de DH (Logaritmos Discretos sobre curvas elípticas o módulos primos) hace computacionalmente **imposible** retro-desmezclar la pintura para averiguar qué color secreto usó cada quien.
5. **Generación de la Llave Secreta Final:**
   - Router A recibe el *Verde* de B, y le añade su color privado *Rojo* -> **Marrón**.
   - Router B recibe el *Naranja* de A, y le añade su color privado *Azul* -> **Marrón**.
6. **Magia:** ¡Ambos routers obtuvieron la idéntica Clave "Marrón"! Y lo usaron sin que la clave Marrón jamás cruzara Internet. Ahora con el "Marrón", encriptan todo usando AES.

### 3. Los Grupos de Diffie-Hellman (DH Groups)
Para que las matemáticas sean invencibles a las súper computadoras modernas, los números base son gigantescos (Medidos en Bits). En Cisco, tú configuras "El Grupo DH":
- **Grupos 1, 2 y 5:** Legacy e inseguros (768, 1024, y 1536 bits). Ya pueden ser rotos en días o meses por la NSA o computadoras cuánticas en desarrollo.
- **Grupo 14:** El estándar base moderno razonablemente seguro (Módulo Primo de 2048 bits).
- **Grupos 19, 20, 21:** El nuevo estándar de la NSA (Suite B Cryptography). Ya no usan módulos primos a la fuerza bruta, sino **DHE-EC (Elliptic Curve - Curva Elíptica)**. Brindan inmensa seguridad con altísima velocidad porque sus llaves miden apenas 256, 384 o 521 bits, pero por la topología de la curva son virtualmente inquebrantables.

**Normas/Estándares:** 
- RFC 2631 (Diffie-Hellman Key Agreement Method).

**Comandos de Concepto (Dentro de la Fase 1 IKEv1):**
```ios
crypto isakmp policy 10
 encr aes 256
 hash sha256
 authentication pre-share
 ! Definiendo que el proceso matemático será el Seguro de 2048 Bits
 group 14
```

**Notas de Laboratorio/Casos de Uso:** 
El concepto "PFS" (Perfect Forward Secrecy) amado por los expertos en ciberseguridad corporativa se basa en DH. Si activas PFS en la Fase 2 del túnel IPSec (`crypto map MAPA set pfs group 14`), obligas a los routers a correr TODO el algoritmo pesado de cruce de colores matemáticos de DH otra vez desde cero cada hora. Así, si un hacker grabó tu tráfico por años y descubrió la llave de ayer, no le servirá para descifrar el tráfico de hoy ni el de mañana, porque cada hora se reinventa una llave maestra AES totalmente nueva desde la nada.
