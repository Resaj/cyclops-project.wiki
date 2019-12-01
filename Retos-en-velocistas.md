[PÁGINA EN CONSTRUCCIÓN]

En esta página se recogen las ideas para la resolución de los retos planteados en la prueba de velocistas.
Las ideas han sido propuestas en la [charla/hackaton de la OSHWDem 2019](https://github.com/Resaj/mis-presentaciones/tree/master/2019-11-09-OSHWDem).

Antes de comenzar a plantear las ideas, cabe señalar que se tomará como referencia un robot del estilo a Cyclops-Project en su versión velocista. Por lo general son robots con:
* Varios sensores de línea adelantados para anticiparse a las curvas
* 2 motores independientes conectados cada uno a una rueda y funcionando con tracción diferencial
* Comunicación inalámbrica para facilitar la depuración y control del robot

## Índice
* Cómo seguir de línea
* Cómo reconocer del circuito
  * Sistemas de medición de distancias y velocidades
  * Configuración de encoders
* Cuándo acelerar y frenar
* Perfiles de aceleración y deceleración/frenado
* Cómo medir tiempos para su optimización

## Cómo seguir la línea
Este punto se puede desarrollar con diversos algoritmos, pero a lo largo de los años se ha terminado optando por el empleo de un algoritmo PID por su validez y sencillez.

En [esta otra página de la wiki](https://github.com/Resaj/cyclops-project/wiki/Implementaci%C3%B3n-de-un-PID-para-un-siguel%C3%ADneas) se puede encontrar el desarrollo de un PID completo. También hay uno programado en el [firmware de Cyclops](https://github.com/Resaj/cyclops-project/tree/master/fw/PID_seguimiento_linea).

## Cómo reconocer del circuito

### Sistemas de medición de distancias y velocidades

### Configuración de encoders

## Cuándo acelerar y frenar

## Perfiles de aceleración y deceleración/frenado

## Cómo medir tiempos para su optimización
