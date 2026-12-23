# Redes GPON (Gigabit-capable Passive Optical Network)

## 1. ¿Qué es GPON?

GPON significa **Gigabit-capable Passive Optical Network**, que se traduce como red óptica pasiva con capacidad de gigabits.

Es una tecnología de acceso a Internet mediante fibra óptica, definida por la familia de recomendaciones ITU-T G.984. Permite conectar múltiples usuarios mediante una infraestructura de fibra compartida y elementos de distribución óptica pasivos.

Su uso es común en redes FTTH (*Fiber To The Home*), donde la fibra óptica llega hasta las viviendas o edificios de los clientes.

## 2. ¿Cómo funciona una red GPON?

GPON utiliza una arquitectura conocida como **punto a multipunto (P2MP)**. Esto significa que un puerto de la OLT puede comunicarse con múltiples ONT a través de una red de distribución óptica.

El funcionamiento general es:

1. La OLT envía información mediante señales ópticas.
2. La fibra transporta las señales hasta un splitter.
3. El splitter distribuye la señal hacia diferentes usuarios.
4. Cada ONT recibe y procesa la información destinada a su conexión.
5. Las ONT envían información de regreso hacia la OLT mediante intervalos de tiempo asignados.

**Esquema básico:**

```text
                  PROVEEDOR
                      |
                      v
                     OLT
                      |
               Fibra óptica
                      |
                      v
              Splitter óptico
                /    |    \
               /     |     \
              v      v      v
             ONT    ONT    ONT
              |      |      |
           Router Router Router
              |      |      |
           Usuario Usuario Usuario
```

Una característica importante es que la transmisión descendente se distribuye desde la OLT hacia las ONT, mientras que la transmisión ascendente se organiza mediante intervalos de tiempo para evitar que las ONT transmitan simultáneamente sobre el mismo canal.

## 3. Componentes de una red GPON

### 3.1. OLT (Optical Line Terminal)

Es el equipo principal de la red GPON y normalmente se encuentra en las instalaciones del proveedor de Internet.

Funciones principales:

- Gestionar las conexiones de las ONT.
- Enviar y recibir información.
- Administrar la asignación de ancho de banda.
- Supervisar el funcionamiento de la red.
- Registrar y configurar los equipos terminales.

### 3.2. Splitter óptico

Es un dispositivo pasivo que divide la señal óptica entre varias salidas.

Relaciones de división habituales:

- 1:2
- 1:4
- 1:8
- 1:16
- 1:32
- 1:64

No necesita alimentación eléctrica para realizar la división óptica.

### 3.3. ONT (Optical Network Terminal)

Es el equipo instalado en el hogar o empresa del usuario.

Funciones:

- Recibir la señal óptica.
- Convertir la señal óptica en señales que puedan utilizar los equipos de red.
- Proporcionar interfaces Ethernet y, según el modelo, Wi-Fi y telefonía.
- Permitir que los dispositivos del usuario accedan a los servicios contratados.

### 3.4. ODN (Optical Distribution Network)

Es la red física que conecta la OLT con las ONT.

Incluye:

- Fibra óptica.
- Splitters.
- Empalmes.
- Conectores.
- Cajas y puntos de distribución.
- Cables de alimentación, distribución y acometida.

### 3.5. ONU (Optical Network Unit)

ONU significa *Optical Network Unit*. Es un término general para una unidad de red óptica ubicada cerca del usuario. En algunos contextos se utiliza ONU y en otros ONT; el uso exacto depende de la arquitectura y del fabricante.

## 4. Arquitectura de una red GPON

La arquitectura permite distribuir una conexión desde el proveedor hasta múltiples usuarios.

| Etapa | Elemento | Función |
|---|---|---|
| 1 | Central del proveedor | Aloja los equipos principales de telecomunicaciones. |
| 2 | OLT | Gestiona la transmisión óptica y las conexiones de los usuarios. |
| 3 | Fibra de alimentación (*feeder*) | Transporta la señal hacia la zona de distribución. |
| 4 | Splitter | Divide la señal óptica entre varias salidas. |
| 5 | Fibra de distribución | Lleva la conexión hacia los puntos de acceso de los usuarios. |
| 6 | Fibra de acometida (*drop*) | Conecta la red de distribución con las instalaciones del cliente. |
| 7 | ONT | Recibe la señal óptica y entrega interfaces de usuario. |
| 8 | Router | Distribuye la conexión a los dispositivos del hogar o empresa. |

La ubicación de los splitters y la cantidad de etapas de división dependen del diseño de la red.

## 5. Transmisión de datos: downstream y upstream

En GPON existen dos direcciones de transmisión.

### 5.1. Downstream (descendente)

La información viaja desde la OLT hacia las ONT.

- La OLT transmite la señal óptica.
- La señal se distribuye por la red pasiva.
- Las ONT reciben la transmisión compartida.
- Cada ONT procesa la información correspondiente a su conexión.

### 5.2. Upstream (ascendente)

La información viaja desde las ONT hacia la OLT.

- Las ONT transmiten en intervalos asignados.
- La OLT coordina los tiempos de transmisión.
- Se evita que las señales de las ONT colisionen en el canal ascendente.

Para organizar la transmisión ascendente se utiliza **TDMA (Time Division Multiple Access)**, que asigna intervalos de tiempo a las ONT.

## 6. Velocidades de GPON

Las velocidades nominales más conocidas de GPON son:

| Dirección | Velocidad nominal |
|---|---:|
| Downstream | 2.48832 Gbit/s |
| Upstream | 1.24416 Gbit/s |

Estas velocidades corresponden a la capacidad de línea del sistema GPON, no a la velocidad garantizada para cada usuario.

Por ejemplo, si un puerto PON atiende a 32 usuarios mediante un splitter 1:32, estos comparten la capacidad disponible del puerto. No significa que cada usuario reciba automáticamente 2.488 Gbit/s.

La velocidad efectiva depende de la planificación del proveedor, la cantidad de usuarios activos, los perfiles de servicio, la congestión y otros factores.

## 7. Longitudes de onda utilizadas

GPON utiliza diferentes longitudes de onda para separar las transmisiones descendentes y ascendentes sobre la misma fibra.

| Dirección | Longitud de onda habitual |
|---|---:|
| Downstream | 1490 nm |
| Upstream | 1310 nm |

La separación se realiza mediante multiplexación por división de longitud de onda (**WDM, Wavelength Division Multiplexing**).

Esto permite transmitir en ambas direcciones utilizando la misma infraestructura de fibra óptica.

> Nota: existen otras longitudes de onda y configuraciones para servicios adicionales o tecnologías coexistentes. Los valores concretos dependen del estándar y del diseño de red.

## 8. Divisores ópticos y relación de división

El splitter es uno de los componentes más importantes de GPON. Su función es distribuir la potencia óptica entre varias salidas.

Ejemplos:

| Splitter | Entradas | Salidas |
|---|---:|---:|
| 1:8 | 1 | 8 |
| 1:16 | 1 | 16 |
| 1:32 | 1 | 32 |
| 1:64 | 1 | 64 |

Cuando aumenta la relación de división:

- Se pueden conectar más usuarios a una misma entrada óptica.
- La potencia óptica se reparte entre más salidas.
- Aumentan las pérdidas de inserción del divisor.
- El diseño debe respetar el presupuesto óptico del enlace.

La relación de división no se elige únicamente por la cantidad de clientes. También se consideran las distancias, los conectores, los empalmes y la clase óptica de los equipos.

## 9. Presupuesto óptico

El presupuesto óptico representa la cantidad de pérdida que puede soportar un enlace sin que la señal recibida quede fuera de los límites permitidos por los equipos.

Las pérdidas pueden producirse por:

- Longitud de la fibra.
- Splitters ópticos.
- Conectores.
- Empalmes.
- Curvaturas.
- Otros componentes de la instalación.

La pérdida óptica se expresa en decibelios (dB).

Una fórmula simplificada para calcular la pérdida total es:

\[
P_{\text{total}} =
P_{\text{fibra}} +
P_{\text{splitters}} +
P_{\text{conectores}} +
P_{\text{empalmes}}
\]

### Ejemplo didáctico

Supongamos un enlace con estas pérdidas hipotéticas:

| Elemento | Pérdida |
|---|---:|
| Fibra óptica | 2 dB |
| Splitter | 17 dB |
| Conectores | 1 dB |
| Empalmes | 0.5 dB |
| **Total** | **20.5 dB** |

Este ejemplo no representa un diseño certificado. Para una instalación real se deben utilizar los valores de los componentes y las especificaciones de la clase óptica correspondiente.

## 10. Alcance y capacidad de división

En diseños GPON habituales se utiliza una distancia física de hasta aproximadamente 20 km entre la OLT y la ONT. El alcance real depende del presupuesto óptico, la clase de los transceptores y las condiciones de la red.

También son habituales relaciones de división como 1:16, 1:32 y 1:64. No todas las combinaciones son válidas para cualquier instalación.

La distancia y la relación de división deben diseñarse conjuntamente para garantizar que la potencia recibida por la ONT se encuentre dentro del rango admitido.

## 11. Ventajas y desventajas de GPON

### Ventajas

- Permite conectar múltiples usuarios mediante una infraestructura compartida.
- Reduce la necesidad de equipos activos en la red de distribución.
- Ofrece una capacidad elevada para servicios residenciales y empresariales.
- Puede transportar datos, voz y otros servicios.
- Utiliza fibra óptica, por lo que es inmune a las interferencias electromagnéticas externas.
- Puede reducir costos de infraestructura frente a arquitecturas con equipos activos distribuidos.

### Desventajas

- Los usuarios comparten la capacidad del puerto PON.
- Los splitters introducen pérdidas ópticas.
- Una avería en un tramo compartido puede afectar a varios usuarios.
- Requiere una planificación cuidadosa del presupuesto óptico.
- La instalación y el mantenimiento necesitan equipos especializados.
- La localización de fallos puede requerir instrumentos y procedimientos específicos.

## 12. Seguridad en GPON

La seguridad es importante porque varios usuarios comparten una misma infraestructura óptica.

Entre los mecanismos y aspectos relevantes se encuentran:

- **Cifrado:** GPON contempla mecanismos de protección de la información transmitida en sentido descendente.
- **Identificación de ONT:** la OLT debe reconocer y autorizar los equipos que se conectan.
- **Administración segura:** se deben proteger las interfaces de gestión de los equipos.
- **Control de acceso:** es necesario evitar configuraciones y conexiones no autorizadas.
- **Seguridad física:** los cables, cajas y equipos deben estar protegidos frente a manipulaciones.

El cifrado de GPON no sustituye las buenas prácticas de seguridad de los routers, equipos de usuario y sistemas del proveedor.

## 13. GPON frente a otras tecnologías PON

GPON no es la única tecnología de redes ópticas pasivas.

| Tecnología | Característica general |
|---|---|
| EPON | Tecnología PON basada en Ethernet y estandarizada por IEEE. |
| GPON | Tecnología PON definida por la familia ITU-T G.984. |
| XG-PON | Evolución de PON con capacidad nominal de 10 Gbit/s descendentes. |
| XGS-PON | Tecnología PON con capacidad nominal simétrica de 10 Gbit/s. |

Estas tecnologías presentan diferencias en velocidades, longitudes de onda, compatibilidad y requisitos de infraestructura. No se deben considerar intercambiables sin verificar los equipos y el diseño de coexistencia.

## 14. Ejemplo práctico: instalación GPON en un barrio

Imaginemos que un proveedor desea ofrecer Internet a 32 viviendas.

1. Instala una OLT en su central.
2. Conecta una fibra de alimentación desde la OLT.
3. Lleva la fibra hasta un punto de distribución.
4. Instala un splitter 1:32.
5. Desde el splitter distribuye una conexión hacia cada vivienda.
6. Instala una ONT en cada hogar.
7. Conecta la ONT al router del usuario.
8. Configura y registra las ONT desde la OLT.

**Resultado:** las 32 viviendas pueden recibir conectividad mediante una infraestructura óptica compartida, siempre que el diseño y el presupuesto óptico sean adecuados.

## 15. Conceptos clave

| Concepto | Definición |
|---|---|
| GPON | Red óptica pasiva con capacidad de gigabits. |
| PON | Red óptica pasiva. |
| OLT | Equipo terminal óptico del proveedor. |
| ONT | Terminal óptico de red instalado en las instalaciones del usuario. |
| ONU | Unidad de red óptica. |
| ODN | Red de distribución óptica. |
| Splitter | Dispositivo que divide la señal óptica. |
| FTTH | Fibra hasta el hogar. |
| Downstream | Transmisión desde la OLT hacia las ONT. |
| Upstream | Transmisión desde las ONT hacia la OLT. |
| TDMA | Acceso múltiple por división de tiempo. |
| WDM | Multiplexación por división de longitud de onda. |
| Presupuesto óptico | Balance de potencia y pérdidas de un enlace. |

## 16. Resumen

GPON es una tecnología de acceso mediante fibra óptica que permite conectar múltiples usuarios a través de una arquitectura punto a multipunto. Sus componentes principales son la OLT, la ODN, los splitters y las ONT.

La transmisión descendente se distribuye desde la OLT hacia las ONT, mientras que la transmisión ascendente utiliza intervalos de tiempo coordinados. GPON ofrece velocidades nominales de 2.48832 Gbit/s en downstream y 1.24416 Gbit/s en upstream.

Para diseñar y mantener una red GPON es necesario comprender la distribución óptica, las relaciones de división, las pérdidas y el presupuesto óptico. La capacidad de la tecnología no elimina la necesidad de planificar correctamente la infraestructura.

## 17. Autoevaluación

Responde las siguientes preguntas sin consultar el documento:

1. ¿Qué significa GPON?
2. ¿Qué equipo administra las conexiones de las ONT?
3. ¿Qué función cumple un splitter óptico?
4. ¿Cuál es la diferencia entre downstream y upstream?
5. ¿Qué mecanismo organiza las transmisiones upstream de las ONT?
6. ¿Cuál es la velocidad nominal downstream de GPON?
7. ¿Cuál es la velocidad nominal upstream de GPON?
8. ¿Qué ocurre con la potencia óptica cuando aumenta la relación de división?
9. ¿Qué es el presupuesto óptico?
10. ¿Por qué la velocidad nominal de un puerto PON no equivale a la velocidad garantizada para cada usuario?

## 18. Fuentes de consulta

- [ITU-T G.984.1 — Características generales de GPON](https://www.itu.int/rec/T-REC-G.984.1): arquitectura y características generales.
- [ITU-T G.984.2 — Especificación de la capa física](https://www.itu.int/rec/T-REC-G.984.2): parámetros de la capa física.
- [ITU-T G.984.3 — Capa de convergencia de transmisión](https://www.itu.int/ITU-T/recommendations/rec.aspx?lang=en&rec=16552): mecanismos de transmisión y seguridad.
- [The Fiber Optic Association (FOA)](https://www.thefoa.org/): materiales educativos sobre fibra óptica, instalación y pruebas.

---

**Ubicación recomendada en el repositorio:**

`04-medios-de-transmision/gpon/01-fundamentos-de-gpon.md`
