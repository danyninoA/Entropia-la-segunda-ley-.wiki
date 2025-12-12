La entropía es un concepto fundamental en la física y la termodinámica que describe el grado de desorden o dispersión de la energía en un sistema. Desde su introducción en el siglo XIX, la idea de entropía ha evolucionado y se ha extendido a otras áreas del conocimiento, como la teoría de la información, la química, la estadística e incluso la computación.

El concepto fue introducido por Rudolf Clausius en el siglo XIX. En su obra The Mechanical Theory of Heat, Clausius describe la entropía como una magnitud asociada al "equivalente transformado" del calor, señalando que en un ciclo termodinámico la entropía total nunca disminuye (Clausius, 1879, pp. 213–214). Esta idea sentó las bases de la Segunda Ley de la Termodinámica.

Más adelante, Ludwig Boltzmann dio una interpretación estadística al concepto. En su artículo de 1877, explica que la entropía está relacionada con la cantidad de microestados posibles de un sistema, lo que se expresa en su famosa fórmula 𝑆 = 𝑘*ln*𝑊 (Boltzmann, 1877/2015, p. 1973). Con esta idea, Boltzmann mostró que la entropía no solo trata sobre energía, sino también sobre probabilidad.

El concepto también trascendió a otras áreas. En 1948, Claude Shannon aplicó la idea de entropía a la teoría de la información, definiéndola como una medida de incertidumbre o sorpresa en un mensaje. En su artículo clásico, Shannon introduce la entropía como "una medida del contenido de información" basada en la probabilidad de cada símbolo (Shannon, 1948, p. 392).

En conjunto, estas visiones nos permiten entender la entropía como una herramienta fundamental para describir la evolución de los sistemas físicos, la distribución de la energía y la información, y la dirección natural de los procesos que ocurren en el universo.

Palabras clave: segunda ley, espontaneidad, energía, evolución

# Definiciones de Entropía
## Definición histórica y termodinámica
El físico Rudolf Clausius, en la década de 1850, introdujo por primera vez el término de "entropía", mientras estaba formulando su segunda ley de la termodinámica. Al ver que la energía en combustiones se perdía sin realizar trabajo aprovechable, definió a la entropía como una medida que abarca la cantidad de energía que no puede realizar algún trabajo útil en un proceso termodinámico. Es decir, una medida del desorden o dispersión de la energía en un sistema cerrado, la cual fluye espontáneamente de mayor a menor concentración. Clausius incluso postuló una fórmula para calcular la magnitud de la entropía:


Este concepto atrajo la atención de muchos otros científicos que dieron su propia definición a la entropía. La entropía se definió entonces termodinámicamente como una magnitud física que mide el desorden o la energía que no está disponible para realizar un trabajo útil en un sistema.

- Ejemplos de aplicación 
Un ejemplo cotidiano de esta definición sería la fusión o vaporización del agua, ya que la entropía aumenta porque el calor absorbido no se puede convertir en trabajo, y menos uno aprovechable.

## Definición estadística


La comprensión de la entropía se puede tomar desde la termodinámica estadística, ya que con esta hay una interpretación desde la relación que hay entre los estados que se pueden observar (macroestados) y las configuraciones internas (microestados). Esta relación consiste en que el macroestado es un estado de equilibrio macroscópico el cual puede ser observado, mientras que el microestado son aquellos estados moleculares microscópicos que son compatibles con el macroestado, por lo que a cada estado de equilibrio macroscópico corresponde un gran número de microestados.
Esta hipótesis, dada por Boltzmann se convierte en una medida de cuántos microestados existen para un macroestado determinado debido a que un sistema en un macroestado que se relaciona con el número total de posibles microestados relevantes del sistema, esto se puede ver con la formula:
 
<img width="275" height="183" alt="boltzmann" src="https://github.com/user-attachments/assets/4a6ccde7-d298-4dab-a5d4-8df6e9414cf6" />

Donde:
KB es constante de Boltzmann

ln es Logaritmo natural 

W es probabilidad o multiplicidad


En la entropía, el sistema siempre tenderá al estado que tenga la mayor cantidad de microestados posibles, lo que es tomado como sinónimo de desorden. Segun J.B. Jones, en el libro "Ingeniería Termodinámica" de 1997, un aumento en el desorden termodinámico o desorden molecular, aumenta la entropía, ya que siempre es una forma de que el sistema se mueva a su estado más probable. Por lo tanto, la entropía no es solo un concepto abstracto, sino una propiedad termodinámica que cuantifica la probabilidad de que un macroestado exista en función de las innumerables configuraciones moleculares (microestados) que lo componen.

- Ejemplos de aplicación 

En la ingeniería de máquinas térmicas hay una aplicación en diseño y análisis de motores, turbinas y centrales eléctricas ya que las máquinas térmicas convierten la energía térmica (calor) en trabajo útil y el aumento de la entropía durante el proceso representa la porción de la energía suministrada que se convierte en desorden (calor de desecho) y no puede convertirse en trabajo (energía utilizable).
Otro ejemplo es en la expansión de los gases. Hay una aplicación en la liberación de gases a presión, como puede ser el vaciado de un tanque de almacenamiento ya que si se abre una válvula, el gas fluirá espontáneamente del área de alta concentración (un macroestado de bajo W) a un área más grande de baja concentración (un macroestado de alto W). El proceso es impulsado por la pura probabilidad, ya que el estado de desorden maximizado es el estado más probable. 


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
La fórmula: 

![alt](data:image/jpeg;base64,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)

3. ¿Qué significa la entropía en ese contexto?

Esto significa, a mayor entropía los datos contienen más complejidad, más variabilidad, y capturan mejor la naturaleza caótica del fenómeno (por ejemplo, turbulencia real), y a menor entropía significa que los datos tienen menos variabilidad o que la simulación está sobreamortiguada o “suavizada”. La simulación puede estar perdiendo información física esencial.

4. ¿Por qué esto sirve como medida de calidad?

Porque un sistema físico real (por ejemplo, flujo turbulento experimental) tiene un cierto nivel natural de complejidad.

Entonces:

- Si la simulación tiene entropía similar a las mediciones experimentales es confiable.
- Si tiene entropía mayor puede estar introduciendo ruido numérico o inestabilidades.

Esto permite comparar dos modelos numéricos distintos, dos resoluciones diferentes, dos métodos de turbulencia, datos simulados vs datos reales.
 
Se puede concluir que la entropía funciona como un indicador robusto de qué simulación reproduce mejor la física del fenómeno. La simulación cuya entropía coincide más con la experimental es la que tiene mayor fidelidad, mayor riqueza informativa y menor pérdidad de detalles


## Definición de Von Neumann (entrelazamiento de la información)

En la teoría de la información suele abordarse como “entrelazamiento de la información” está estrechamente relacionado con el concepto matemático de información mutua, que es una medida de cuánta información se comparte entre dos partes de un sistema. Esta medida cuantifica la dependencia estadística entre variables o partes de un sistema y se usa tanto en contextos clásicos como cuánticos para describir cómo se correlacionan o entrelazan dos fuentes de información.

En física cuántica y teoría matemática de la información, este concepto se generalizó gracias al trabajo de John von Neumann. Él extendió la definición clásica de la entropía de Shannon para sistemas cuánticos, introduciendo lo que hoy se conoce como entropía de **Von Neumann**:

![repositoriio 4](https://github.com/user-attachments/assets/f05a6aef-2feb-42f8-b74a-770f7adc4250)

Esta entropía cuantifica cuánta información o incertidumbre está contenida en un estado cuántico descrito por una matriz de densidad 𝜌. A partir de esta definición, surgen medidas cuánticas de correlación como:
- Información mutua cuántica
- Entropía condicional cuántica 
- Entrelazamiento cuántico 

En conclusión, dos partes de un sistema están **“entrelazadas informativamente”** cuando conocer una de ellas permite predecir o reducir la incertidumbre sobre la otra, ya sea en un sistema estadístico clásico o en un sistema cuántico.

- Ejemplos de aplicación 

1. Física cuántica y teoría del entrelazamiento 

La entropía de von Neumann permite identificar cuándo dos partículas comparten un estado cuántico conjunto. Si la entropía del sistema total es menor que la suma de las entropías de cada parte, hay entrelazamiento cuántico, lo cual es esencial para: teleportación cuántica, computación cuántica, criptografía cuántica. 

2. Redes neuronales y neurociencia 

Un estudio reciente utilizó información mutua normalizada (NMI) para cuantificar la correlación estadística entre señales cerebrales registradas por espectroscopía funcional por infrarrojo cercano. Los investigadores analizaron la sincronía de actividad entre regiones cerebrales en adultos sanos y en niños con trastorno del espectro autista, y encontraron que los valores de NMI reflejaban diferencias claras entre los grupos, lo que indica que esta medida puede capturar cómo regiones distintas del cerebro comparten información en diferentes estados fisiológicos.

Un aumento de la información mutua indica sincronía funcional, útil para estudiar toma de decisiones, percepción sensorial, enfermedades como epilepsia entre otras. 

3. Información mutua para medir coexpresión directa entre genes

En análisis de datos de expresión génica, la información mutua cuantifica la dependencia estadística entre dos genes sin limitarse a correlaciones lineales. Esto significa que, a diferencia del coeficiente de Pearson, la información mutua puede detectar relaciones no lineales complejas entre patrones de expresión, lo cual es muy útil cuando dos genes se regulan entre sí de maneras no simples. 

Un ejemplo clásico de aplicación es construir redes de coexpresión donde cada par de genes está ligado si su información mutua excede un umbral determinado, interpretando así que los genes comparten información significativa sobre sus patrones de expresión.

## Definición de Bekenstein-Hawking 

Esta definición surgió desde la idea de que los agujeros negros son cuerpos celestes que irradian cantidades inminentes de energía, por lo tanto, son altamente termodinámicos y entran a cumplir las leyes de la termodinámica. Así es como se creó la conjetura donde la entropía al ser parte de la segunda ley necesita ser consistente y afectar lo que existe dentro de los agujeros negros; la base principal para definir que era la entropía en estos cuerpos tuvo un inicio desde la unión entre la relatividad general, la entropía definida por Shannon y la física cuántica, donde se relacionan las unidades de información (bits) probables que tiene un agujero negro para capturar o no una partícula y el área del horizonte.

Su nombre se debe al descubrimiento contemporáneo entre Jacob David Bekenstein y Stephen Hawking, cuando ambos concluyeron que “la entropía de un agujero negro es directamente proporcional al área de su horizonte de eventos” (Delgado J., 2024, p.13) con las siguientes formulas: 

Bekenstein:

<img width="428" height="147" alt="image" src="https://github.com/user-attachments/assets/88156939-91d3-46a9-96ad-17243689332d" />

Hawking:

<img width="274" height="139" alt="image" src="https://github.com/user-attachments/assets/e193a7b1-0d30-40fc-80c8-797e685f44b9" />

- Ejemplos de aplicación 

Puede ser aplicada en la física cuántica para comprender una parte del comportamiento de los cuásares, como funciona la radiación de Howking con sus parejas partícula-antipartícula y la energía liberada, dar un comienzo al principio holográfico, analizar la posibilidad de perdida de información que existe cuando los agujeros negros capturan partículas. Sin embargo, su mayor paradigma es ser una de las raíces más importantes para la mecánica cuántica moderna.

# Segunda ley de la termodinámica
La segunda ley de la termodinámica es aquella que condiciona la direccionalidad que tienen los procesos y su irreversibilidad. Dicta que aquellas reacciones regidas por el cambio positivo¹ de la entropía usualmente son espontaneas y solo tienen una dirección en la que pueden ocurrir de forma natural y sin alguna acción externa al sistema. La mayoría de las veces se denota con el ejemplo de que la temperatura entre dos objetos de energías diferentes siempre se distribuirá desde aquel que tenga mayor temperatura al que tenga menos y el sistema nunca podrá revertirse, puesto que esa situación seria antinatural. 

La formula para poder conocer cual es ese cambia varia dependiendo del sistema que estemos usando, sin embargo, como función general y en casos reversibles se expresa con la siguiente ecuación diferencial: 

<img width="400" height="131" alt="image" src="https://github.com/user-attachments/assets/f34b8b1e-e63c-49aa-8730-963ef677b575" />

“Para calcular el cambio de entropía en un proceso finito, se debe reconocer que en el caso general T no es constante. Si dQ es el calor transferido cuando el sistema se encuentra a una temperatura T” (Universidad de concepción, s.f., p. 445)

## Entropía del universo
## Entropía del sistema

La Entropía del sistema (J/K) es el cambio en la propiedad termodinámica que mide la dispersión de la energía interna de un sistema a una temperatura específica. En la termodinámica clásica, introducida por Clausius, el cambio de entropía se define en términos de calor y temperatura para un proceso reversible
El cambio de entropía de un sistema es el cociente entre el calor reversible absorbido o liberado y la temperatura absoluta a la que ocurre la transferencia:

<img width="143" height="71" alt="Sistema" src="https://github.com/user-attachments/assets/e13ea01d-2cb5-4cfa-8a0a-3717cf7bb9cc" />

La entropía de sistema es una función de estado, lo que significa que el cambio de entropía depende únicamente de las condiciones iniciales y finales del sistema, no del camino que se haya seguido para pasar de un estado a otro. El cambio de entropía del sistema es un componente clave para determinar si un proceso físico o químico es espontáneo (es decir, si puede ocurrir sin intervención externa), aunque no es el único factor que lo define.

## Entropía del entorno
La entropía del entorno es la medida del desorden que se dispersa en el ambiente adyacente a un sistema termodinámico. Esto es causado principalmente por el flujo de calor ejercido por o hacia el sistema (si un sistema libera calor, el entorno lo absorbe, lo que aumenta su desorden y por ende su entropía). Esta definición es fundamental en la segunda ley de la termodinámica, ya que hace parte de la entropía total del universo, donde dicha entropía total, tiende a aumentar en procesos espontáneos.
# Referencias
> Anónimo, (2020). ¿Qué son los agujeros negros y por qué es importante estudiarlos?. Periódico UNAL. Recuperado de:https://periodico.unal.edu.co/articulos/que-son-los-agujeros-negros-y-por-que-es-importante-estudiarlos/#:~:text=En%201915%20Albert%20Einstein%20planteó%20la%20teoría,de%20las%20partículas%20como%20lo%20hacemos%20hoy.

> Boltzmann, L. (2015). On the relationship between the second law of the mechanical theory of heat and probability calculations. Entropy, 17(4). 1971–2009. (Trabajo original publicado en 1877). https://acortar.link/PXSYuJ

> Clausius, R. (1879). The mechanical theory of heat (W. R. Browne, Trans.). London, Macmillan. (Trabajo original publicado en 1865).(pp. 213–214)        
https://acortar.link/0inG9v

> Delgado, J. C. (2024). Entropía Bekenstein-Hawking: una conexión entre la teoría de la información y la termodinámica. Recuperado de: https://repositorio.unal.edu.co/handle/unal/86367

> Jones, J. B. (1997). Ingeniería termodinámica. (Primera edición). PRENTICE-HALL HISPANOAMERICANA, S.A. 

> Lopez, A.(2012). Análisis mutltifractal y modelación de la precipitación. Universidad autónoma de Querétaro. Recuperado de:file:///C:/Users/Daniela/Downloads/PDF%201%20repositorio%20(1).pdf

> Shannon, C. E. (1948). A mathematical theory of communication. Bell System Technical Journal, 27(3), 379–423. https://acortar.link/BF0EQ4

> Smith, J. M., Van Ness, H. C., & Abbott, M. M. (2018). Introducción a la Termodinámica en Ingeniería Química (Octava edición). McGraw-Hill.

> Universidad de concepción, (s.f.), CAPITULO 15. SEGUNDA LEY DE LA TERMODINAMICA Y ENTROPIA. Recuperado de : https://www2.udec.cl/~jinzunza/fisica/cap15.pdf