Éste es un listado de preguntas frecuentes que han surgido a usuarios de Cyclops- Project.
Si tienes cualquier duda y no consigues resolverla con esta wiki, puedes plantearla en la pestaña de issues.

A medida que la lista vaya creciendo es probable que sea difícil encontrar preguntas concretas acerca de un tema, por lo que se recomienda **utilizar el buscador con Ctrl+F e introducir palabras clave** para localizar más fácilmente las preguntas de interés.

**Índice de contenido**:
* Arduino Nano
* Conversor DC-DC
* Batería lipo
* Cargador de batería lipo
* Circuito de monitorización de batería
* Motores
* Soportes de motores
* Ruedas y apoyos
* Encoders
* Bluetooth
* Sensores de línea
* Sensores de distancia
* Cámara
* Carga del programa / firmware
* Programa de test
* Programa de seguimiento de línea

***

# Arduino Nano

# Conversor DC-DC

# Batería lipo

**¿Por qué se alimenta el robot a través del conector de balanceo de la batería?**

En teoría no debería hacerse, pero los cables del conector de balanceo de las baterías que estamos utilizando soportan perfectamente la corriente que pasa a través de ellos para alimentar todo el robot (aproximadamente 4 amperios).
La razón por la que se ha decidido utilizar el conector de balanceo es porque se puede encontrar su conector macho correspondiente para soldar en la PCB directamente, mientras que para el de potencia habría que soldar un cable y dejar el conector colgando.

# Cargador de batería lipo

# Circuito de monitorización de batería

# Motores

# Soportes de motores

# Ruedas y apoyos

# Encoders

# Bluetooth

# Sensores de línea

# Sensores de distancia

# Cámara

# Carga del programa / firmware

**¿Por qué no consigo cargar un programa desde el IDE de Arduino?**

* En el menú herramientas, selecciona:
  * Placa: "Arduino Nano"
  * Procesador: "ATmega328P (Old Bootloader)" (A no ser que estés utilizando otro)
  * Puerto: el correspondiente a tu Arduino
* Si utilizas Windows 10 es posible que tengas que ejecutar el IDE de Arduino como administrador, pinchando con el botón derecho en el icono y seleccionando "Ejecutar como administrador"
* Si utilizas MAC OS, sigue [este tutorial](https://bricolabs.cc/wiki/guias/mac_os_y_ch340) para que el PC reconozca el CH340 de la Arduino Nano

# Programa de test

# Programa de seguimiento de línea
