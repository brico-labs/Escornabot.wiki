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

Para ver que valores te da cada botón en tu botonera, lo mejor es conectarla al arduino y este al ordenador por USB. Después de esto abre el IDE de Arduino y escribe (copia y pega) el siguiente sketch:


    #define KEYBOARD_PIN A4  
    #define KEYBOARD_WIRES 2 // change to 3 in old buttonsets with 3 wires

    void setup() {
      pinMode(KEYBOARD_PIN, KEYBOARD_WIRES == 2 ? INPUT_PULLUP : INPUT);
      Serial.begin(9600);
    }

    void loop() {
      Serial.println(analogRead(KEYBOARD_PIN));
      delay(200);
    }


Si tienes una botonera con 3 cables hacia el Arduino (GND, 5V y A4) cambia el ``2`` por ``3`` en la línea que pone ``#define KEYBOARD_WIRES 2``. 

Conecta los cables de la botonera a los correspondientes del Arduino. Enciende el Arduino y ejecuta el sketch. Abre el puerto serie y anota los valores que salen cuando pulsas cada botón. 

Busca la pestaña "Configuration.h" en el código del Escornabot y anota esos valores en la línea correspondiente en vez de los que vienen por defecto, que puede que valgan para tu botonera o puede que no...

Estas son las líneas que debes cambiar (por ejemplo, si al pulsar el botón central tu botonera lee el valor 165, deberías borrar el 143 y poner ahí 165).

    // input values for each key pressed
    #define BS_ANALOG_VALUE_UP 575
    #define BS_ANALOG_VALUE_RIGHT 721
    #define BS_ANALOG_VALUE_DOWN 287
    #define BS_ANALOG_VALUE_LEFT 431
    #define BS_ANALOG_VALUE_GO 143
    #define BS_ANALOG_VALUE_RESET 870

Revisa también que tienes definido correctamente el pin donde conectas el cable de la señal analógica en al línea inmediamente anterior a esos valores:

    // Button set pin setup (analog input)
    #define BS_ANALOG_PIN A4    


Fácil, ¿verdad? Si no, envíanos un correo a escornabot@gmail.com para examinar el problema y mejorar esta documentación ;)
