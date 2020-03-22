[PÁGINA EN CONSTRUCCIÓN]

En esta página se recogen las ideas para la resolución de los retos planteados en la prueba de velocistas.
Las ideas han sido propuestas en la [charla/hackaton de la OSHWDem 2019](https://github.com/Resaj/mis-presentaciones/tree/master/2019-11-09-OSHWDem).

Antes de comenzar a plantear las ideas, cabe señalar que se tomará como referencia un robot del estilo a Cyclops-Project en su versión velocista. Por lo general son robots con:
* Varios sensores de línea adelantados para anticiparse a las curvas
* 2 motores independientes conectados cada uno a una rueda y funcionando con tracción diferencial
* Comunicación inalámbrica para facilitar la depuración y control del robot

<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Velocista.jpg" width="700">
</p>

## Índice
1. Cómo seguir de línea
2. Cómo reconocer del circuito
  * Sistemas de medición de distancias y velocidades
  * Configuración de encoders
  * Lectura y almacenamiento del circuito
3. Cuándo acelerar y frenar
4. Perfiles de aceleración y deceleración/frenada
5. Cómo medir tiempos para su optimización

## Cómo seguir la línea
Este punto se puede desarrollar con diversos algoritmos, pero a lo largo de los años se ha terminado optando por el empleo de un algoritmo PID por su validez y sencillez.

En [esta otra página de la wiki](https://github.com/Resaj/cyclops-project/wiki/Implementaci%C3%B3n-de-un-PID-para-un-siguel%C3%ADneas) se puede encontrar el desarrollo de un PID completo. También hay uno programado en el [firmware de Cyclops](https://github.com/Resaj/cyclops-project/tree/master/fw/PID_seguimiento_linea).

Para seguir la línea basta con implementar lo que se acaba de mencionar, de tal manera que el robot invertirá el sentido de giro de la rueda interior para seguir la línea, lo que equivale a hacer una corrección de giro angular sobre el centro del robot (gira sobre el eje de motores). Este es el método más sencillo, fiable y aconsejable para empezar.

Pero puede darse el caso de querer sustituir ese control de inversión de polaridad por una frenada de la rueda interior (gira sobre una rueda), ya que, por ejemplo, en la competición de velocistas los robots no suelen retroceder ni hacer giros bruscos. En este caso habría que adaptar el algoritmo PID para que en vez de hacer un control de la velocidad invertida, realizase un cortocircuito en el motor correspondiente en la misma proporción. La aplicación de un cortocircuito en un motor en movimiento provoca su frenada, ya que la fuerza electromotriz que se genera se opone al movimiento que lleva.

Esta última variante es un poco más compleja de implementar y, por lo general, hace que sufran más los motores.

## Cómo reconocer del circuito
Para poder leer el circuito hace falta recoger la información de las distancias y velocidades con algún sensor incorporado en el robot. Cyclops dispone de encoders en cuadratura, lo cuál permite hacer un reconocimiento básico. Adicionalmente, mencionaré otros sensores que pueden ayudar a esta tarea.

### Sistemas de medición de distancias y velocidades
En una primera división podemos distinguir dos tipos de sensores que nos ayudarán con el reconocimiento del circuito: encoders e IMUs (Inertial Measurement Unit). A grandes rasgos, se puede decir que los encoders miden la distancia recorrida, obteniendo a partir de ella las velocidades y aceleraciones que experimenta el robot; mientras que las IMUs miden las velocidades, aceleraciones y dirección, que en teoría permiten calcular después la distancia recorrida. En la práctica se descubrirá que no es del todo cierto, ya que ciertos sensores no son del todo fiables, por lo que lo mejor será prescindir de algunos de ellos o utilizarlos para complementar al resto, mejorando así la fiabilidad de las medidas.

Las IMUs pueden ser de muchos tipos. Atendiendo al número de ejes de medida, pueden llegar a tener de 1 (medida en una dirección determinada) a 3 (sistema cartesiano, mide en todos los ejes del espacio). Son dispositivos MEMS (MicroElectroMechanical Systems) y pueden tener una interfaz analógica o un bus de comunicación (I2C, SPI...) que tiene que ser suficientemente rápido para reportar los valores al microcontrolador y no perder información. Pueden estar compuestas por uno o varios de los siguientes sensores:
 - Giróscopo: determina la velocidad de giro angular, lo que permite calcular el radio de una curva si sabemos la velocidad lineal (calculada con encoders).
(Fórmula de integración para determinar el radio de giro)
 - Acelerómetro: determina la aceleración lineal. No es muy útil para tener una lectura de la aceleración del robot en el plano horizontal porque la medida no es realmente fiable. Pero sí que es útil para detectar la dirección de la gravedad y saber si el robot está inclinado, cosa que no suele ser necesaria, a no ser que en el circuito haya curvas peraltadas, puentes, baches o cualquier tipo de desnivel.
 - Brújula: determina la dirección del norte, lo que permite ubicarse direccionalmente en todo momento, pero no es un sensor demasiado rápido. Sirve de apoyo para el giróscopo, para encontrarse en el circuito, ver que la dirección de la recta en curso es la esperada y para eliminar el posible error de offset en el cálculo de la dirección del robot a partir de la integral de la señal del giróscopo.

En otros tutoriales, como [éste de Prometec](https://www.prometec.net/imu-mpu6050/), podrás encontrar información más detallada y completa sobre las IMUs.

Un encoder es un disco "con pulsos" acoplado a un motor, y acompañado de un sensor que toma los pulsos transcurridos para medir distancias. A partir de ese dato se puede obtener la velocidad y aceleración a la que va el motor. Será necesario implementar uno en cada motor para calcular radios de curvatura y velocidades y aceleraciones del robot. Por lo general, los tipos de encoders que se utilizan suelen ser:
 - Ópticos: disco con perforaciones y un sensor infrarrojo para detectar los pulsos.
 - Magnético: disco con imanes (los adyacentes presentan la polaridad opuesta) y un sensor de efecto hall para detectar los cambios de polaridad.

Tomando los pulsos medidos con los encoders se puede calcular la distancia recorrida por un motor:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/distancia_recorrida_motor.png" height="40">
</p>

donde:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/reductora.png" height="37">
</p>

la velocidad del motor a partir de la distancia recorrida:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/velocidad_motor_por_distancia.png" height="40">
</p>

la velocidad del motor a partir del tiempo transcurrido entre pulsos de encoder:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/velocidad_motor_por_tiempo_entre_pulsos.png" height="40">
</p>

y la aceleración del motor:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/aceleracion_motor.png" height="40">
</p>

Y combinando los cálculos anteriores, se puede obtener la distancia recorrida por el robot:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/distancia_recorrida_robot.png" height="40">
</p>

la velocidad lineal del robot:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/velocidad_lineal_robot.png" height="40">
</p>

el radio de una curva (es negativo si la curva es a derechas):
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/radio_curva.png" height="45">
</p>

el ángulo recorrido en una curva (es negativo si la curva es a derechas):
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/angulo_curva.png" height="50">
</p>

la velocidad angular del robot:
<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/formules/velocidad_angular_robot.png" height="43">
</p>

Se pueden calcular más parámetros, pero los más utilizados son los que se acaban de mencionar. Por otra parte, muchas veces se suele utilizar directamente el número de pulsos en lugar de transformarlo a milímetros, ya que minimiza el procesado de datos en el microcontrolador, simplifica las fórmulas y es un número entero más manejable, pero he preferido mostrar las fórmulas en una unidad de distancia recorrida porque los datos terminan siendo más realistas y a simple vista es más fácil ver si el robot ha recorrido y calculado bien la distancia de cada recta o curva.

### Configuración de encoders

Atendiendo al número de sensores y su disposición para leer los pulsos del disco, podemos distinguir dos tipos de encoder:
 - Simple: incorpora un sensor. Lee los pulsos del disco pero no es capaz de reconocer el sentido de giro del motor. Es válido para la implementación de un PID con frenada en la rueda, pero no con inversión del sentido de giro.
 - En cuadratura: incorpora dos sensores desplazados, de tal manera que una de las señales cambia de valor mientras la otra presenta un valor estable, que en función del sentido de giro será 0 o 1. Válido para cualquier algoritmo PID implementado.

Para una información más visual y detallada sobre los encoders se puede acceder a otros tutoriales como [éste de Zaragoza MakerSpace](https://zaragozamakerspace.com/index.php/lessons/curso-arduino-y-robotica-sensor-optico-encoder-wheel/).

### Lectura y almacenamiento del circuito
Imaginemos que tenemos un circuito como el de la siguiente imagen:

<p align="center">
<img src="https://github.com/Resaj/basic-circuit-maker/blob/master/images/circuito.bmp" width="700">
</p>

Cuando se conoce de antemano con todas sus medidas se puede programar una secuencia en el robot para que acelere en determinadas zonas en función del radio y del sentido de giro de las curvas que va trazando, pero la idea es que el propio robot sea capaz de leer el circuito de cero y acelere o frene cuando él mismo considere con la inteligencia que se le haya proporcionado. A simple vista o con un metro puede parecer fácil reconocer las rectas y curvas que presenta el circuito:
- Recta de 2740 mm
- Curva a izquierda de 210º y 640 mm de radio para la curva interior y 660 mm para la exterior
- Recta de 877,5 mm
- Curva a derecha de 60º y 560 mm de radio para la curva interior y 580 mm para la exterior
- Recta de 877,5 mm
- Curva a izquierda de 210º y 640 mm de radio para la curva interior y 660 mm para la exterior

Pero a la hora de correr sobre él, hay muchos factores que pueden hacer que el robot no consiga hacer una lectura suficientemente buena como para localizarse: falta de adherencia, derrapes, mala lectura de los encoders por suciedad (en el caso de los ópticos) o porque estén defectuosos, ruido de los motores acoplado en los sensores mientras el robot corre, cambio en el sentido de giro por normativa de la competición, coincidencia de algunas secuencias de tramos en el recorrido, seguimiento de una u otra línea...

Lo primero de todo es asegurarse de que los problema de hardware del robot no nos van a impedir llegar al objetivo que plantea este reto. Una vez comprobemos que los sensores funcionan correctamente y que el robot corre sobre la pista, es hora de programar el reconocimiento, que se hará a una velocidad suficientemente lenta como para que el robot no derrape. Y según vaya corriendo el robot sobre la pista podemos ir recibiendo por comunicación inalámbrica los datos para ver que el robot va leyendo correctamente.

En una primera aproximación, podemos programar que el robot reconozca tramos por la diferencia de cuentas de sus encoders (cuenta_derecha - cuenta_izquierda), de tal manera que cada vez que uno de los encoders llegue a X número de pulsos, vemos la diferencia que hay entre ellos y si es significativa determinaremos que estamos en curva (positiva a izquierdas, negativa a derechas), calculamos la distancia lineal recorrida, el radio de la curva, etc. Todos los datos se pueden ir recogiendo en un array e ir actualizando el tramo que se esté guardando si los datos de las siguientes cuentas aportan los mismos valores. Si, por ejemplo, se pasa de detectar una curva a una recta, iniciamos un nuevo tramo en la tabla sumando esas cuentas a la nueva recta.

Así podremos tener una tabla de varios elementos compuestos por distancia y radio, donde podemos decir que radio=0 se consideraría recta. Aunque, en realidad, la recta es una circunferencia de radio infinito, cosa que no podemos indicar en la programación. Idealmente, para los valores de la línea interior del circuito mostrado tendríamos una tabla similar a esta (teniendo en cuenta una separación de líneas de 200 mm):

|       | Distancia (mm) | Radio (mm) |
|:-----:|:--------------:|:----------:|
| Recta | 2740           | 0          |
| Curva | 2345,7         | 640        |
| Recta | 877,5          | 0          |
| Curva | 607,4          | 580        |
| Recta | 877,5          | 0          |
| Curva | 2345,7         | 640        |

Quizá una parte más complicada sea reconocer el momento en el que el circuito se cierra para parar de almacenar datos. Por un lado, es aconsejable que el primer tramo se desprecie, ya que si el robot comienza en mitad de un tramo, su distancia quedará incompleta. Según se vayan almacenando los tramos hay que comparar si existe algún tramo anterior con las mismas características (nunca saldrán iguales, pero hay que ver que no difieran, por ejemplo, más de un 10% sus valores). Si tras varias comparaciones ha "dado la casualidad" de que todos o casi todos ellos coinciden con un tramo que está colocado N veces anterior en la tabla, tendremos N tramos en el circuito, por lo que mantendremos una tabla de N filas y despreciaremos el resto.

Si el robot incorporase una IMU sería más sencillo cerrar el circuito, ya que añadiríamos una columna más a la lista para indicar la dirección de cada recta tomada por la brújula. Así sería más fácil comparar las secuencias de tramos. Además, cabe señalar que el error calculado en el PID de seguimiento de línea es proporcional a la velocidad angular del robot, lo cual facilita el cálculo de los radios de los tramos.

La tabla generada servirá para calcular los puntos en los que el robot tiene que acelerar y frenar, pero también servirá para que el robot se localice si se pierde, ya sea porque empiece a correr desde un punto indefinido del circuito, vaya en sentido contrario, corra por la otra línea, se pierda por un derrape... Si el sentido de giro no es el del reconocimiento, habrá que recorrer la tabla del revés; y si la línea a seguir es la otra, habrá que tenerlo en cuenta en el cálculo de los radios de las curvas. La comprobación de esta tabla nos proporcionará toda esa información.

Existen muchos otros métodos para el reconocimiento del circuito, como algoritmos genéticos, filtros de partículas, visión artificial, pero son mucho más complejos y requieren mayor capacidad de cálculo.

## Cuándo acelerar y frenar
Resulta lógico pensar que se debe acelerar al principio de una recta y decelerar o frenar antes de llegar a cada curva. Pero, ¿en qué momento ha de hacerse? ¿Se acelera justo al detectar la recta o un poco antes? ¿Y qué velocidad hay que llevar en cada curva?

Las respuestas pueden parecer sencillas, pero la resolución del problema no lo es tanto. Por un lado, tenemos un algoritmo PID para el seguimiento de línea, el cual realiza un control de la velocidad angular del robot. Ahora tenemos que conseguir un control de la velocidad lineal con otro PID.

El PID para el control de la velocidad lineal se puede aplicar de dos maneras:
- Un PID para controlar la velocidad de cada motor
- O un PID para controlar la velocidad lineal del robot

El caso más simple es el PID para controlar la velocidad lineal del robot, ya que es un solo PID y calcula la velocidad conjunta de ambos motores. De lo contrario habría que tomar la velocidad de cada motor por separado y calcular cada una en función de las velocidades lineal y angular del robot. A diferencia del PID de velocidad angular, que bastaría con que fuese PD y no regulase la parte integral, el PID de velocidad lineal podría prescindir de la parte derivativa, quedando un algoritmo PI.

Una vez programado el PID o PI de velocidad lineal, el objetivo es mantener el robot a una velocidad constante dando vueltas al circuito e ir aumentándola hasta que comience a derrapar en alguna de las curvas. Es entonces cuando descubriremos la velocidad mínima a la que es capaz de circular en ese determinado circuito. Si la curva más cerrada tuviese el radio mínimo permitido por la normativa de la competición, podríamos tomar esa referencia de velocidad como la mínima a la que es capaz de correr el robot para cualquier circuito.

Las velocidades máximas se irán registrando en una tabla como la que se muestra más adelante y se irán incrementando y actualizando, vuelta a vuelta, siempre y cuando no se haya detectado ningún derrape en dicho tramo. Para detectar los derrapes se puede utilizar un giróscopo o fijarse en las correcciones que realiza el PID de velocidad angular para adaptarse a la curva.

Supongamos que hemos calculado y añadido unas hipotéticas velocidades máximas por tramo a la tabla del circuito de ejemplo, siendo 4000 mm/s la velocidad máxima que el robot es capaz de alcanzar:

|       | Distancia (mm) | Radio (mm) | Vmáx (mm/s) |
|:-----:|:--------------:|:----------:|:-----------:|
| Recta | 2740           | 0          | 4000        |
| Curva | 2345,7         | 640        | 3000        |
| Recta | 877,5          | 0          | 4000        |
| Curva | 607,4          | 580        | 2500        |
| Recta | 877,5          | 0          | 4000        |
| Curva | 2345,7         | 640        | 3000        |

Las velocidades se pueden tomar en distancia/tiempo, pulsos/tiempo... las unidades con las que estemos trabajando desde el principio.

A pesar de que en las rectas se anote la velocidad máxima, es posible que el robot no sea capaz de alcanzarla si la recta es demasiado corta. Esto se debe a que los motores no son capaces de pasar de 0 a 100% de velocidad en un instante y que la adherencia de las ruedas no sea suficiente como para no derrapar con aceleración máxima.

Por otro lado, en ocasiones podemos encontrarnos alguna curva con un radio muy grande que hace que el robot sea capaz de correr a su velocidad máxima. Así podemos interpretar que a partir de cierto radio, la curva se toma como si fuese recta. Aunque realmente el robot no es capaz de correr a la velocidad máxima en una curva, ya que la rueda interior siempre tiene que ir más despacio que la exterior, que se supone que va al máximo de velocidad. Por tanto, la media de velocidad de las dos ruedas da una velocidad lineal ligeramente inferior a la máxima que el robot es capaz de alcanzar en recta.

## Perfiles de aceleración y deceleración/frenada

En este apartado se tratarán de determinar las zonas de aceleración y frenada para adaptar la velocidad al circuito y alcanzar las velocidades calculadas, recortando el mayor tiempo posible por vuelta. Se va a hacer referencia a deceleración y frenada indistintamente, pero no son lo mismo y no actúan de la misma manera, como se explicó más arriba.

Si el algoritmo que hemos diseñado lo permite, se empieza a acelerar justo antes de detectar la recta, ya que para detectar la recta con los encoders es probable que el robot tenga que estar completamente dentro de la recta y haber transcurrido cierta distancia para determinar que es recta y no curva. En el caso de la frenada, hay que guiarse por el comienzo de la recta y empezar a frenar pasada cierta distancia, en función de lo que se haya reconocido y de las limitaciones de frenada que tengamos según lo que se verá a continuación.

Los motivos por los que ha de limitarse la aceleración/deceleración son los siguientes:
- Caballito por aceleración excesiva: se levanta el morro del robot y deja de leer la línea, lo que puede hacer que se salga de la pista
- Derrape en aceleración: las ruedas patinan porque se aplica una fuerza excesiva y el robot pierde la referencia de posición
- Derrape en frenada: las ruedas patinan porque su adherencia no es suficientemente buena para la deceleración aplicada, debido a la velocidad y el peso del robot

En la siguiente imagen se muestra el perfil de velocidad lineal que tiene que aplicarse en una recta en función de la distancia recorrida:

<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/Velocidad_en_recta.png" width="600">
</p>

En la gráfica se puede observar que el robot lleva una velocidad constante en las curvas. Al llegar a la zona de recta acelera para alcanzar la velocidad deseada y frena antes de llegar a la siguiente curva. La aceleración y deceleración máximas no son iguales; se corresponden con la derivada de las pendientes de subida y bajada en la zona de recta, respectivamente. Vamos a denominarlas "a_máx" y "dec_máx"

El cálculo de la aceleración y deceleración máximas se puede realizar de manera experimental. Pongamos como ejemplo la deceleración. En la siguiente gráfica podemos ver que si ponemos el robot a correr en una recta larga a velocidad máxima y le ordenamos que empiece a frenar con deceleración 0 y la vamos aumentando en cada ciclo (gráfica inferior), llegará un momento en que la velocidad lineal (gráfica superior) caerá en picado porque los motores se bloquean. En ese punto encontraremos la deceleración máxima permitida para nuestro robot.

<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/Test_aceleracion.png" width="450">
</p>

En el caso del cálculo de la aceleración, además del derrape, se tendrá en cuenta el momento en el que se levanta el morro del robot. Para ello puede ser útil utilizar un giróscopo o hacer una simple detección en la que interpretemos que si ninguno de los sensores de línea ve blanco, es que el morro se ha levantado.

Es importante señalar que la aceleración y deceleración máximas vienen limitadas por la adherencia de las ruedas. Por tanto, a medida que se vayan ensuciando, estos valores se verán más limitados y será necesario no apurar y hacer un reestimación sobre la marcha si se pretende llegar al límite.

Otro efecto indeseado son las posibles diferencias en las aceleraciones/deceleraciones límite de cada una de las ruedas debidas a la adherencia, ya sea por defectos en las mismas, diferencia de tratamiento o de suciedad, mala distribución de pesos en el robot, etc. Esto provoca que en aceleración y deceleración tengamos dos casos máximos, uno para cada rueda, y que las máximas totales del robot se vean limitadas por los peores casos.

Ahora supongamos que el robot circula por una recta a una velocidad constante y que se encuentra con una curva a derecha. Como se muestra en la siguiente gráfica, el motor izquierdo deberá ir más rápido, mientras que el derecho irá más despacio. De esta manera se mantiene la velocidad lineal, siempre y cuando la velocidad del motor que va más rápido no se vea limitada por la velocidad máxima que es capaz de alcanzar el robot.

<p align="center">
<img src="https://github.com/Resaj/cyclops-project/blob/master/images/Wiki/Velocidad_en_curva.png" width="600">
</p>

Lo que se pretende ver con esta gráfica es que ambas velocidades deben ir simétricas a la velocidad media constante a la que circula el robot para que éste pueda seguir la línea centrado y sin perder velocidad. Por lo tanto, al trazar una curva la pendiente de aceleración de la rueda izquierda debe ser igual que la de deceleración de la rueda derecha; y la pendiente de deceleración de la rueda izquierda debe ser igual que la de aceleración de la rueda derecha. Esto quiere decir que deberemos tomar el peor caso (el más lento en subir o bajar) en cada una de las parejas y limitar el otro dándole el valor negado del que lo limita.

Todo este procedimiento es experimental y los valores tomados variarán en función de las condiciones del robot, la pista, la temperatura, etc. Por lo que, como se comentaba anteriormente, sería una buena idea incorporar algún algoritmo de cálculo dinámico de los parámetros durante la carrera.

Adicionalmente, se puede recurrir a la [charla impartida por Javier Baliñas en Granabot 2018](https://github.com/supernudo/my_talks/tree/master/20180512_granabot2018_guia_practica_motores_robot), donde se indica cómo elegir la reductora de los motores para una buena relación de aceleración y velocidad máximas, y así saber si hemos elegido bien la reductora de los motores de entre todas las disponibles.

## Cómo medir tiempos para su optimización
Para poder medir los tiempos por vuelta y optimizarlos, se puede recurrir a diversos métodos, pero principalmente se puede distinguir entre dos:
* La lectura del tiempo la hace el propio robot por reconocimiento de pista
* El tiempo se toma con un dispositivo externo independiente del robot

En el primero de los casos el robot tiene que ser lo suficientemente inteligente como para saber cuándo ha completado una vuelta sin confundirse para, posteriormente, procesar esos tiempos o enviarlos a un PC remoto en el que visualizarlos. Podría conseguirse una vez superado el punto 2, pero siempre existe el riesgo de que el robot se salga de la pista, derrape y, en definitiva, que pierda la referencia y los tiempos calculados sean erróneos.

En el segundo de los casos se emplearía un dispositivo externo con el que tomar los tiempos para enviarlos al robot o al PC para procesarlos y visualizarlos. Un ejemplo puede ser el proyecto [time2time](https://github.com/Resaj/time2time), capaz de tomar tiempos por vuelta y por sector (con varios módulos enlazados) y enviarlos por Wifi o bluetooth al PC.

<p align="center">
<img src="https://github.com/Resaj/time2time/blob/master/images/t2t_2.jpg" width="700">
</p>

En cualquiera de los casos es aconsejable que para la optimización se cuente con un sistema de visualización en el PC para observar la evolución de los tiempos en función de las modificaciones que se van realizando en los parámetros del robot sobre la marcha. Este programa puede ser tan simple como una gráfica en una hoja de cálculo de LibreOffice en la que importemos los datos recibidos por bluetooth o Wifi en un terminal de Putty o similar.