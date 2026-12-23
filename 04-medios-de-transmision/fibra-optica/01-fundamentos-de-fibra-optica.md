# Fibra óptica

## 1. ¿Qué es la fibra óptica?

La fibra óptica es un medio de transmisión que transporta información mediante pulsos de luz a través de filamentos muy delgados de vidrio o plástico.

A diferencia de los cables de cobre, que transmiten señales eléctricas, la fibra óptica utiliza señales luminosas. Esta tecnología permite transmitir grandes cantidades de información, con bajas pérdidas y sin sufrir interferencias electromagnéticas como las que afectan a los medios eléctricos.

**Ejemplo:** en una conexión de Internet por fibra óptica, los datos se convierten en señales luminosas, viajan por el cable y se convierten nuevamente en señales que los equipos pueden procesar.

## 2. ¿Cómo funciona?

Su funcionamiento se basa en el fenómeno físico conocido como **reflexión interna total**. El núcleo de la fibra tiene un índice de refracción mayor que el revestimiento. Bajo las condiciones adecuadas, la luz permanece confinada dentro del núcleo mientras avanza por la fibra.

El proceso general de transmisión es:

1. Un equipo genera la información que se desea transmitir.
2. Un transmisor óptico convierte los datos en señales luminosas.
3. La luz se propaga por el núcleo de la fibra.
4. Un receptor óptico detecta la señal luminosa.
5. El receptor convierte la señal en información que el equipo de destino puede procesar.

**Esquema básico:**

```text
Fuente de información
        |
        v
Transmisor óptico
        |
        v
Fibra óptica (canal)
        |
        v
Receptor óptico
        |
        v
Destino
```

## 3. Estructura de una fibra óptica

Una fibra óptica y el cable que la contiene están formados por diferentes capas y elementos.

| Elemento | Función |
|---|---|
| Núcleo (*core*) | Región central por la que se propaga la luz. |
| Revestimiento (*cladding*) | Rodea el núcleo y ayuda a mantener la luz confinada. |
| Recubrimiento (*coating*) | Protege la fibra de daños físicos, humedad y pequeñas agresiones. |
| Elementos de refuerzo | Aportan resistencia mecánica al cable. |
| Cubierta exterior | Protege el conjunto frente a las condiciones del entorno. |

**Importante:** el núcleo y el revestimiento forman la fibra óptica. Los demás elementos son parte de la construcción y protección del cable.

## 4. Tipos de fibra óptica

Las dos categorías principales utilizadas en comunicaciones son la fibra monomodo y la fibra multimodo.

### 4.1. Fibra monomodo (SM)

- Tiene un núcleo de aproximadamente 9 micrómetros (μm) en diseños habituales.
- Permite la propagación de un modo óptico.
- Es adecuada para enlaces de larga distancia.
- Se utiliza ampliamente en redes de operadores, telecomunicaciones y conexiones entre ciudades.

### 4.2. Fibra multimodo (MM)

- Tiene núcleos habituales de 50 μm o 62,5 μm.
- Permite la propagación de varios modos ópticos.
- Se utiliza principalmente en distancias más cortas.
- Es frecuente en centros de datos y redes locales.

| Característica | Monomodo | Multimodo |
|---|---|---|
| Diámetro de núcleo habitual | Aproximadamente 9 μm | 50 μm o 62,5 μm |
| Propagación | Un modo | Varios modos |
| Aplicación habitual | Larga distancia | Distancias cortas |
| Usos comunes | Redes de operadores y enlaces troncales | Centros de datos y redes locales |

La elección no depende únicamente de la distancia. También influyen la velocidad requerida, los transceptores, el presupuesto óptico y el diseño de la instalación.

## 5. Ventajas y desventajas

### Ventajas

- **Gran capacidad:** permite transportar grandes cantidades de información.
- **Baja atenuación:** puede cubrir distancias extensas con pérdidas reducidas.
- **Inmunidad electromagnética:** no es afectada directamente por interferencias electromagnéticas externas.
- **Aislamiento eléctrico:** la fibra no transporta corriente eléctrica por su núcleo.
- **Seguridad y privacidad física:** no irradia señales electromagnéticas como un conductor eléctrico, aunque esto no sustituye los controles de ciberseguridad.

### Desventajas

- **Instalación especializada:** requiere herramientas, materiales y personal capacitado.
- **Reparación técnica:** los cortes y daños suelen necesitar equipos específicos.
- **Fragilidad ante esfuerzos indebidos:** puede dañarse por aplastamiento, tensión o curvaturas excesivas.
- **Conectores y empalmes delicados:** requieren alineación, limpieza y procedimientos adecuados.
- **Equipos ópticos:** se necesitan transmisores, receptores y transceptores compatibles.

## 6. Fenómenos que afectan la transmisión

Aunque la fibra óptica permite transmitir información a grandes distancias, existen fenómenos que pueden afectar la calidad de la señal.

| Fenómeno | Explicación |
|---|---|
| Atenuación | Pérdida de potencia de la señal luminosa durante su recorrido. |
| Dispersión | Ensanchamiento de los pulsos luminosos, que puede dificultar la recepción de los datos. |
| Curvaturas | Los dobleces excesivos pueden provocar pérdidas de potencia o daños en la fibra. |
| Suciedad en conectores | El polvo y la contaminación pueden generar pérdidas o reflexiones. |
| Empalmes defectuosos | Una unión incorrecta puede introducir pérdidas adicionales. |

La atenuación suele expresarse en **decibelios por kilómetro (dB/km)**. Para evaluar un enlace completo también se consideran las pérdidas de conectores, empalmes y otros componentes.

## 7. Longitudes de onda utilizadas

Las comunicaciones ópticas utilizan determinadas longitudes de onda, expresadas normalmente en nanómetros (nm).

| Longitud de onda | Uso habitual |
|---|---|
| 850 nm | Sistemas multimodo. |
| 1310 nm | Sistemas monomodo. |
| 1490 nm | Redes de acceso óptico, como algunas implementaciones GPON. |
| 1550 nm | Sistemas monomodo y transmisión de larga distancia. |

Estas son referencias habituales, no una lista exclusiva. La longitud de onda depende de la tecnología, el estándar y los equipos utilizados.

## 8. Conectores y empalmes

Para instalar una red de fibra óptica es necesario conectar cables a los equipos y, en ocasiones, unir dos segmentos de fibra.

### 8.1. Conector SC

Es un conector de acoplamiento mediante inserción. Se utiliza en distintas instalaciones de redes ópticas.

### 8.2. Conector LC

Es un conector compacto, frecuente en equipos de red, transceptores y centros de datos.

### 8.3. Empalme por fusión

Une dos fibras mediante un proceso que funde sus extremos. Una fusionadora alinea las fibras y utiliza un arco eléctrico para realizar la unión.

### 8.4. Empalme mecánico

Alinea y mantiene unidos dos extremos de fibra mediante un dispositivo mecánico. No funde el vidrio.

**Diferencia importante:** un conector permite conectar y desconectar una fibra de un equipo o panel. Un empalme une dos fibras de manera permanente o semipermanente, según el método utilizado.

## 9. Equipos utilizados para trabajar con fibra óptica

| Equipo | Función |
|---|---|
| OTDR (*Optical Time-Domain Reflectometer*) | Analiza el enlace y ayuda a localizar eventos, empalmes, pérdidas y posibles fallos a lo largo de la fibra. |
| Medidor de potencia óptica | Mide la potencia de la señal luminosa recibida. |
| Fuente de luz óptica | Genera una señal conocida para realizar mediciones de pérdida junto con un medidor de potencia. |
| Fusionadora | Alinea y une dos extremos de fibra mediante fusión. |
| Microscopio o inspector de conectores | Permite inspeccionar la limpieza y el estado de las caras de los conectores. |
| Localizador visual de fallos (VFL) | Inyecta luz visible para ayudar a identificar cortes o problemas en determinados tramos cortos. |

**Precaución:** nunca se debe mirar directamente dentro de una fibra o conector. La señal óptica puede ser invisible y causar daños oculares. Se deben seguir los procedimientos de seguridad y utilizar instrumentos adecuados.

## 10. Aplicaciones de la fibra óptica

### 10.1. Internet FTTH

FTTH significa *Fiber To The Home* (fibra hasta el hogar). La fibra llega hasta la vivienda o el edificio del usuario y permite ofrecer servicios de Internet de alta capacidad.

### 10.2. Cables submarinos

Conectan países y continentes y transportan una gran parte del tráfico internacional de datos.

### 10.3. Centros de datos

Interconectan servidores, almacenamiento, switches y otros equipos que necesitan enlaces de alta capacidad.

### 10.4. Redes troncales

Transportan grandes volúmenes de información entre ciudades, regiones y redes de operadores.

### 10.5. Redes empresariales y campus

Se utilizan para conectar edificios, plantas y cuartos de comunicaciones cuando se necesitan distancias mayores o mayor capacidad que la que ofrecen ciertos enlaces de cobre.

## 11. Arquitectura FTTH: OLT, splitter y ONT

En una red FTTH basada en tecnologías PON (*Passive Optical Network*) pueden encontrarse estos componentes:

| Componente | Función |
|---|---|
| OLT (*Optical Line Terminal*) | Equipo del proveedor que controla y administra la comunicación óptica hacia los usuarios. |
| ODN (*Optical Distribution Network*) | Red de distribución óptica que incluye fibras, conectores, empalmes y divisores pasivos. |
| Splitter óptico | Divide la señal óptica entre varias salidas, de acuerdo con el diseño de la red. |
| ONT (*Optical Network Terminal*) | Equipo instalado en las instalaciones del usuario que termina el enlace óptico y entrega la conexión al equipo de red local. |

**Esquema simplificado:**

```text
Red del proveedor
       |
       v
      OLT
       |
       v
Fibra de alimentación
       |
       v
Splitter óptico
   /    |    \
  /     |     \
 v      v      v
ONT    ONT    ONT
 |      |      |
 v      v      v
Router Router Router
```

La arquitectura exacta puede variar según el operador y la tecnología PON utilizada.

## 12. Normas y estándares importantes

Los estándares permiten definir características técnicas y asegurar la interoperabilidad de equipos y redes.

- **ITU-T G.652:** especifica características de fibras y cables ópticos monomodo ampliamente utilizados.
- **ITU-T G.654:** especifica características de fibras monomodo diseñadas para determinadas aplicaciones de larga distancia.
- **ITU-T G.984:** familia de recomendaciones asociadas a GPON.
- **IEEE 802.3:** familia de estándares Ethernet, que incluye distintas tecnologías de transmisión sobre fibra óptica.

Para consultar las especificaciones vigentes, se recomienda acudir a los organismos oficiales:

- [ITU-T — Recomendaciones](https://www.itu.int/rec/T-REC-G)
- [IEEE Standards](https://standards.ieee.org/)
- [The Fiber Optic Association (FOA)](https://www.thefoa.org/)

## 13. Ejemplo práctico: conexión de Internet por fibra óptica

En una conexión FTTH:

1. El proveedor transmite los datos desde su infraestructura.
2. La señal llega a un equipo OLT.
3. Pasa por la red de distribución óptica y, cuando corresponde, por divisores ópticos.
4. Llega a la ONT instalada en la vivienda.
5. La ONT convierte la señal óptica para entregar conectividad al router.
6. El usuario accede a Internet mediante sus dispositivos.

Este ejemplo muestra cómo la fibra óptica forma parte de una infraestructura completa: no basta con el cable, también se necesitan equipos de transmisión, distribución, recepción y gestión.

## 14. Conceptos clave

| Concepto | Definición breve |
|---|---|
| FTTH | Fibra óptica hasta el hogar. |
| OLT | Equipo terminal óptico del proveedor. |
| ONT | Equipo terminal óptico del usuario. |
| ODN | Red de distribución óptica. |
| Splitter | Dispositivo pasivo que divide una señal óptica entre varias salidas. |
| Atenuación | Pérdida de potencia de la señal óptica. |
| OTDR | Instrumento para analizar un enlace óptico. |
| Monomodo | Fibra que permite la propagación de un modo óptico. |
| Multimodo | Fibra que permite la propagación de varios modos ópticos. |
| Empalme | Unión de dos fibras. |
| Conectorización | Terminación de una fibra mediante conectores. |
| Longitud de onda | Distancia entre dos puntos equivalentes consecutivos de una onda; se expresa habitualmente en nm para estos sistemas. |

## 15. Resumen

La fibra óptica es un medio de transmisión que utiliza luz para transportar información. Está formada por un núcleo y un revestimiento, protegidos por otras capas en el cable. Sus dos tipos principales son monomodo y multimodo, cada uno con aplicaciones diferentes.

Su capacidad, baja atenuación e inmunidad a interferencias electromagnéticas la convierten en una tecnología esencial para Internet, redes troncales, centros de datos y telecomunicaciones. Para instalarla y mantenerla correctamente es necesario conocer sus conectores, empalmes, equipos de medición y estándares.

## 16. Autoevaluación

Responde las siguientes preguntas sin consultar el documento. Después verifica tus respuestas.

1. ¿Qué tipo de señal transporta la información dentro de una fibra óptica?
2. ¿Qué fenómeno físico permite confinar la luz dentro del núcleo?
3. ¿Cuál es la diferencia principal entre fibra monomodo y multimodo?
4. ¿Qué función cumple el revestimiento (*cladding*)?
5. ¿Qué significa atenuación y en qué unidad suele expresarse?
6. ¿Para qué se utiliza un OTDR?
7. ¿Cuál es la diferencia entre un conector y un empalme?
8. ¿Qué función cumple un splitter óptico en una red FTTH?
9. ¿Cuál es la función de la OLT y de la ONT?
10. ¿Por qué la fibra óptica es inmune a las interferencias electromagnéticas externas?

## 17. Fuentes para profundizar

- [ITU-T — Recomendaciones de la serie G](https://www.itu.int/rec/T-REC-G): estándares de sistemas y medios de transmisión.
- [The Fiber Optic Association (FOA)](https://www.thefoa.org/): materiales educativos sobre fibra óptica, instalación, pruebas y mantenimiento.
- [IEEE Standards Association](https://standards.ieee.org/): estándares de comunicaciones y redes, incluida la familia Ethernet.

---

**Ubicación recomendada en el repositorio:**

`04-medios-de-transmision/fibra-optica/01-fundamentos-de-fibra-optica.md`
