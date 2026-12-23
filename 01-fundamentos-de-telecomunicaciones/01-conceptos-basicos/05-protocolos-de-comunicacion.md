# Protocolos de comunicación

## 1. Definición

Un **protocolo de comunicación** es un conjunto de reglas y convenciones que permite que dos o más dispositivos intercambien información de manera organizada.

Los protocolos establecen aspectos como:

- Cómo se estructura un mensaje.
- Cómo se identifican los participantes.
- Cómo se inicia y termina un intercambio.
- Cómo se detectan determinados errores.
- Qué acciones se realizan cuando ocurre un problema.
- Cómo se controla el flujo de información.

Los detalles dependen del protocolo y de la capa en la que opera.

## 2. ¿Por qué son necesarios?

Sin reglas compartidas, dos dispositivos podrían transmitir señales pero no entender cómo interpretar los datos recibidos.

Los protocolos permiten que equipos diferentes puedan comunicarse siempre que implementen mecanismos compatibles.

## 3. Elementos que puede definir un protocolo

| Elemento | Función |
|---|---|
| Sintaxis | Define la estructura y el formato de los mensajes. |
| Semántica | Define el significado de los campos y las acciones asociadas. |
| Temporización | Define aspectos temporales, secuencias y tiempos de intercambio. |
| Direccionamiento | Identifica el origen, destino o servicio, cuando corresponde. |
| Control de errores | Define cómo detectar o tratar errores. |
| Control de flujo | Regula el ritmo de envío para evitar que el receptor sea sobrecargado. |

No todos los protocolos implementan todos estos elementos.

## 4. Ejemplos de protocolos

| Protocolo | Función principal |
|---|---|
| Ethernet (IEEE 802.3) | Comunicación de datos en redes cableadas Ethernet. |
| Wi-Fi (IEEE 802.11) | Comunicación en redes inalámbricas de área local. |
| IP | Direccionamiento lógico y encaminamiento de paquetes entre redes. |
| TCP | Transporte fiable y orientado a conexión. |
| UDP | Transporte sin conexión y con menor sobrecarga. |
| DNS | Consulta de información de nombres de dominio. |
| DHCP | Asignación automática de parámetros de configuración IP. |
| HTTP | Intercambio de recursos en la Web. |

## 5. Protocolos y modelos de red

Los protocolos suelen organizarse en capas. Cada capa cumple responsabilidades específicas y utiliza los servicios de otras capas.

Dos modelos de referencia habituales son:

- **Modelo OSI:** organiza las funciones de comunicación en siete capas.
- **Modelo TCP/IP:** representa la arquitectura de protocolos utilizada en Internet mediante un conjunto más compacto de capas.

Los modelos ayudan a estudiar y diagnosticar redes; no son protocolos por sí mismos.

## 6. Ejemplo práctico: abrir una página web

Cuando un usuario abre una página web, pueden intervenir varios protocolos:

1. DNS puede resolver el nombre de dominio a una dirección IP.
2. IP permite encaminar los paquetes hacia el destino.
3. TCP puede establecer un transporte fiable; HTTP/3 utiliza QUIC sobre UDP.
4. HTTP define el intercambio de solicitudes y respuestas de la aplicación.
5. Ethernet o Wi-Fi transportan los datos por el enlace local.

La combinación exacta depende de la configuración, la red y la versión de los protocolos utilizados.

## 7. Diferencia entre protocolo y estándar

- **Protocolo:** define reglas para el intercambio de información.
- **Estándar:** documento técnico acordado y publicado por una organización reconocida u organismo de normalización.

Un protocolo puede estar definido en uno o varios estándares. Por ejemplo, Ethernet está especificado por la familia de estándares IEEE 802.3.

## 8. Autoevaluación

1. ¿Qué es un protocolo de comunicación?
2. ¿Por qué dos dispositivos necesitan protocolos compatibles?
3. ¿Qué diferencia hay entre sintaxis y semántica?
4. ¿Cuál es la función general de IP?
5. ¿En qué se diferencian TCP y UDP?
6. ¿Un modelo de referencia es lo mismo que un protocolo?
7. Menciona protocolos que pueden intervenir al abrir una página web.

## 9. Fuentes de consulta

- IEEE Standards Association: https://standards.ieee.org/
- Internet Engineering Task Force (IETF): https://www.ietf.org/standards/
- RFC Editor: https://www.rfc-editor.org/
