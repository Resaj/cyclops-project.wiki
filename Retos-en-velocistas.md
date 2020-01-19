[PÁGINA EN CONSTRUCCIÓN]

En esta página se recogen las ideas para la resolución de los retos planteados en la prueba de velocistas.
Las ideas han sido propuestas en la [charla/hackaton de la OSHWDem 2019](https://github.com/Resaj/mis-presentaciones/tree/master/2019-11-09-OSHWDem).

Antes de comenzar a plantear las ideas, cabe señalar que se tomará como referencia un robot del estilo a Cyclops-Project en su versión velocista. Por lo general son robots con:
* Varios sensores de línea adelantados para anticiparse a las curvas
* 2 motores independientes conectados cada uno a una rueda y funcionando con tracción diferencial
* Comunicación inalámbrica para facilitar la depuración y control del robot

## Índice
1. Cómo seguir de línea
2. Cómo reconocer del circuito
  * Sistemas de medición de distancias y velocidades
  * Configuración de encoders
  * Lectura y almacenamiento del circuito
3. Cuándo acelerar y frenar
4. Perfiles de aceleración y deceleración/frenado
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

### Configuración de encoders

### Lectura y almacenamiento del circuito

## Cuándo acelerar y frenar

## Perfiles de aceleración y deceleración/frenado

## Cómo medir tiempos para su optimización
Para poder medir los tiempos por vuelta y optimizarlos, se puede recurrir a diversos métodos, pero principalmente se puede distinguir entre dos:
* La lectura del tiempo la hace el propio robot por reconocimiento de pista
* El tiempo se toma con un dispositivo externo independiente del robot

En el primero de los casos el robot tiene que ser lo suficientemente inteligente como para saber cuándo ha completado una vuelta sin confundirse para, posteriormente, procesar esos tiempos o enviarlos a un PC remoto en el que visualizarlos. Podría conseguirse una vez superado el punto 2, pero siempre existe el riesgo de que el robot se salga de la pista, derrape y, en definitiva, que pierda la referencia y los tiempos calculados sean erróneos.

En el segundo de los casos se emplearía un dispositivo externo con el que tomar los tiempos para enviarlos al robot o al PC para procesarlos y visualizarlos. Un ejemplo puede ser el proyecto [time2time](https://github.com/Resaj/time2time), capaz de tomar tiempos por vuelta y por sector (con varios módulos enlazados) y enviarlos por Wifi o bluetooth al PC.

<img src="https://github.com/Resaj/time2time/blob/master/images/t2t_2.jpg" width="700">

En cualquiera de los casos es aconsejable que para la optimización se cuente con un sistema de visualización en el PC para observar la evolución de los tiempos en función de las modificaciones que se van realizando en los parámetros del robot sobre la marcha. Este programa puede ser tan simple como una gráfica en una hoja de cálculo de LibreOffice en la que importemos los datos recibidos por bluetooth o Wifi en un terminal de Putty o similar.