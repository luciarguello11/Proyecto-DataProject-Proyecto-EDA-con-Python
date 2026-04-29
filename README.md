PROYECTO EDA: ANÁLISIS EXPLORATORIO DE DATOS

Utilizando: Visual Studio Code - Python

OBJETIVO DEL PROYECTO:

Realizar un análisis exploratorio de los datos aportados por la escuela; siendo estos dos archivos relacionados con una campaña de marketing directo de una institución bancaria, así como información acerca de sus clientes.

DATASET:

Tenemos dos archivos con datos para llevar a cabo el proyecto:

El primer archivo que tenemos para trabajar es "bank-additional", un csv con la información de los clientes a los que se ha dirigido dicha campaña, características de los mismos (edad, empleo, estado civil, entre otros), así como datos relacionados con los contactos que se les han realizado desde el banco (duración del último contacto, fecha, tasa de interés, índice de confianza, etc.).

En segundo lugar, tenemos un archivo Excel (.xlsx), "customer-details", con el comportamiento de los clientes y sus características demográficas, estando dichos datos clasificados en 3 hojas diferentes, en función del año de entrada al banco (2013, 2014 y 2015). Los datos con los que trabajaremos en este archivo son los ingresos de los clientes, si tienen hijos (niños y/o adolescentes), su fecha de inicio como clientes o la cantidad de visualizaciones realizadas a la web del banco de manera mensual.

REQUISITOS DEL PROYECTO:

- Transformación y limpieza de los datos.
- Análisis descriptivo de los datos.
- Visualización de los datos.
- Informe explicativo del análisis

LIBRERIAS UTILIZADAS:

- Pandas (externa, la importamos)
- Numpy (externa, la importamos)
- Os (incluida)

- **TRANSFORMACIÓN Y LIMPIEZA DE DATOS**

Comenzamos leyendo los archivos con los que tenemos que trabajar (datasets), el csv viene listo para ser leído con pandas, sin embargo, el xlsx al tener varias hojas, necesitamos utilizar la función concat(), que nos pega las hojas unas debajo de otras, teniendo así un dataframe listo para trabajar con él. Lo imprimimos por pantalla con display y le pedimos al código que nos de el número de filas para asegurarnos de la correcta unión. Shape nos da una tupla con las columnas y las filas.

Los nombres de los archivos los vemos confusos, por lo tanto, al pasarlos a dataframes y previa su transformación y limpieza los vamos a renombrar:

- El archivo 'bank-additional.csv' contiene información de los CLIENTES para esta CAMPAÑA, datos personales, información de su relación con el banco, los datos de la campaña concreta que vamos a analizar.

Por lo tanto, el dataframe, lo vamos a llamar **datos_campaña.**

- El archivo 'customer-details.xlsx' contiene características demográficas y el comportamiento de los clientes, distribuidos en 3 hojas por años: 2013, 2014 y 2015.

Este lo vamos a llamar **clientes_contratacion.**

**Unimos** ambos dataset gracias a la columna común que tienen, que es la id_cliente. También vamos a cambiar los nombres de las columnas con el método **rename**, dado que estos aparte de estar en inglés y no aportar información útil, contienen puntos, que pueden dar lugar a problemas en Python.

Algo importante que no podemos dejar sin hacer en este paso de transformación y limpieza es mirar si hay filas duplicadas (siendo toda la fila desde la columna 0 a la N igual). Para esto usamos el método duplicated() y sum(), como el resultado es 0, descartamos información duplicada.

A continuación, revisamos el **tipo de datos** que tiene cada columna, para ver que realmente es la información que se necesita.

edad float64

profesion str

estado_civil str

nivel_educativo str

morosidad float64

hipoteca float64

prestamo_personal float64

medio_contacto str

duracion_seg int64

contactos_campaña int64

dias_desde_ultimo int64

contactos_previos int64

resultado_previo str

tasa_variacion_empleo float64

ipc str

indice_confianza str

euribor_3m str

num_empleados str

resultado_suscripcion str

fecha str

latitud float64

longitud float64

id_cliente str

id_fila int64

ingresos_anuales int64

num_hijos_niños int64

num_hijos_adolescentes int64

fecha_alta datetime64\[us\]

visitas_web_mensuales int64

dtype: object

Es necesario transformar estos datos, decidimos los que pasarán a int desde str (como edad, morosidad, hipoteca y préstamo personal), los que transformamos a float (ipc, índice de confianza, Euribor, empleados, tasa de variación de empleo, latitud y longitud), las fechas que las pasamos a datetime y el resultado de la suscripción que viene en str y lo pasamos a 1 (si) y 0 (no). Terminamos por tener un dataset como sigue:

edad Int64

profesion str

estado_civil str

nivel_educativo str

morosidad Int64

hipoteca Int64

prestamo_personal Int64

medio_contacto str

duracion_seg int64

contactos_campaña int64

dias_desde_ultimo int64

contactos_previos int64

resultado_previo str

tasa_variacion_empleo float64

ipc float64

indice_confianza float64

euribor_3m float64

num_empleados float64

resultado_suscripcion float64

fecha datetime64\[s\]

latitud float64

longitud float64

id_cliente str

ingresos_anuales int64

num_hijos_niños int64

num_hijos_adolescentes int64

fecha_alta datetime64\[us\]

visitas_web_mensuales int64

dtype: object

Las fechas son un poco problemáticas, dado que 'fecha' está escrita tipo: '2-agosto-2019', pasamos los meses a inglés mediante un diccionario para posteriormente poder cambiar su formato a datetime. Es importante seguir manteniendo estos nulos para tomar decisiones sobre ellos.

Una vez renombradas las columnas y dada la coherencia necesaria, procedemos a mirar cuales de ellas tienen **celdas vacías**, obteniendo el siguiente resultado, para ello utilizamos el método **isnull**, para encontrar los nulos y sum para sumarlos:

edad 5120

profesion 345

estado_civil 85

nivel_educativo 1807

morosidad 8981

hipoteca 1026

prestamo_personal 1026

medio_contacto 0

duracion_seg 0

contactos_campaña 0

dias_desde_ultimo 0

contactos_previos 0

resultado_previo 0

tasa_variacion_empleo 0

ipc 471

indice_confianza 0

euribor_3m 9256

num_empleados 0

resultado_suscripcion 0

fecha 248

latitud 0

longitud 0

id_cliente 0

id_fila 0

ingresos_anuales 0

num_hijos_niños 0

num_hijos_adolescentes 0

fecha_alta 0

visitas_web_mensuales 0

Los nulos los gestionamos de la siguiente forma:

- Para la fecha, ordeno cronológicamente el df según fecha_alta y uso forward fill, para coger la fecha inmediatamente anterior pero de la columna fecha.
- Categóricas, como profesión, estado civil y nivel educativo, que los nulos los vamos a llamar "desconcido".
- Temas relacionados con crédito, como son morosidad, hipoteca y préstamo, que son 1/0 (yes/no), utilizaremos la moda.
- Económicas como ipc y euribor, buscaremos si hay clientes con la misma fecha que tengan valores en estas columnas para "copiarlas". Revisamos que no queden nulos.
- Para la edad vamos a usar una mediana por profesión, con la mente puesta en que los estudiantes suelen ser jóvenes y los jubilados mayores, tenemos 5120 valores nulos.

Una vez hecho esto, revisamos no tener nulos en el dataframe.

Como broche a la limpieza y transformación de datos, vamos a revisar la estandarización de las columnas que contienen str, como estado_civil, nivel_educativo o medio_contacto, poniendo todas las palabras en minúsculas, dado que, por ejemplo, MARRIED y married son categorías distintas en ocasiones. También algunas de ellas tienen palabras separadas por ., esto también es ruido a la hora de analizar, por lo tanto, lo pasamos a "\_".

Por último revisamos los outliers, para detectar datos que puedan no tener sentido y distorsionen el posterior análisis, con el método describe() de pandas, observamos las edades mínima y máxima, los ingresos, los días desde el último contacto, que asumimos que si es 999 hace referencia a que nunca antes se contactó, por lo que añadimos coluna que aporte si es primer contacto, las duraciones de las llamadas, los contactos por campaña, etc.

También hemos asumido como outliers las columnas latitud y longitud dado que estaban repartidas en igual de condiciones por todas las zonas de estados unidos, por lo tanto no era representativo para este análisis. Lo excluimos del modelo predictivo para evitar un sobreajuste.

- **ANÁLISIS DESCRIPTIVO DE LOS DATOS**

El objetivo en este punto es descubrir los patrones de contratación, y para ello nos haremos la siguiente pregunta: ¿Qué hace que un cliente se suscriba?

Partiendo de la columna resultado_suscripcion, que es la que nos indica si se ha efectuado o no, analizaremos en tablas y gráficos, las diferentes variables como son; el estado civil del cliente, la edad, su nivel educativo, la duración de la llamada o también la localización. Buscando así el perfil idóneo de cliente, tanto en esta campaña que estamos analizando, como para una promoción futura.

Del total de registros obtenidos en el dataset, el 88.73% fueron suscripciones no realizadas, mientras que el restante 11,27% de los clientes si contrataron. Este valor es inferior al 15%, y en campañas de marketing supone todo un reto, encontrar un liente interesado se asemeja a buscar una aguja en un pajar. Lo vemos con el siguiente gráfico de barras:

![Distribución Suscripciones](img/distribucion_suscripciones.png)

¿Influye la edad en este tipo de ventas? Para ello utilizamos un gráfico de densidad, que nos permite visualizar mediante curvas si los clientes han aceptado la oferta o no.

![Distribución Suscripciones Edad](img/densidad_edad.png)

Si nos fijamos en las colas de las curvas, podemos apreciar que la zona de 20 años y la de 60-90 años nos dan datos realmente relevantes. En la izquierda, concluimos que los jóvenes de menos de 25 años, tienden más a realizar la suscripción por encima del rechazo, siempre teniendo en cuenta que el volumen de clientes analizado en estas edades es alto. Y si nos vamos al extremo opuesto, vemos que las personas de entre 60 y 80 años, a pesar de ser muy pocos clientes con estas edades, significan un alto porcentaje de éxito. Podemos decir que los jubilados son clientes buenos e interesantes.

Parándonos a revisar la parte central, las dos curvas están muy juntas, por lo que en la edad adulta estándar la edad no ayuda mucho a predecir el éxito, contratan y rechazan por igual.

En cuanto al nivel educativo, observamos mediante una tabla que el mayor numero de clientes que han subscrito, son aquellos con estudios universitarios (un total de 12.722 clientes), pero sin embargo, su tasa de éxito, que es de un 13,74%, es inferior a la de aquellos que podríamos denominar sin estudios (illiterate), que aunque solo fueron 18 clientes, tienen una tasa del 22,22%. Esto nos indica que son clientes muy específicos que quizá se dediquen a analizar los mercados pero sin realmente unos estudios oficiales. No obstante, para este proyecto los clientes más representativos son los que tienen grado universitario, dado que representan muchas suscripciones reales. Dejamos por aquí los datos totales:

![Tabla nivel educativo](img/tabla_educacion.jpg)

Enfocándonos en el estado civil, el mayor numero de clientes que han suscrito son los casados, por un total de 25999 clientes, cuya tasa de éxito es de un 10,21%. Los solteros tienen un porcentaje de éxito mas alto, del 13,93% pero representan un numero mucho más pequeño, siendo 12105. Por lo que nuestros clientes más críticos suelen ser los casados aunque no podemos olvidarnos de los solteros, dado que suelen tener menos cargas financieras y estar más abiertos a nuevos productos bancarios.

![Tabla estado civil](img/tabla_estadocivil.jpg)

Todos estos datos los hemos obtenido también en gráficos que sirven como añadido:

![Tasa exito](img/tasa_exito.png)

Para analizar la duración de las llamadas, hemos realizado un "bloxpot", que nos permite concluir que a más duración de la llamada, más tasa de éxito.

![Tasa exito duracion llamada](img/exito_duracion_llamada.png)

En el NO (0), la mediana está por debajo de los 200 segundos, si la llamada es corta, el cliente ha renunciado casi sin saludar. Sin embargo, en el SI (1), la mediana sobrepasa los 400 segundos (aprox. 7 minutos). Esto nos da a entender que no hay un "SI" rápido, sino que si un agente es capaz de mantener a un cliente más de 5 minutos al teléfono, la probabilidad de éxito crece.

Hasta aquí sabemos que los clientes potenciales son tanto jóvenes como bien avanzados en edad, principalmente con estudios universitarios o sin estudios, y están casados y solteros.

Vamos a entrar en aspectos económicos, para lo cual vamos a insertar las variables de Euribor, ip, índice de confianza y tasa de variación de empleo, junto con el resultado de la suscripción, en un heatmap o mapa de calor.

![Mapa calor](img/mapa_calor.png)

Con esto podemos poner el broche final a las conclusiones para cerrar el punto 2 (EDA). La variable estrella es la duración de la llamada, que arroja un 0.40, esto es una relación positiva fuerte. Cuanto más escucha el cliente, más probable es que firme. Recomendaria al banco que formen a sus agentes para retener al cliente al menos 5 minutos al teléfono.

Los enemigos de la suscripción son el Euribor y la inestabilidad laboral, que arrojan -0,28 y -0,30 respectivamente. Cuando hay inestabilidad la gente se asusta y no contrata, lo mismo sucede cuando el Euribor sube.

Como variable irrelevante destacaría la edad, con un 0,03. Este numero es casi 0 lo que significa estadísticamente que saber SOLO la edad de alguien, no te ayuda a predecir si va a contratar. La edad no es un factor decisivo por si sola, sino que aporta valor acompañada.

Por último mencionar la presencia de una multicolinealidad, en el cruce Euribor con tasa de variación de empleo, vemos un 0,85 lo que significa que están casi pegadas, se mueven casi idénticas.

Las conclusiones finales serían:

- El perfil ideal de cliente es el universitario/sin estudios y soltero o casado.
- La duración de la llamada es un factor crítico de éxito.
- En las épocas de Euribor bajo y estabilidad laboral es un buen momento para vender estos productos.

- **ANÁLISIS DESCRIPTIVO DE LOS DATOS**

**En este tercer punto del proyecto, queremos no solo ver los datos, sino crear los gráficos definitivos para dar lugar a un buen informe.**

**Para ello nos centramos en 3 tipos de visualizaciones:**

- Un dashboard con el Perfil del Cliente, de forma categórica. Agrupamos en una sola imagen los factores sociales analizados. como la educación y el estado civil. Podemos observar que el nivel educativo actúa como filtro de confianza como ya se ha mencionado.

![Dashboard perfil cliente](img/perfil_cliente.png)

- La visualización de Variables Continuas, como la duración de la llamada y el Euribor, usaremos para ello un gráfico de dispersión con densidad, buscando mostrar el punto dulce de la venta. Apreciamos un sesgo operativo; las llamadas cortas son descartes automáticos, mientras que las largas son negociaciones con éxito.

![Duracion y euribor](img/relacion_dur_eur.png)

Con la línea roja marcamos un límite psicológico y operativo, lo que demuestra que sin una duración mínima, el contexto económico no importa. En el eje vertical vemos una alta concentración de puntos rojos cuando el Euribor está a niveles bajos, sin embargo cuando sube estos se vuelven más escasos.

- Un gráfico de embudo (funnel) de los contactos, muestra como pasamos de clientes que no fueron nunca contactados, a clientes con éxitos previos. Nos permite analizar la eficacia: fidelización vs captación. Los clientes que ya aceptaron ofertas en campañas anteriores, muestran una tasa de conversión superior al 60%. Mientras que los clientes nuevos o sin historial previo son los más difíciles de convencer, con una tasa de rechazo que ronda el 90%. Esto visualiza el alto coste y esfuerzo que supone captar clientes desde cero, frente a trabajar la cartera actual.

![Eficacia clientes recurrentes](img/eficacia.png)

- **INFORME EXPLICATIVO DEL ANÁLISIS**

**INTRODUCCIÓN**

**Este informe detallado de los hallazgos obtenidos tras el Análisis Exploratorio de Datos (EDA), referente a la campaña de marketing directo de una entidad bancaria portuguesa. El objetivo principal fue identificar el perfil del cliente con mayor probabilidad de suscripción y determinar los factores operativos y económicos que maximizan el éxito de la conversión.**

**Tras completar el proceso de limpieza, EDA y visualización, se presentan los hallazgos definitivos que rigen el comportamiento de dicha campaña.**

**METODOLOGÍA Y CALIDAD DE LOS DATOS**

**Durante la fase inicial de limpieza y transformación, se procesaron datos demográficos y operativos.**

**Discrepancia Geográfica: Se identificaron columnas de latitud y longitud correspondientes a Estados Unidos. Tras un análisis de dispersión, se determinó que no presentaban ninguna correlación con el éxito de la campaña (distribución aleatoria), por lo que fueron tratadas como ruido estadístico y descartadas para proteger la integridad del modelo predictivo.**

**Fidelización: Se generó una variable para distinguir entre clientes nuevos y antiguos, permitiendo un análisis de lealtad.**

**HALLAZGOS CLAVE**

- **El Factor Humano: Perfil del Cliente:**

**El análisis categórico revela que el banco tiene mayor éxito con clientes de nivel educativo universitario y de estado civil soltero. Estos segmentos presentan una tasa de respuesta positiva superior a la media, lo que sugiere una mayor receptividad hacia productos de ahorro e inversión a largo plazo.**

- **El Factor Operativo: La Regla de los 5 Minutos:**

**Existe una relación crítica entre la duración del contacto y la suscripción.**

**Las llamadas que terminan en "Éxito" tienen una duración mediana significativamente superior a las fallidas.**

**Visualmente, se identifica un umbral en los 300 segundos. Por debajo de este tiempo, la probabilidad de cierre es mínima.**

- **El Factor Estratégico: Fidelización vs. Captación:**

**Este es el hallazgo más potente del análisis: los clientes con un éxito previo tienen una tasa de conversión del 65.3%.**

**Los clientes sin historial previo apenas alcanzan un 8.8% de éxito.**

**Conclusión: Es 7 veces más probable venderle a un cliente ya fidelizado que a uno nuevo.**

- **El Factor Externo: Sensibilidad al Euribor:**

**El contexto macroeconómico, medido por el Euribor 3 meses, muestra una correlación negativa con la suscripción. El interés del cliente por los depósitos aumenta cuando los tipos son bajos y estables, disminuyendo drásticamente en entornos de tipos altos.**

**CONCLUSIONES Y RECOMENDACIONES**

- **Prioridad Comercial: El banco debe centrar sus mayores esfuerzos en la cartera de clientes existentes con historial positivo, ya que representan el segmento de menor coste de adquisición y mayor tasa de éxito.**
- **Gestión de Llamadas: Se recomienda capacitar a los agentes en técnicas de retención para superar el umbral de los 5 minutos, garantizando así una ventana de negociación efectiva.**
- **Estrategia Temporal: Las campañas de depósitos deben intensificarse en periodos de Euribor bajo para aprovechar la mayor predisposición al ahorro del cliente.**