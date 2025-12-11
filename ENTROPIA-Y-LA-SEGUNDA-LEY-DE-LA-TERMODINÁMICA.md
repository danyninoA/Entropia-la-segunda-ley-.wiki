La entropía es un concepto fundamental en la física y la termodinámica que describe el grado de desorden o dispersión de la energía en un sistema. Desde su introducción en el siglo XIX, la idea de entropía ha evolucionado y se ha extendido a otras áreas del conocimiento, como la teoría de la información, la química, la estadística e incluso la computación.

El concepto fue introducido por Rudolf Clausius en el siglo XIX. En su obra The Mechanical Theory of Heat, Clausius describe la entropía como una magnitud asociada al "equivalente transformado" del calor, señalando que en un ciclo termodinámico la entropía total nunca disminuye (Clausius, 1879, pp. 213–214). Esta idea sentó las bases de la Segunda Ley de la Termodinámica.

Más adelante, Ludwig Boltzmann dio una interpretación estadística al concepto. En su artículo de 1877, explica que la entropía está relacionada con la cantidad de microestados posibles de un sistema, lo que se expresa en su famosa fórmula 𝑆 = 𝑘*ln*𝑊 (Boltzmann, 1877/2015, p. 1973). Con esta idea, Boltzmann mostró que la entropía no solo trata sobre energía, sino también sobre probabilidad.

El concepto también trascendió a otras áreas. En 1948, Claude Shannon aplicó la idea de entropía a la teoría de la información, definiéndola como una medida de incertidumbre o sorpresa en un mensaje. En su artículo clásico, Shannon introduce la entropía como "una medida del contenido de información" basada en la probabilidad de cada símbolo (Shannon, 1948, p. 392).

En conjunto, estas visiones nos permiten entender la entropía como una herramienta fundamental para describir la evolución de los sistemas físicos, la distribución de la energía y la información, y la dirección natural de los procesos que ocurren en el universo.

Palabras clave: segunda ley, espontaneidad, energía, evolución

# Definiciones de Entropía
## Definición termodinámica 
- Definición
dispersión o distribución de energía
- Ejemplos de aplicación 

## Definición estadística
- Definición
La comprensión de la entropía se puede tomar desde la termodinámica estadística, ya que esta la interpreta desde la relación que hay entre los estados que se pueden observar (macroestados) y las configuraciones internas (microestados). Esta relación consiste en que el macroestado es un estado de equilibrio macroscopico el cual puede ser observado, mientras que el microestado son aquellos estados moleculares microscopicos que son compatible con el macroestado. Por lo que a cada estado de equilibrio macroscópico corresponde un gran número de microestados
Esta hipotesis, planteada por Boltzmann, se convierte en una medida de cuántos microestados existen para un macroestado determinado, esto porque la entropía de un sistema en un macroestado se relaciona con el número total de posibles microestados relevantes del sistema
<img width="275" height="183" alt="boltzmann" src="https://github.com/user-attachments/assets/261c1790-8893-40ef-b017-29b055f2010b" />
Donde W significa 'probabilidad' o multiplicidad.

La clave de la entropía es que el sistema siempre tenderá al estado que tenga la mayor cantidad de microestados posibles, lo que es sinónimo de desorden. Segun (__________), en el libro (_________, pg) Un aumento en el desorden termodinámico o desorden molecular, aumenta la entropía, ya que siempre es una forma de que el sistema se mueva a su estado más probable. Es por esto que la entropía es la medida del desorden o la aleatoriedad molecular, por lo tanto la entropía no es solo un concepto abstracto, sino una propiedad termodinámica que cuantifica la probabilidad de que un macroestado exista en función de las innumerables configuraciones moleculares (microestados) que lo componen.
- Ejemplos de aplicación 
Esto es util para la ingeniería de máquinas térmicas, en el diseño y análisis de motores, turbinas y centrales elécticas, ya que las máquinas térmicas convierten la energía térmica (calor) en trabajo útil y el aumento de la entropía durante el proceso representa la porción de la energía suministrada que se convierte en desorden (calor de desecho) y no puede convertirse en trabajo (energía utilizable), por lo que siempre se busca minimizar la entropía para maximizar su eficiencia.
En cuanto a la expansión de gases, el gas se expande porque la configuración molecular (microestado) de que las moléculas estén distribuidas por todo el volumen disponible tiene una multiplicidad (W) inmensamente mayor que la configuración confinada. El proceso es impulsado por la pura probabilidad, ya que el estado de desorden maximizado es el estado más probable.

## Definición de Shannon (calidad de la información)
La entropía, dentro del marco de la teoría de la información, mide el grado de imprevisibilidad o desorden inherente a una fuente de datos. Un valor de entropía más alto indica una mayor incertidumbre inicial, lo que a su vez significa que la observación de un resultado concreto de esa fuente proporciona, en promedio, una cantidad más significativa de conocimiento nuevo. Por ello, la entropía de Shannon se utiliza como una medida objetiva de la “calidad de la información” en muchos contextos científicos y de análisis de datos.

Aunque Shannon definió originalmente la entropía para comunicación de datos, su fórmula se usa hoy para evaluar qué tan “valiosa” o “rica” es una fuente de información en términos de incertidumbre y contenido informativo

_Shannon entropy_ cuantifica la incertidumbre media asociada con los posibles resultados de una variable aleatoria. Esta incertidumbre se interpreta como la cantidad de información que se puede obtener al conocer el resultado.

Para la muestra un botón, por eso:
- Ejemplos de aplicación 

**Entropía como indicador de calidad en datos de simulaciones físicas (flujo turbulento, dinámica de fluidos, etc.)**

En el campo de la simulación numérica de fluidos y otros sistemas físicos complejos, se necesita evaluar qué tan bien una simulación representa el comportamiento real del sistema. Una manera moderna y objetiva de hacerlo consiste en aplicar entropía de Shannon a los datos generados.

**Paso a paso:** 
1. ¿Qué problema están resolviendo los investigadores?:

Cuando se simulan fenómenos caóticos como turbulencia del aire, movimiento de fluidos en motores, mezcla de gases, formación de vórtices, entre otros, las simulaciones producen grandes cantidades de datos, los cuales no son todos de la misma calidad, lo cual abre paso a la incógnita: ¿Qué simulación presenta mejor la dinámica real del sistema?  

2. ¿Cómo entra la entropía?

La entropía de Shannon se puede calcular directamente a partir de: las velocidades locales del fluido, distribuciones de presión, vorticidad, energía turbulenta u otros parámetros físicos. Cada uno de estos parámetros puede considerarse como una "variable aleatoria" dentro de un conjunto de datos.

La fórmula: se aplica a la distribución estadística de ese parámetro.


![Formuula](https://github.com/user-attachments/assets/d9ca2e39-0b2a-40bb-9e95-e10da2ef92d9)

3. ¿Qué significa la entropía en ese contexto?








## Definición de Von Neumann (entrelazamiento de la información)
- Definición
- Ejemplos de aplicación 
## Definición de Bekenstein-Hawking (principio holográfico)
- Definición
- Ejemplos de aplicación 
# Segunda ley de la termodinámica
- Definición
- Ecuación
## Entropía del universo
## Entropía del sistema
## Entropía del entorno

# Referencias
> Clausius, R. (1879). The mechanical theory of heat (W. R. Browne, Trans.). London, Macmillan. (Trabajo original publicado en 1865).(pp. 213–214)        
https://acortar.link/0inG9v

> Boltzmann, L. (2015). On the relationship between the second law of the mechanical theory of heat and probability calculations. Entropy, 17(4). 1971–2009. (Trabajo original publicado en 1877). https://acortar.link/PXSYuJ

> Shannon, C. E. (1948). A mathematical theory of communication. Bell System Technical Journal, 27(3), 379–423. https://acortar.link/BF0EQ4