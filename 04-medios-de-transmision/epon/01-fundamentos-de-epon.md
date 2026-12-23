# Fundamentos de EPON

## 1. ¿Qué es EPON?

EPON significa **Ethernet Passive Optical Network** (Red Óptica Pasiva Ethernet).

Es una tecnología de acceso a Internet mediante fibra óptica que utiliza una arquitectura **punto a multipunto (P2MP)** para conectar varios usuarios desde un equipo central del proveedor.

Su característica principal es que utiliza Ethernet como tecnología de transporte de datos. Su especificación inicial se encuentra en el estándar **IEEE 802.3ah**, conocido también como *Ethernet in the First Mile* (EFM).

EPON se utiliza en redes de acceso de fibra óptica para ofrecer servicios de conectividad a hogares, empresas y otros usuarios.

## 2. ¿Cómo funciona una red EPON?

EPON utiliza una arquitectura punto a multipunto. Una OLT puede comunicarse con varias ONU a través de una red de distribución óptica pasiva.

El funcionamiento general es:

1. La OLT se encuentra en las instalaciones del proveedor.
2. La señal óptica viaja por una fibra de alimentación.
3. Un splitter óptico divide la señal hacia diferentes ramales.
4. Cada usuario recibe la conexión mediante una ONU.
5. Los datos se transportan mediante tramas Ethernet.

### Esquema básico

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
             ONU    ONU    ONU
              |      |      |
           Router Router Router
              |      |      |
           Usuario Usuario Usuario
```

Los splitters son elementos pasivos: dividen la señal óptica sin necesitar alimentación eléctrica.

## 3. Componentes principales

### 3.1. OLT (Optical Line Terminal)

Es el equipo central de la red EPON y normalmente se encuentra en las instalaciones del proveedor.

Funciones principales:

- Administrar las conexiones con las ONU.
- Transmitir y recibir información.
- Coordinar el acceso al canal ascendente.
- Gestionar los servicios y perfiles de los usuarios.
- Supervisar el estado de los enlaces.

### 3.2. ONU (Optical Network Unit)

Es el equipo ubicado cerca del usuario que recibe la señal óptica y proporciona interfaces para conectar los dispositivos de red.

Sus funciones pueden incluir:

- Recibir y transmitir señales ópticas.
- Convertir la señal óptica en interfaces de comunicación para el usuario.
- Entregar conectividad Ethernet.
- Proporcionar interfaces adicionales según el modelo y el servicio.

En EPON se utiliza habitualmente el término ONU. En otras tecnologías PON también puede encontrarse el término ONT.

### 3.3. Splitter óptico

Es un dispositivo pasivo que divide la potencia óptica de una entrada entre varias salidas.

Relaciones de división habituales:

- 1:4
- 1:8
- 1:16
- 1:32
- 1:64

Al aumentar la cantidad de salidas, la potencia óptica disponible se reparte entre más ramales y se incrementan las pérdidas de inserción.

### 3.4. ODN (Optical Distribution Network)

Es la red física que conecta la OLT con las ONU.

Puede incluir:

- Fibra óptica de alimentación.
- Fibra de distribución y acometida.
- Splitters ópticos.
- Conectores.
- Empalmes.
- Cajas y puntos de distribución.

## 4. Transmisión de datos: downstream y upstream

EPON permite la comunicación en dos direcciones.

### 4.1. Downstream (descendente)

La información viaja desde la OLT hacia las ONU.

- La OLT transmite la señal óptica.
- La red pasiva distribuye la señal.
- Las ONU reciben la transmisión y procesan las tramas que les corresponden.

### 4.2. Upstream (ascendente)

La información viaja desde las ONU hacia la OLT.

Como varias ONU comparten el medio óptico, sus transmisiones deben coordinarse para evitar colisiones.

EPON utiliza **MPCP (Multi-Point Control Protocol)** para coordinar el acceso al medio compartido. La OLT puede asignar oportunidades o intervalos de transmisión a las ONU mediante mecanismos de control y planificación.

## 5. MPCP y LLID

Dos conceptos importantes en EPON son MPCP y LLID.

### 5.1. MPCP (Multi-Point Control Protocol)

Es un protocolo de control definido para coordinar la comunicación entre la OLT y las ONU en una red EPON.

Entre sus funciones se encuentran:

- Coordinar el acceso de las ONU al canal ascendente.
- Gestionar los tiempos de transmisión.
- Facilitar el descubrimiento y registro de ONU.
- Intercambiar mensajes de control entre la OLT y las ONU.

### 5.2. LLID (Logical Link Identifier)

Es un identificador de enlace lógico utilizado para distinguir las comunicaciones asociadas a las ONU dentro de la red EPON.

Permite que la OLT gestione los enlaces lógicos de los diferentes equipos conectados.

## 6. Velocidades de EPON

La versión inicial de EPON, definida en IEEE 802.3ah, utiliza velocidades nominales de aproximadamente 1 Gbit/s en cada dirección.

| Dirección | Velocidad nominal |
|---|---:|
| Downstream | 1 Gbit/s |
| Upstream | 1 Gbit/s |

EPON tradicional es simétrico en su velocidad nominal: ofrece la misma capacidad de línea en downstream y upstream.

**Importante:** la velocidad nominal del puerto PON es compartida entre las ONU conectadas. No significa que cada usuario reciba individualmente 1 Gbit/s. La velocidad efectiva depende de la planificación del proveedor, la cantidad de usuarios activos, los perfiles de servicio y la congestión.

Existen evoluciones de EPON con velocidades superiores, por lo que siempre se debe identificar la variante tecnológica antes de comparar capacidades.

## 7. Longitudes de onda

En EPON de 1 Gbit/s se utilizan longitudes de onda diferentes para separar las transmisiones descendentes y ascendentes sobre la misma fibra.

Los valores habituales son:

| Dirección | Longitud de onda habitual |
|---|---:|
| Downstream | 1490 nm |
| Upstream | 1310 nm |

La separación por longitud de onda permite transmitir en ambas direcciones utilizando una misma infraestructura de fibra. Los valores exactos dependen de la variante y de las especificaciones ópticas del sistema.

## 8. Arquitectura de una red EPON

Una red EPON suele organizarse en las siguientes etapas:

| Etapa | Elemento | Función |
|---|---|---|
| 1 | Central del proveedor | Aloja los equipos de telecomunicaciones. |
| 2 | OLT | Administra las comunicaciones con las ONU. |
| 3 | Fibra de alimentación | Transporta la señal hacia la zona de distribución. |
| 4 | Splitter óptico | Divide la señal entre diferentes ramales. |
| 5 | Fibra de distribución | Lleva la conexión hacia los puntos de acceso. |
| 6 | Fibra de acometida | Conecta la red de distribución con el usuario. |
| 7 | ONU | Recibe la señal y entrega conectividad al usuario. |
| 8 | Router o equipo de red | Distribuye la conexión a los dispositivos finales. |

La ubicación de los splitters, la relación de división y las distancias dependen del diseño de la red y del presupuesto óptico disponible.

## 9. Presupuesto óptico

El presupuesto óptico representa la cantidad de pérdida que puede soportar un enlace sin que la potencia recibida quede fuera de los límites permitidos por los equipos.

Las pérdidas pueden producirse por:

- Longitud de la fibra.
- Splitters ópticos.
- Conectores.
- Empalmes.
- Curvaturas.
- Otros componentes de la instalación.

Una fórmula simplificada es:

\[
P_{\text{total}} =
P_{\text{fibra}} +
P_{\text{splitters}} +
P_{\text{conectores}} +
P_{\text{empalmes}}
\]

El diseño real debe considerar las especificaciones de los transceptores, la clase óptica, los márgenes de ingeniería y las condiciones de instalación. No se debe asumir que cualquier relación de división o distancia funcionará con cualquier equipo EPON.

## 10. Ventajas y desventajas

### Ventajas

- Utiliza Ethernet, una tecnología ampliamente implementada en redes informáticas.
- Facilita la integración con infraestructuras Ethernet.
- Permite conectar múltiples usuarios mediante una infraestructura de fibra compartida.
- Los splitters pasivos no necesitan alimentación eléctrica.
- Puede reducir la cantidad de equipos activos desplegados en la red de distribución.

### Desventajas

- Los usuarios comparten la capacidad del puerto PON.
- Los splitters introducen pérdidas ópticas.
- Una avería en un tramo compartido puede afectar a varios usuarios.
- Requiere una planificación adecuada del presupuesto óptico.
- Necesita equipos compatibles con EPON.
- La instalación y el diagnóstico requieren conocimientos y herramientas de fibra óptica.

## 11. Seguridad en EPON

La seguridad debe considerarse en los equipos, la administración y la infraestructura física.

Buenas prácticas:

- Autorizar y registrar correctamente las ONU.
- Proteger las interfaces de administración de la OLT y de los equipos de usuario.
- Utilizar credenciales robustas y mecanismos de gestión segura.
- Mantener actualizados los equipos cuando el fabricante publique correcciones.
- Proteger físicamente las cajas, cables y puntos de distribución.
- Aplicar los mecanismos de aislamiento y protección de tráfico que admita la implementación.

La seguridad concreta depende del estándar, los equipos y la configuración del proveedor. No se debe asumir que la arquitectura PON por sí sola protege todos los datos de los usuarios.

## 12. Diferencias entre EPON y GPON

EPON y GPON son tecnologías de redes ópticas pasivas, pero pertenecen a familias de estándares diferentes.

| Característica | EPON tradicional | GPON |
|---|---|---|
| Organismo de estandarización | IEEE | ITU-T |
| Estándar base | IEEE 802.3ah | ITU-T G.984 |
| Transporte | Tramas Ethernet | Encapsulación GEM |
| Downstream nominal | 1 Gbit/s | 2.48832 Gbit/s |
| Upstream nominal | 1 Gbit/s | 1.24416 Gbit/s |
| Equipo de usuario | ONU | ONT/ONU |
| Arquitectura | Punto a multipunto | Punto a multipunto |

Las velocidades indicadas corresponden a las variantes tradicionales comparadas. Existen evoluciones de ambas familias con capacidades superiores.

## 13. Ejemplo práctico: conexión de un barrio

Imaginemos que un proveedor desea ofrecer conexión de fibra óptica a 16 viviendas mediante una red EPON.

1. Instala una OLT EPON en su central.
2. Conecta una fibra de alimentación desde la OLT.
3. Lleva la fibra hasta un punto de distribución.
4. Instala un splitter 1:16.
5. Distribuye una salida óptica hacia cada vivienda.
6. Instala una ONU en cada hogar.
7. Conecta cada ONU al router o equipo de red del usuario.
8. Registra y configura las ONU desde la OLT.

**Resultado:** las 16 viviendas pueden recibir conectividad mediante una infraestructura óptica compartida, siempre que el diseño y el presupuesto óptico sean adecuados.

La capacidad del puerto PON se comparte entre los usuarios; no se debe interpretar la velocidad nominal del puerto como una velocidad individual garantizada.

## 14. Glosario

| Concepto | Definición |
|---|---|
| EPON | Ethernet Passive Optical Network. |
| PON | Passive Optical Network; red óptica pasiva. |
| OLT | Optical Line Terminal; equipo central del proveedor. |
| ONU | Optical Network Unit; unidad óptica ubicada cerca del usuario. |
| ODN | Optical Distribution Network; red de distribución óptica. |
| Splitter | Dispositivo pasivo que divide la señal óptica. |
| Downstream | Transmisión desde la OLT hacia las ONU. |
| Upstream | Transmisión desde las ONU hacia la OLT. |
| MPCP | Multi-Point Control Protocol; protocolo de coordinación de acceso. |
| LLID | Logical Link Identifier; identificador de enlace lógico. |
| FTTH | Fiber To The Home; fibra hasta el hogar. |
| Presupuesto óptico | Balance de potencia y pérdidas de un enlace óptico. |

## 15. Resumen

EPON es una tecnología de acceso mediante fibra óptica que utiliza Ethernet y una arquitectura punto a multipunto para conectar múltiples usuarios. Sus componentes principales son la OLT, la ODN, los splitters y las ONU.

La comunicación descendente se distribuye desde la OLT hacia las ONU. La comunicación ascendente requiere coordinación para que los equipos compartan el medio sin colisiones; para ello EPON utiliza MPCP.

La versión tradicional de EPON ofrece velocidades nominales de 1 Gbit/s tanto en downstream como en upstream. Esta capacidad se comparte entre los usuarios conectados al mismo puerto PON.

Para diseñar y mantener una red EPON es necesario comprender su arquitectura, la coordinación del acceso, las pérdidas ópticas y la compatibilidad entre equipos.

## 16. Autoevaluación

Responde las siguientes preguntas sin consultar el documento:

1. ¿Qué significa EPON?
2. ¿Qué organismo estandariza EPON?
3. ¿Qué función cumple la OLT?
4. ¿Qué función cumple una ONU?
5. ¿Qué trabajo realiza un splitter óptico?
6. ¿Cuál es la diferencia entre downstream y upstream?
7. ¿Para qué se utiliza MPCP?
8. ¿Qué representa LLID?
9. ¿Por qué la velocidad nominal de un puerto EPON no es una velocidad garantizada para cada usuario?
10. ¿Cuál es una diferencia importante entre EPON y GPON?

## 17. Fuentes de consulta

- [IEEE 802.3 — Ethernet](https://standards.ieee.org/standard/802_3-2022.html): familia de estándares Ethernet.
- [IEEE 802.3ah — Ethernet in the First Mile](https://standards.ieee.org/standard/802_3ah-2004.html): especificación original asociada a EPON.
- [RFC 4837 — Managed Objects of Ethernet Passive Optical Networks (EPON)](https://www.rfc-editor.org/rfc/rfc4837): conceptos de gestión de redes EPON.
- [The Fiber Optic Association (FOA)](https://www.thefoa.org/): materiales educativos sobre fibra óptica, instalación y pruebas.

---

**Ubicación recomendada en el repositorio:**

`04-medios-de-transmision/epon/01-fundamentos-de-epon.md`
