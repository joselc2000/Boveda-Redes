---
tags: [CCNA, Automatizacion, SDN, API, HTTP]
alias: [Application Programming Interface, Interfaz RESTful, Verbos HTTP]
category: Automatización y SDN
---
# API REST (Representational State Transfer)

**TL;DR:** Una **API** es el mesero/conductor que permite que dos programas de software (Ej. Tu script en Python y el Controlador [[Cisco DNA Center]]) hablen entre ellos sin que requieran abrir interfaces gráficas. Una API **REST** es un tipo específico y enormemente famoso de API que usa exactamente las mismas reglas universales, verbos y protocolo de la Web ([[TCP]] puerto 80/443 bajo HTTP) para pasar información moderna estructurada típicamente en [[Formatos de Serializacion de Datos JSON y YAML|JSON]].

**Desarrollo:**

### 1. El Paradigma de los Verbos HTTP
REST aprovecha inteligentísimamente la columna vertebral de Internet (HTTP). En lugar de inventar lenguajes oscuros nuevos, para decirle a un Router Cisco "Añade una VLAN", REST usa los *"Métodos HTTP"*.

*   **GET (Leer/Obtener):** Tu Python le lanza un `HTTP GET https://router1/api/v1/interfaces`. El router responde dándote un JSON con la lista de todas sus fases. (No modifica nada, solo lee).
*   **POST (Crear/Añadir):** Tu script lanza un HTTP POST con un documento JSON conteniendo nombre y ID de una VLAN nueva L2. El router lee, obedece, y CREA la VLAN desde cero.
*   **PUT / PATCH (Modificar/Actualizar):** Usado para editar la IP de una Interfaz que ya existía, sin borrar toda la interfaz.
*   **DELETE (Borrar):** Destruye el objeto (vlan, interfaz, túnel OSPF) físicamente en el router.

### 2. Autenticación (Tokens y Seguridad)
REST, por definición pura, es **Stateless (Sin Estado)**. 
Significa que el Servidor DNA Center *no se acuerda de quién eres* entre clic y clic. Si le mandas un GET para ver la CPU (y te autenticas enviando tu contraseña en la cabecera HTTP Base64), y 2 segundos después le mandas un POST para crear una Vlan, el Servidor requiere que vuelvas a mandar tu contraseña por segunda vez completa. Para no colapsar la red tipeando contraseñas miles de veces, las APIs REST modernas usan **Tokens Lógicos Cortos (Bearer Tokens OAUTH2)** que tu Script Python pide una vez cada 24 horas y luego lo incrusta en el membrete/cabecera (Header) de todos sus `GET` y `POST`.

### 3. Códigos de Respuesta REST (Crucial en Troubleshooting Scripting)
Cuando desde Python usas la librería `requests.get()`, debes revisar el semáforo HTTP devuelto para saber si tu automatización funcionó:
- **`200 OK` / `201 Created`**: Éxito total. Todo salió perfecto.
- **`400 Bad Request`**: Ocurrió un error. El JSON de tu Script tiene un typo o error de sintaxis que el equipo de red no logró decodificar.
- **`401 Unauthorized` / `403 Forbidden`**: Tu Contraseña está mal o perdiste los privilegios (El Token Expiró AAA).
- **`404 Not Found`**: Estás pidiéndole datos consultando una URL de API que no existe en el Firmware de este modelo Cisco.
- **`500 Internal Server Error`**: Catástrofe; tú hiciste todo bien pero el Controlador SDN en el site acaba de crashear, quedarse sin memoria o caerse.
