# Deriv Bot — Estrategia RSI para Volatility 75 (1s)

Estrategia completa e importable para el **Bot Builder de Deriv** ([bot.deriv.com](https://bot.deriv.com)), construida a partir de los parámetros iniciales: mercado **Volatility 75 (1s) Index**, tipo de operación **Rise/Fall**, duración **1 tick** e inversión **1 USD**.

## ⚠️ Advertencia de riesgo

- Los índices sintéticos y los contratos de 1 tick son de **altísimo riesgo**: el resultado de cada operación individual es prácticamente aleatorio y el pago es menor que la pérdida potencial.
- El RSI (ni ningún indicador) **no garantiza resultados**. Esta estrategia es un punto de partida educativo, no un sistema rentable comprobado.
- **Usa siempre primero la cuenta demo** (como la de 10,000 USD virtuales que aparece en tu captura) antes de considerar dinero real.
- Nunca operes con dinero que no puedas permitirte perder.

## Qué hace la estrategia

| Sección del bot | Comportamiento |
|---|---|
| 1. Parámetros de operación | Volatility 75 (1s) Index (`1HZ75V`), Rise/Fall, contrato "Ambos", vela de 1 minuto, reinicio en caso de error activado. |
| 2. Condiciones de compra | Calcula el **RSI** sobre los cierres de las velas de 1 minuto. Si RSI < 30 (sobreventa) compra **Rise**; si RSI > 70 (sobrecompra) compra **Fall**. En zona neutra no compra y espera al siguiente tick. |
| 3. Condiciones de venta | Vacío: los contratos de 1 tick expiran solos. |
| 4. Reiniciar condiciones | Acumula la ganancia/pérdida de cada contrato. Si la ganancia acumulada llega al **take profit** o la pérdida al **stop loss**, notifica y **se detiene**; en caso contrario vuelve a operar. |

La inversión es **fija** (sin martingala): el riesgo por operación es constante.

## Cómo importarla

1. Descarga el archivo [`estrategia-rsi-v75.xml`](estrategia-rsi-v75.xml) a tu dispositivo.
2. Abre [bot.deriv.com](https://bot.deriv.com/#bot_builder) y entra al **Creador de bots**.
3. En la barra de herramientas, toca el icono de **carpeta (Importar)** y selecciona **Local**.
4. Elige el archivo `estrategia-rsi-v75.xml`.
5. Verifica que los bloques carguen sin errores y pulsa **Ejecutar**.

## Parámetros ajustables

Todos están en la sección **"Ejecute una vez al inicio"** del bloque de parámetros; cambia el número del bloque correspondiente sin tocar el resto de la lógica:

| Variable | Valor por defecto | Qué controla |
|---|---|---|
| `INVERSION` | 1 (USD) | Monto fijo invertido en cada operación. |
| `TAKE_PROFIT` | 5 (USD) | Ganancia acumulada a la que el bot se detiene. |
| `STOP_LOSS` | 10 (USD) | Pérdida acumulada máxima antes de detenerse. |
| `RSI_PERIODO` | 14 | Número de velas usadas para calcular el RSI. |
| `RSI_SOBRECOMPRA` | 70 | Nivel de RSI por encima del cual compra **Fall**. |
| `RSI_SOBREVENTA` | 30 | Nivel de RSI por debajo del cual compra **Rise**. |

Sugerencias:

- Mantén el `STOP_LOSS` en una fracción pequeña de tu saldo (1–2 %).
- Si el bot opera muy poco, acerca los niveles (p. ej. 65/35); si opera demasiado, sepáralos (p. ej. 75/25).
- La duración (1 tick) y la moneda se cambian en la sección **"Operar opciones"** del mismo bloque.

## Notas

- El símbolo `1HZ75V` corresponde a **Volatility 75 (1s) Index**; no lo confundas con `R_75` (Volatility 75 Index clásico, sin el "(1s)").
- Mientras el RSI está en zona neutra (entre 30 y 70) el bot queda "esperando condiciones de compra": es normal que pase tiempo sin operar.
- El contador de ganancia (`ganancia_total`) se reinicia cada vez que ejecutas el bot de nuevo.
