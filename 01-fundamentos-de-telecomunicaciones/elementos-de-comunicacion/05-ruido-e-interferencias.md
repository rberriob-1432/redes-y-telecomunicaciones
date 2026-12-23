# Ruido e interferencias

## 1. Ruido
El **ruido** es una perturbación no deseada que se suma a la señal útil y puede dificultar la recuperación correcta de la información. Puede originarse en componentes electrónicos, fenómenos térmicos o fuentes externas.

## 2. Interferencia
La **interferencia** es la alteración de una señal causada por otras señales o emisiones electromagnéticas que afectan el sistema de comunicación.

## 3. Diferencias

| Concepto | Descripción |
|---|---|
| Ruido | Perturbación no deseada, a menudo aleatoria o propia de los componentes. |
| Interferencia | Perturbación asociada a otras señales o fuentes que afectan la comunicación. |

Ambos fenómenos pueden degradar la señal recibida.

## 4. Fuentes frecuentes
- **Ruido térmico:** movimiento aleatorio de cargas eléctricas debido a la temperatura.
- **Ruido impulsivo:** perturbaciones breves, por ejemplo, por conmutaciones eléctricas.
- **Interferencia electromagnética (EMI):** campos electromagnéticos de equipos o instalaciones cercanas.
- **Diafonía (crosstalk):** acoplamiento no deseado entre circuitos o pares de conductores.
- **Interferencia de radiofrecuencia:** emisiones que afectan la recepción de otra comunicación.

## 5. Efectos
Pueden provocar errores de bits, retransmisiones, reducción de velocidad efectiva, pérdida de paquetes, degradación de audio o vídeo e interrupciones del enlace.

## 6. Relación señal-ruido (SNR)
La **relación señal-ruido** compara la potencia de la señal útil con la potencia del ruido:

\[
SNR_{dB}=10\log_{10}\left(\frac{P_{señal}}{P_{ruido}}\right)
\]

Una SNR mayor suele facilitar la recuperación de la señal. La calidad también depende de la modulación, codificación, ancho de banda y otros factores.

## 7. Cómo reducir sus efectos
- Separar el cableado de datos de fuentes de interferencia cuando corresponda.
- Utilizar cables, conectores y categorías adecuados.
- Aplicar puesta a tierra y blindaje según las normas de instalación.
- Elegir canales inalámbricos menos congestionados.
- Utilizar filtros y técnicas de codificación apropiadas.
- Revisar conectores, empalmes y niveles de señal.

La solución debe partir de un diagnóstico; aplicar blindaje o filtros sin identificar la fuente puede no resolver el problema.

## 8. Ejemplo práctico
En Ethernet sobre par trenzado, una instalación deficiente o la cercanía a fuentes de ruido eléctrico puede aumentar los errores. En Wi-Fi, varias redes que comparten canal pueden competir por el medio y reducir el rendimiento.

## 9. Conceptos clave
- **Ruido:** perturbación no deseada.
- **Interferencia:** efecto de señales o fuentes externas.
- **EMI:** interferencia electromagnética.
- **Diafonía:** acoplamiento no deseado entre circuitos.
- **SNR:** relación entre potencia de señal y potencia de ruido.

## 10. Autoevaluación
1. ¿Qué es el ruido?
2. ¿Cómo se diferencia de la interferencia?
3. ¿Qué es la diafonía?
4. ¿Qué indica una SNR alta?
5. Menciona tres medidas para reducir interferencias.
