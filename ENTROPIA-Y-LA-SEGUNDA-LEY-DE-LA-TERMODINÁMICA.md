La entropía es un concepto fundamental en la física y la termodinámica que describe el grado de desorden o dispersión de la energía en un sistema. Desde su introducción en el siglo XIX, la idea de entropía ha evolucionado y se ha extendido a otras áreas del conocimiento, como la teoría de la información, la química, la estadística e incluso la computación.

El concepto fue introducido por Rudolf Clausius en el siglo XIX. En su obra The Mechanical Theory of Heat, Clausius describe la entropía como una magnitud asociada al "equivalente transformado" del calor, señalando que en un ciclo termodinámico la entropía total nunca disminuye (Clausius, 1879, pp. 213–214). Esta idea sentó las bases de la Segunda Ley de la Termodinámica.

Más adelante, Ludwig Boltzmann dio una interpretación estadística al concepto. En su artículo de 1877, explica que la entropía está relacionada con la cantidad de microestados posibles de un sistema, lo que se expresa en su famosa fórmula 𝑆 = 𝑘*ln*𝑊 (Boltzmann, 1877/2015, p. 1973). Con esta idea, Boltzmann mostró que la entropía no solo trata sobre energía, sino también sobre probabilidad.

El concepto también trascendió a otras áreas. En 1948, Claude Shannon aplicó la idea de entropía a la teoría de la información, definiéndola como una medida de incertidumbre o sorpresa en un mensaje. En su artículo clásico, Shannon introduce la entropía como "una medida del contenido de información" basada en la probabilidad de cada símbolo (Shannon, 1948, p. 392).

En conjunto, estas visiones nos permiten entender la entropía como una herramienta fundamental para describir la evolución de los sistemas físicos, la distribución de la energía y la información, y la dirección natural de los procesos que ocurren en el universo.

Palabras clave: segunda ley, espontaneidad, energía, evolución

# Definiciones de Entropía
## Definición histórica y termodinámica
El físico Rudolf Clausius, en la década de 1850, introdujo por primera vez el término de "entropía", mientras estaba formulando su segunda ley de la termodinámica. Al ver que la energía en combustiones se perdía sin realizar trabajo aprovechable, definió a la entropía como una medida que abarca la cantidad de energía que no puede realizar algún trabajo útil en un proceso termodinámico. Es decir, una medida del desorden o dispersión de la energía en un sistema cerrado, la cual fluye espontáneamente de mayor a menor concentración. 
Este concepto atrajo la atención de muchos otros científicos que dieron su propia definición a la entropía. La entropía se definió entonces termodinámicamente como una magnitud física que mide el desorden o la energía que no está disponible para realizar un trabajo útil en un sistema.

<img width="169" height="94" alt="Captura" src="https://github.com/user-attachments/assets/c03849a2-d455-47c2-b966-85595e61f921" />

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

![entroo 0](https://github.com/user-attachments/assets/9eec62b1-99da-4d00-bc66-e6a407118488)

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

El universo es un sistema aislado que por sí solo explica los diferentes procesos que pasan dentro de él, porque cuenta con varios sistemas aislados internos que tienen alrededores, sin embargo, el propio universo no cuenta con algún alrededor. Por eso la entropía del sistema no se calcula con la transferencia de energía ni el cambio de entropía, y esto se ve expresado en el libro _Thermodynamics: an engineering approach_ donde Çengel Y., et all, explican que al ser estos dos conceptos iguales, la transferencia es igual a cero y eso significa que “the entropy of an isolated system during a process always increases or, in the limiting case of a reversible process, remains constant”[la entropía de un sistema aislado durante un proceso siempre aumenta o en el caso límite de un proceso reversible, se mantiene constante] (2019, p.329). Lo cual describe el Principio de aumento de la entropía al ser el universo únicamente irreversible, por lo que cada vez será mayor. Y eso se muestra con la siguiente formula: 

<img width="580" height="83" alt="image" src="https://github.com/user-attachments/assets/32fe629b-55c9-411c-8b92-e983fb78ba43" />

Aun así una aclaración que realizan los autores del libro, es que no se deben confundir el cambio de la entropía con la entropía generada, puesto que la primera si puede tomar valores negativos.

## Entropía del sistema

La Entropía del sistema (J/K) es el cambio en la propiedad termodinámica que mide la dispersión de la energía interna de un sistema a una temperatura específica. En la termodinámica clásica, introducida por Clausius, el cambio de entropía se define en términos de calor y temperatura para un proceso reversible
El cambio de entropía de un sistema es el cociente entre el calor reversible absorbido o liberado y la temperatura absoluta a la que ocurre la transferencia:

<img width="143" height="71" alt="Sistema" src="https://github.com/user-attachments/assets/e13ea01d-2cb5-4cfa-8a0a-3717cf7bb9cc" />

La entropía de sistema es una función de estado, lo que significa que el cambio de entropía depende únicamente de las condiciones iniciales y finales del sistema, no del camino que se haya seguido para pasar de un estado a otro. El cambio de entropía del sistema es un componente clave para determinar si un proceso físico o químico es espontáneo², aunque no es el único factor que lo define.

## Entropía del entorno
La entropía del entorno es la medida del desorden que se dispersa en el ambiente adyacente a un sistema termodinámico. Esto es causado principalmente por el flujo de calor ejercido por o hacia el sistema³. Esta definición es fundamental en la segunda ley de la termodinámica, ya que hace parte de la entropía total del universo, donde dicha entropía total, tiende a aumentar en procesos espontáneos.

# Notas finales

¹ La entropía aumenta y las partículas buscan estar en su estado natural el cual usualmente es el más probable y aleatorio para acercarse al equilibrio. 

²si puede ocurrir sin intervención externa

³si un sistema libera calor, el entorno lo absorbe, lo que aumenta su desorden y por ende su entropía

# Referencias
> Anónimo, (2020). ¿Qué son los agujeros negros y por qué es importante estudiarlos?. Periódico UNAL. Recuperado 
                       de:https://periodico.unal.edu.co/articulos/que-son-los-agujeros-negros-y-por-que-es-importante-
                       estudiarlos/#:~:text=En%201915%20Albert%20Einstein%20planteó%20la%20teoría,de%20las%20partículas%20como%20lo
                       %20hacemos%20hoy.

> Boltzmann, L. (2015). On the relationship between the second law of the mechanical theory of heat and probability calculations. Entropy, 17(4). 1971–2009. (Trabajo original publicado en 1877). https://acortar.link/PXSYuJ

> Butte, A. J., & Kohane, I. S. (2000). Mutual information relevance networks: functional genomic clustering using pairwise entropy measurements. Pacific Symposium on Biocomputing. Pacific Symposium on Biocomputing, 418–429. https://doi.org/10.1142/9789814447331_0040

> Clausius, R. (1879). The mechanical theory of heat (W. R. Browne, Trans.). London, Macmillan. (Trabajo original publicado en 1865).(pp. 213–214)        
https://acortar.link/0inG9v

> Çengel, Y.A., Boles, M.A., Kanoğlu, M.(2019). Thermodynamics: an engineering approach, ninth edition. New York, NY. Editorial McGraw-Hill Education. (p. 328-330).

> Delgado, J. C. (2024). Entropía Bekenstein-Hawking: una conexión entre la teoría de la información y la termodinámica. Recuperado de: https://repositorio.unal.edu.co/handle/unal/86367

> Engelmann, L., Ihme, M., Wlokas, I. et al. Towards the Suitability of Information Entropy as an LES Quality Indicator. Flow Turbulence Combust 108, 353–385 (2022). https://doi.org/10.1007/s10494-021-00277-8

> Jones, J. B. (1997). Ingeniería termodinámica. (Primera edición). PRENTICE-HALL HISPANOAMERICANA, S.A. 

> Lopez, A.(2012). Análisis mutltifractal y modelación de la precipitación. Universidad autónoma de Querétaro. Recuperado de:file:///C:/Users/Daniela/Downloads/PDF%201%20repositorio%20(1).pdf

> Martín Blas, T., Serrano Fernandez, A., (s.f.). Termodinamica. Variación de entropía del universo. Recuperado de:https://www2.montes.upm.es/dptos/digfa/cfisica/termo2p/universo.html

> Motlaghian, S. M., Belger, A., Bustillo, J. R., Ford, J. M., Iraji, A., Lim, K., Mathalon, D. H., Mueller, B. A., O'Leary, D., Pearlson, G., Potkin, S. G., Preda, A., van Erp, T. G. M., & Calhoun, V. D. (2022). Nonlinear functional network connectivity in resting functional magnetic resonance imaging data. Human brain mapping, 43(15), 4556–4566. https://doi.org/10.1002/hbm.25972

> Shannon, C. E. (1948). A mathematical theory of communication. Bell System Technical Journal, 27(3), 379–423. https://acortar.link/BF0EQ4

> Smith, J. M., Van Ness, H. C., & Abbott, M. M. (2018). Introducción a la Termodinámica en Ingeniería Química (Octava edición). McGraw-Hill.

> Sun, H., Lin, F., Wu, X., Zhang, T., & Li, J. (2023). Normalized mutual information of fNIRS signals as a measure for accessing typical and atypical brain activity. Journal of biophotonics, 16(6), e202200369. https://doi.org/10.1002/jbio.202200369

> Universidad de concepción, (s.f.), CAPITULO 15. SEGUNDA LEY DE LA TERMODINAMICA Y ENTROPIA. Recuperado de : https://www2.udec.cl/~jinzunza/fisica/cap15.pdf