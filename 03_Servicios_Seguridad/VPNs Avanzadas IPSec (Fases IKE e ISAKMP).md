---
tags: [CCNP, Seguridad, VPN, IPSec, IKE, ISAKMP, ESP]
alias: [Túneles VPN, Criptografía, Fases IKEv1 e IKEv2]
category: Servicios de Red
---
# VPNs Avanzadas: IPSec y Fases IKE

**TL;DR:** [[IPSec VPN Site-to-Site]] no es un protocolo único, sino un "Framework" (Caja de herramientas) modular de la IETF que brinda Confidencialidad (Cifrado), Integridad (Hashing) y Autenticación (Claves/Certificados) a los paquetes IP que cruzan el caos de Internet. Establecer un túnel requiere negociar en dos Fases usando **IKE** (Internet Key Exchange).

**Desarrollo:**

### El Framework IPSec (El Menú del Restaurante)
Cuando configuras IPSec, debes elegir un elemento de cada columna para formar tu "Transform-Set" (Conjunto de Transformación):
1. **Protocolo Portador:** **ESP** (Encapsulating Security Payload - Encripta TODO y es el estándar de oro) vs **AH** (Authentication Header - Antiguo, solo firma/hashea pero NO encripta el contenido).
2. **Encriptación (Confidencialidad):** DES (Roto) -> 3DES (Obsoleto) -> **AES-256** (Estándar Militar/Comercial Actual).
3. **Hashing (Integridad anti-manipulación):** MD5 (Roto) -> SHA-1 (Obsoleto) -> **SHA-2 / SHA-256** (Moderno).
4. **Intercambio de Claves Asimétricas:** **DH** (Diffie-Hellman) Grupos 2, 5, 14, 19, etc. (Permite que dos routers generen una clave matemática compartida cruzando redes públicas sin que nadie pueda interceptarla viéndola volar).

### Las 2 Fases Estructurales (IKEv1 / ISAKMP)
**Fase 1 (El Túnel de Gestión/Control):**
Propósito: Construir un túnel seguro **solo** para que los routers puedan hablar entre ellos en privado y ponerse de acuerdo. 
- Los routers intercambian propuestas: *"Yo uso AES y SHA con Diffie-Hellman Grupo 14, ¿Tú los soportas?"*. 
- Se autentican: *"¿Cuál es la contraseña (Pre-Shared Key) o Certificado SSL que nos identifica?"*.
- Resultado: El **Túnel ISAKMP** se levanta (Bidireccional). Aún no pasa tráfico de la empresa.

**Fase 2 (El Túnel de Datos ESP):**
Propósito: Por *dentro* del Túnel Seguro de la Fase 1 recién creado, negocian silenciosamente la construcción del Túnel Real por donde cruzarán los datos (pings corporativos, bases de datos) de los usuarios.
- Intercambian la "Proposal" final llamada `Transform-Set` (Ej. ESP-AES-256 ESP-SHA-HMAC).
- Aplican una **Crypto ACL** (Access List): *"Por este túnel, SOLO encriptarás el tráfico que vaya de la VLAN 10 de mi edificio hacia la VLAN 50 de tu edificio; lo demás sácalo sin encriptar a internet"*. 
- Resultado: **Dos (2)** túneles ESP Unidireccionales se forman (uno de Ida, uno de Vuelta). Las PCs ya pueden hacer ping seguro por internet.

### IKEv1 vs IKEv2
- **IKEv1 (Legacy):** Las dos fases antes mencionadas eran lentas (Tomaban de 6 a 9 mensajes de ida y vuelta para levantar).
- **IKEv2 (Moderno CCNP/CCIE):** Rediseñado desde cero. Es brutalmente rápido (Solo 4 mensajes para levantar Fase 1 y 2 de golpe). Soporta **MOBIKE** (Si tu celular en otra ciudad pierde WiFi y cambia a 5G/4G alterando su IP pública, IKEv2 no destruye el túnel y lo recalcula con las IPs nuevas al instante, IKEv1 sí lo destruía). Soporta asymmetric authentication (El Router de la Empresa puede usar un Certificado SSL muy seguro, pero aceptar que el Router casero del empleado remoto se conecte solo con una Clave Pre-Compartida sencilla).

**Comandos de Verificación Profunda (Troubleshooting Vital):**
```ios
! Ver si la FASE 1 levantó limpiamente (Aparecerá el estado QM_IDLE en IKEv1)
show crypto isakmp sa

! Ver si la FASE 2 levantó (Aparecerán los contadores de paquetes "encap" y "decap" sumando, prueba irrefutable de que hay tráfico fluyendo)
show crypto ipsec sa
```

**Notas de Laboratorio/Casos de Uso:** 
El infierno del ingeniero novato es cuando la Fase 1 levanta perfecto (Las claves y IPs de los routers veciones están bien configurados), pero los pings corporativos no pasan jamás. Esto suele ser porque la **Crypto ACL de Fase 2** (también llamada Proxy-ID) está mal hecha en "efecto espejo". Si en la Oficina 1 la ACL dice "Permite de la `192.168.1.0` a la `10.0.0.0`", entonces en la Oficina 2 la ACL **M-DEBE-SER** exactamente al revés simétrico: "Permite de la `10.0.0.0` a la `192.168.1.0`". Si pones un error de máscara por un solo dígito ahí, la Fase 2 fallará eternamente.
