# Ajustar los botones por entrada analógica.
Una vez tengas montado tu escornabot con su correspondiente botonera, deberás ajustar la lectura que se corresponde a cada botón y asignarle el comportamiento correspondiente.

Como en cualquier proyecto opensource, aquí puedes exhibir tus dotes de programador/a y hacer que el escornabot responda a tus designios personales, pero nosotros te vamos a explicar brevemente cual es el proceso más común.

La botonera que describimos en la sección de hardware tiene seis botones:
- Un pasito palante (María) -> UP
- Un pasito patrás -> DOWN
- Giro de 90º a la derecha -> RIGHT
- Giro de 90º a la izquierda -> LEFT
- Ejecutar secuencia -> GO
- Borrado de instrucciones -> RESET

Para ver que valores te da cada botón en tu botonera, lo mejor es conectarla al arduino y este al ordenador por USB. Después de esto carga el ejemplo que viene en el IDE de Arduino y que se llama [AnalogReadSerial](http://arduino.cc/en/Tutorial/AnalogReadSerial), abre el puerto serie y anota los valores que salen cuando pulsas cada botón. Busca la pestaña "Configuration.h" en el código del Escornabot y anota esos valores en la línea correspondiente en vez de los que vienen por defecto, que puede que valgan para tu botonera o puede que no...

Estas son las líneas que debes cambiar (por ejemplo, si al pulsar el botón central tu botonera lee el valor 165, deberías borrar el 143 y poner ahí 165).

    // input values for each key pressed
    #define BS_ANALOG_VALUE_UP 575
    #define BS_ANALOG_VALUE_RIGHT 721
    #define BS_ANALOG_VALUE_DOWN 287
    #define BS_ANALOG_VALUE_LEFT 431
    #define BS_ANALOG_VALUE_GO 143
    #define BS_ANALOG_VALUE_RESET 870

