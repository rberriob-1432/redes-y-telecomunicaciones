# 02. Elementos de un sistema de transmisión

## 1. ¿Qué es un sistema de transmisión?

Un **sistema de transmisión** es el conjunto de elementos que permite transportar información desde un punto de origen hasta un punto de destino mediante un medio físico o inalámbrico.

La información puede ser voz, texto, imágenes, video o datos digitales. Para transportarla, el sistema utiliza señales que viajan a través de un canal de comunicación.

Un sistema de transmisión no es solamente el cable, la antena o la fibra óptica. También incluye los dispositivos que preparan, envían y reciben la señal.

## 2. Esquema general

Un modelo básico de transmisión está compuesto por los siguientes elementos:

```text
FUENTE DE INFORMACIÓN
        |
        v
    TRANSMISOR
        |
        v
 CANAL DE TRANSMISIÓN <---- RUIDO E INTERFERENCIAS
        |
        v
     RECEPTOR
        |
        v
      DESTINO
```

El recorrido puede explicarse así:

1. La fuente genera la información que se desea comunicar.
2. El transmisor prepara esa información y la convierte en una señal adecuada para el medio.
3. El canal transporta la señal.
4. El receptor capta la señal y procesa su contenido para recuperar la información.
5. El destino recibe o utiliza la información recuperada.

El ruido y las interferencias pueden afectar la señal mientras viaja por el canal.

## 3. Elementos principales

### 3.1. Fuente de información

La **fuente** es el origen del mensaje que se desea transmitir.

Puede ser una persona, un computador, un teléfono, una cámara, un sensor o cualquier dispositivo que genere información.

**Ejemplos:**

- Una persona que habla durante una llamada.
- Un computador que envía un archivo.
- Una cámara que transmite video.
- Un sensor que envía la temperatura medida.

La fuente genera el contenido, pero no necesariamente lo convierte en una señal apta para viajar por el canal. Esa preparación corresponde al transmisor.

### 3.2. Transmisor

El **transmisor** es el conjunto de componentes que prepara la información y la convierte en una señal apropiada para su transmisión.

Dependiendo de la tecnología utilizada, puede realizar funciones como:

- **Codificación:** representa la información mediante un código adecuado para transmitirla.
- **Modulación:** modifica una característica de una señal portadora para transportar información.
- **Amplificación:** aumenta el nivel de la señal cuando es necesario.
- **Conversión:** transforma la información o la señal de un formato a otro.
- **Adaptación:** ajusta la señal a las características del medio de transmisión.

No todos los transmisores realizan exactamente las mismas operaciones. Sus funciones dependen del sistema y de la tecnología.

**Ejemplo:** en un enlace de fibra óptica, el transmisor puede convertir señales eléctricas en pulsos de luz que representan los datos.

### 3.3. Canal o medio de transmisión

El **canal de transmisión** es el camino por el que viaja la señal desde el transmisor hasta el receptor.

Los medios se pueden clasificar en dos grandes grupos:

#### A. Medios guiados

La señal viaja por un medio físico que la guía.

Ejemplos:

- **Par trenzado:** formado por pares de conductores de cobre trenzados. Se utiliza ampliamente en redes Ethernet.
- **Cable coaxial:** contiene un conductor central, un aislante y una malla conductora. Se utiliza, entre otras aplicaciones, en televisión por cable y determinados sistemas de comunicaciones.
- **Fibra óptica:** utiliza luz para transportar información a través de fibras de vidrio o plástico. Permite enlaces de alta capacidad y largas distancias.

#### B. Medios no guiados

La señal se propaga por el espacio sin utilizar un cable como guía.

Ejemplos:

- Ondas de radio.
- Microondas.
- Comunicaciones por satélite.
- Redes inalámbricas, como Wi-Fi.

La elección del medio depende de factores como la distancia, la velocidad requerida, el costo, el entorno y la resistencia a interferencias.

### 3.4. Receptor

El **receptor** es el conjunto de componentes que capta la señal que llega por el canal y procesa su contenido para recuperar la información transmitida.

Según el sistema, puede realizar funciones como:

- **Filtrado:** reduce componentes no deseados de la señal.
- **Amplificación:** aumenta el nivel de una señal débil.
- **Demodulación:** recupera la información transportada por una señal modulada.
- **Decodificación:** interpreta el código utilizado durante la transmisión.
- **Conversión:** transforma la señal al formato que necesita el dispositivo de destino.

**Ejemplo:** en un enlace de fibra óptica, el receptor detecta los pulsos de luz y los convierte en señales eléctricas para que el equipo pueda procesar los datos.

### 3.5. Destino

El **destino** es el punto o dispositivo al que está dirigida la información.

Puede ser una persona, un computador, un servidor, un teléfono, una pantalla o un sistema de control.

Es importante distinguir entre el receptor y el destino:

- El receptor capta y procesa la señal para recuperar la información.
- El destino recibe o utiliza la información recuperada.

En algunos dispositivos, las funciones de receptor y destino pueden estar integradas en el mismo equipo.

## 4. Fenómenos que afectan la transmisión

Durante el recorrido por el canal, la señal puede sufrir alteraciones. Algunas de las más importantes son:

### 4.1. Ruido

El **ruido** es una perturbación no deseada que se suma a la señal y puede dificultar la recuperación de la información.

Puede originarse por componentes electrónicos, fenómenos naturales u otras fuentes.

### 4.2. Atenuación

La **atenuación** es la disminución de la potencia o intensidad de una señal a medida que se propaga por el medio.

En general, cuanto mayor es la distancia recorrida, mayor puede ser la pérdida de señal. Por eso algunos sistemas utilizan amplificadores o repetidores, según la tecnología.

### 4.3. Interferencia

La **interferencia** ocurre cuando otras señales o fuentes externas afectan la señal que se desea recibir.

Puede presentarse, por ejemplo, cuando varios dispositivos inalámbricos utilizan frecuencias cercanas o cuando equipos eléctricos generan perturbaciones electromagnéticas.

### 4.4. Distorsión

La **distorsión** es una modificación de la forma de la señal durante la transmisión. Puede alterar sus características y dificultar la interpretación correcta de la información.

## 5. Ejemplo práctico: transmisión de datos por fibra óptica

Supongamos que un computador envía información a un servidor mediante un enlace de fibra óptica.

1. **Fuente:** el computador genera los datos que se van a enviar.
2. **Transmisor:** el equipo de transmisión prepara los datos y convierte la señal eléctrica en señales ópticas.
3. **Canal:** la fibra óptica transporta los pulsos de luz.
4. **Receptor:** el equipo del extremo receptor detecta la señal óptica y la convierte en una señal que puede procesar electrónicamente.
5. **Destino:** el servidor recibe y utiliza los datos.

Durante el recorrido, la señal puede experimentar atenuación, ruido u otras alteraciones. El diseño del enlace debe considerar estos efectos para que la información llegue correctamente.

## 6. Diferencia entre los elementos

| Elemento | Función principal | Ejemplo |
|---|---|---|
| Fuente | Genera la información | Computador que envía un archivo |
| Transmisor | Prepara y envía la señal | Equipo óptico que genera pulsos de luz |
| Canal | Transporta la señal | Fibra óptica, cable de cobre o espacio libre |
| Receptor | Capta la señal y recupera la información | Equipo que detecta los pulsos ópticos |
| Destino | Recibe o utiliza la información | Servidor que recibe el archivo |

## 7. Ideas clave

- Un sistema de transmisión permite transportar información entre un origen y un destino.
- La fuente genera la información.
- El transmisor prepara la información y la convierte en una señal adecuada para el canal.
- El canal es el medio por el que viaja la señal.
- El receptor capta y procesa la señal para recuperar la información.
- El destino recibe o utiliza la información.
- El ruido, la atenuación, la interferencia y la distorsión pueden afectar la transmisión.
- Los medios de transmisión pueden ser guiados, como el cobre y la fibra óptica, o no guiados, como las ondas de radio.

## 8. Autoevaluación

Responde las siguientes preguntas sin consultar la explicación. Después, revisa tus respuestas y justifica cada una.

1. ¿Cuál es la función principal de la fuente de información?
2. ¿Qué elemento prepara la información para enviarla por el canal?
3. ¿Cuál de estos medios es guiado: Wi-Fi, fibra óptica o radio?
4. ¿Qué elemento capta la señal y procesa su contenido para recuperar la información?
5. ¿Qué fenómeno describe la pérdida de potencia de una señal durante su propagación?
6. ¿Cuál es la diferencia entre el receptor y el destino?
7. En una transmisión por fibra óptica, ¿qué tipo de señal se propaga por la fibra?
8. Menciona dos fenómenos que pueden afectar una señal durante la transmisión.

## 9. Glosario breve

- **Señal:** representación física de la información que puede transmitirse por un medio.
- **Canal:** camino o medio por el que se propaga una señal.
- **Codificación:** representación de información mediante un conjunto de reglas o símbolos.
- **Modulación:** proceso de modificar una señal portadora para transportar información.
- **Demodulación:** proceso de recuperar la información transportada por una señal modulada.
- **Atenuación:** disminución del nivel o potencia de una señal.
- **Interferencia:** afectación causada por otras señales o fuentes externas.
- **Ruido:** perturbación no deseada que afecta una señal.

---

**Ruta sugerida en el repositorio:**

`01-fundamentos-de-telecomunicaciones/elementos-de-comunicacion/02-elementos-del-sistema-de-transmision.md`
