En esta entrada se aportan las nociones básicas para llegar a conseguir un algoritmo PID y calibrarlo.

### Una breve descripción:
En primer lugar, PID viene de las siglas Proporcional, Integral y Derivativo. Este tipo de control se emplea para regular infinidad de sistemas de una manera sencilla y rápida.

### ¿Qué regula cada componente del PID?
* La parte proporcional determina el error cometido en un determinado instante. Resta la posición actual de la posición objetivo. En el caso del robot seguidor de línea, la posición objetivo sería el centro de la línea.
* La parte integral realiza el sumatorio de todos los errores actual y pasados. Es muy útil cuando una perturbación impide que lleguemos a la posición objetivo. Podría darse el caso de que nuestro robot esté tomando una curva y la corrección de la parte proporcional no sea suficiente para centrarnos, de ahí que se emplee la parte integral. Sin embargo no suele ser muy útil para este tipo de robots, porque calibrar mal la parte integral o no limitarla haría que nuestro robot oscilase y perdiese la línea. Por eso muchas veces se anula la parte integral en estos casos.
* La parte derivativa determina la diferencia entre el error actual y el anterior, es decir, la velocidad que lleva el error. Realiza una corrección para minimizar la inercia del sistema, de tal manera que cuando vamos a llegar a la posición objetivo, la parte derivativa aplica una corrección opuesta para disminuir la velocidad del error y frenar a tiempo para no pasar la posición objetivo.

### Ejemplo de implementación de un PID en un seguidor de línea:
Orientando el ejemplo a un robot seguidor de línea (dos motores a dos ruedas con tracción diferencial, y un array de varios sensores adelantado), podemos aplicar el PID a la posición de los sensores respecto de la línea, suponiendo que tenemos una velocidad lineal constante. El objetivo es entonces conseguir que la velocidad angular del robot varíe para seguir la línea.

Antes de poder aplicar el PID hay que obtener la posición del robot sobre la línea, ya que tenemos la información de cada sensor por separado. Para ello basta con hacer una media ponderada de los valores analógicos de los sensores:
``` C
for(i = 0; i < N_sensores; i++)
{
    media += valor_sensor[i] * (i+1) * 1000;
    suma += valor_sensor[i];
}
posicion = media / suma; // Posición con el cero en el extremo
position_linea = posicion - (N_sensores+1)*1000/2; // Para centrar la posición
```

Con la posición de la línea y siendo cero el valor central, ya es fácil calcular el error en el PID, que pueden salir tanto positivo como negativo:
``` C
proporcional = posicion_linea; // Error actual
integral = integral + proporcional; // Error acumulado
derivativo = proporcional - proporcional_anterior; // Velocidad del error
proporcional_anterior = proporcional; // Actualizar proporcional_anterior
```

Y para aplicar la corrección en los motores:
``` C
error = proporcional * Kp + integral * Ki + derivativo * Kd; // Cálculo de la corrección
velocidad_izq = velocidad + error;
velocidad_der = velocidad - error;
```

Donde velocidad es la variable que utilizamos para definir la velocidad lineal del robot, por ejemplo 128 para ir al 50% de velocidad si tenemos un rango limitado entre 0 y 255. Fijándonos en las fórmulas podemos deducir que el error calculado se emplea para corregir la velocidad angular del robot, aplicando correcciones opuestas a los motores para que ambos ayuden a girar en el sentido correcto.

Suponiendo que el valor de los motores viene dado, por ejemplo, entre 255 y -255, se deben limitar las velocidades para no salir del rango permitido:
``` C
if(velocidad_izq > 255)
  velocidad_izq = 255;
else if(velocidad_izq < -255)
  velocidad_izq = -255;

if(velocidad_der > 255)
  velocidad_der = 255;
else if(velocidad_der < -255)
  velocidad_der = -255;
```

Y por último se le indica la velocidad a cada motor:
``` C
motor_izquierdo = velocidad_izq;
motor_derecho = velocidad_der;
```

### Calibración del algoritmo:
Esta es una parte crítica para hacer que un PID funcione bien. Existen diversas formas experimentales para calibrarlo, pero una muy sencilla y suficientemente efectiva y rápida de realizar es la siguiente:
1. Poner todas las K's a cero.
2. Ir aumentando poco a poco Kp.
3. Cuando el robot empiece a cabecear, bajar un poco el valor de Kp y dejarlo fijo.
4. Realizar los pasos 2 y 3 para calibrar Ki.
5. Realizar los pasos 2 y 3 para calibrar Kd.

Los valores obtenidos de las K's sólo son válidos para la velocidad a la que se está calibrando el robot, por lo que es recomendable ajustar los valores de las K's para cada valor de velocidad que se vaya a utilizar en el robot.