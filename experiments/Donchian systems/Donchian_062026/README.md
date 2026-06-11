## Donchian Systems


#### Evaluación Preliminar
**Esperanza matemática**
Esperanza = (% Win × Payoff) - % Loss

Con Prc_Stop = Prc_Profit = 0.10 el Payoff es 1:1. Si el sistema acierta más del 50% de los trades, la esperanza es positiva — hay ventaja estadística en las entradas independientemente de cualquier otra consideración. Esto es un test de entrada aislado — al igualar stop y profit target eliminamos la influencia de la gestión de la posición y medimos únicamente la calidad de la señal de entrada. Si el sistema no pasa este test con 1:1, no tiene sentido explorar salidas más sofisticadas.
Hay una implicación importante para los .md: este es el orden lógico de investigación — primero validas las entradas con 1:1, luego exploras las salidas. Las versiones v1 y v1.2 son el vehículo de esta evaluación; la v2 es el resultado de haber encontrado ventaja y decidir operarla en modo tendencial puro.


## Explicación sobre Filtro_ATR

### Hipótesis filtro de volatilidad: volatility breakout vs trend following
* Un Volatility Breakout busca una expansión de volatilidad tras una contracción. La lógica es: el mercado comprime energía durante un período de baja volatilidad y luego la libera en un movimiento brusco. Entrar durante la contracción (baja volatilidad) maximiza la probabilidad de capturar la expansión. Aquí el filtro de baja volatilidad es intuitivo y directo.

* Un Trend Following entra tarde por definición — espera a que la tendencia se confirme y luego se une a ella. El profesor reconoce que esto es "más dudoso" con el filtro de volatilidad porque si la tendencia ya ha comenzado, la volatilidad ya puede estar en expansión.

Sin embargo, su conclusión es que el filtro sigue siendo útil incluso en tendencial, y el razonamiento es sutil: si la volatilidad ya es alta cuando entras, el movimiento tendencial probablemente ya se ha desarrollado en gran parte. Entrar con alta volatilidad en un tendencial implica subirse a un tren que ya lleva velocidad — mayor riesgo de que el movimiento esté agotado. Entrar con baja volatilidad relativa, aunque parezca contradictorio, significa que el mercado aún no ha "gastado" el movimiento.
Esto conecta directamente con la asimetría largo/corto de v1.2 y v2:

* Largos con baja volatilidad (Condition1 = True): el mercado está tranquilo, el movimiento tendencial potencialmente no se ha desarrollado aún — entrada de mejor calidad
* Cortos con alta volatilidad (Not Condition1): la hipótesis es diferente para el lado corto — los movimientos bajistas tienden a ser más violentos y acompañados de expansión de volatilidad

**Filtro_ATR = 0 — filtro desactivado**
El sistema no evalúa la volatilidad en absoluto. Condition1 = True siempre. El sistema entra en largos en cualquier condición de mercado siempre que se cumpla la ruptura Donchian. No hay información sobre si el mercado está tranquilo o agitado — simplemente se ignora esa dimensión.

**Filtro_ATR > 0 y Condition1 = True — mercado tranquilo**
pascalCondition1 = TrueRange < AvgTrueRange(22)[1] * Filtro_ATR
Condition1 es True cuando el rango de la barra actual es menor que el ATR medio multiplicado por el factor. Mercado por debajo de su volatilidad habitual — tranquilo. Los largos entran aquí.

**Filtro_ATR > 0 y Condition1 = False — mercado agitado**
Condition1 es False cuando el rango actual es mayor que el ATR medio multiplicado por el factor. Mercado por encima de su volatilidad habitual — agitado. Los cortos entran aquí según la hipótesis del profesor.

### Donchian v1
### Donchian v1.2
### Donchian v2