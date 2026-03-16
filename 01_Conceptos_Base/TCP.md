---
tags: [CCNA, Transporte, TCP, L4, Confiable]
alias: [Transmission Control Protocol, Capa 4 Segmentación]
category: Fundamentos de Redes
---
# TCP (Transmission Control Protocol)

**TL;DR:** Es uno de los dos gigantes de la Capa de Transporte L4 del [[Modelo OSI y TCPIP|Modelo OSI]]. **TCP** es el mensajero "Confiable, Formal y Estricto". Garantiza de forma matemática que absolutamente todos los datos lleguen a su destino intactos, en orden, y sin errores. Se usa para la Web, Correos y Transferencia de Archivos.

**Desarrollo:**

### 1. Las Características Fundamentales de TCP
A diferencia de su veloz pero descuidado hermano [[UDP]], TCP se toma su tiempo para asegurar perfección:
- **Orientado a Conexión (El Saludo de 3 vías):** TCP *jamás* envía datos sin antes llamar por teléfono y asegurarse de que el otro extremo está vivo, dispuesto a hablar, y escuchando en el puerto correcto. 
- **Confiable (Acuses de Recibo - ACK):** Por cada "Segmento" de información que TCP envía, se cruza de brazos a esperar que el destinatario le confirme "Recibido" (ACK). Si el ACK no llega en un tiempo prudente (Timeout), TCP asume que el paquete se perdió en internet y lo re-transmite automáticamente.
- **Secuenciado:** Numera meticulosamente cada segmento (Sequence Numbers). Si descargas un PDF grande y los paquetes llegan revueltos debido a diferentes rutas de internet, TCP en el destino los reordena geométricamente antes de enseñárselos al usuario.
- **Control de Flujo (Windowing):** Si tu PC es muy rápida pero el servidor remoto es lento, el servidor usará la "Ventana Deslizante" (Sliding Window) para frenar tu PC y decirle: *"Tranquilo, no me mandes 100 paquetes por segundo, mándame solo 20 porque me estoy ahogando"*.

### 2. El Famoso TCP Three-Way Handshake
Antes de que puedas ver la página web de tu banco, las computadoras hacen esto silenciosamente:
1. **Paso 1 (SYN):** Tu PC envía un segmento con la bandera *Synchronize* encendida. *"Hola Banco, ¿Podemos abrir una conexión en el puerto 443?"*.
2. **Paso 2 (SYN/ACK):** El Banco responde con *Synchronize + Acknowledge*. *"¡Hola! Recibí tu petición, sí podemos. Abro mi lado de la conexión"*.
3. **Paso 3 (ACK):** Tu PC envía el *Acknowledge* final. *"Perfecto, conexión establecida. Ahí te van los datos HTTP"*.

### 3. Puertos TCP Conocidos (CCNA Essentials)
| Puerto | Servicio | Uso |
| :--- | :--- | :--- |
| **20/21** | FTP | Transferencia dura de archivos con estado cerrado. |
| **22** | SSH | [[Configuracion Secure Shell (SSH)\|Secure Shell]] (Acceso a terminal remota encriptada). |
| **23** | Telnet | (Obsoleto/Inseguro) Terminal remota en texto plano. |
| **25** | SMTP | Envío de correos electrónicos. |
| **80** | HTTP | Navegación Web antigua en texto plano. |
| **443** | HTTPS | Navegación Web segura/encriptada. |
| **179** | BGP | El enrutador de internet también usa TCP para no perder rutas. |

**Normas/Estándares:** 
- RFC 793 (Transmission Control Protocol).

**Notas de Laboratorio/Casos de Uso:** 
La confiabilidad masiva de TCP tiene un precio muy alto: **Overhead (Sobrecarga Lógica) y Latencia**. El encabezado (Header) puro de TCP pesa unos masivos 20 Bytes y los procesos de esperar el ACK enervan el flujo en tiempo real (Teoría del *Head-of-Line Blocking*). Por eso, *jamás* debes usar TCP para transmitir una llamada telefónica por VoIP o ver un partido de fútbol en vivo (Si un paquete de voz del segundo 3 se pierde, a TCP no le importa retener los segundos 4, 5 y 6 hasta lograr re-descargar el 3, generando cortes horribles en la llamada). Para Voz y Video en tiempo real usamos **UDP**.
